---
title: "红果短剧官方 App 接口协议与 CENC 片源解密全链路解析"
date: "2026-12-05T04:55:00+08:00"
tags: "API设计, 逆向工程, 音视频, 密码学, Rust"
status: "PUBLISHED"
summary: "系统解析红果短剧官方 App 上游接口（fqnovel.com / snssdk.com）的完整调用方案，涵盖多域名容灾、V5 签名与免签名全集播放主通道、并发分页策略、spade_a 密钥派生算法、MP4 CENC-AES-128-CTR 解密以及 FFmpeg 转码播放流水线。"
---

## 1. 概述与生态同源视角

在[《番茄小说客户端三层 API 架构与协议实践解析》](/posts/fanqie-novel-three-tier-api-architecture/)中，我们探讨了字节内容生态下文字阅读器的接口体系。而同属 `fqnovel.com` / `snssdk.com` 上游体系的**红果短剧**，在底层内容发现协议上与其高度同源——甚至复用了完全一致的频道、分区、搜索与全量目录路径（`/reading/bookapi/bookmall/*`、`/reading/bookapi/search/tab/v`、`/reading/bookapi/directory/all_items/v/`）。

但在媒体消费侧，短剧客户端面临截然不同的工程挑战：网页端往往只暴露前几集目录、常规预加载播放接口风控严格，且 CDN 分发的 MP4 片源普遍采用 **CENC-AES-128-CTR 加密 + HEVC 编码**，无法直接交给 WebView 或浏览器 `<video>` 播放。

本文整理自一套基于 Tauri + Rust 实测验证可用的官方 App 接口方案（`src-tauri/src/appapi/` 与 `src-tauri/src/site.rs`），完整呈现从「发现与搜索 → 全集目录 → 全集播放模型 → 多分片下载 → 密钥派生与 CENC 解密 → 转码与本地 Range 播放」的端到端技术链路：

```text
  [1. 发现 / 分类 / 榜单 / 搜索]          [2. 剧集详情与全量目录]
  bookmall/tab/v & cell/change/v1/   ──►  directory/all_items/v/
       (V5 签名 + Cookie)                  (获取全集纯数字 item_id)
                                                    │
                                                    v
  [3. 获取全集播放模型]
  ├─ 主通道 (推荐): GET /reading/bookapi/video_tab/multi_video_model/v/
  │                 (免 V5 复杂签名，仅需常规 Query + x-khronos)
  └─ 备用通道:      POST /novel/player/multi_video_model/preload/v1
                    (V5 签名 + Gzip Body + Cookie)
                                                    │
                                                    v
  [4. 选流 & CDN 下载]        [5. CENC 解密]             [6. 兼容播放]
  过滤 bytevc2，优选 H.264 ──► spade_a 派生 AES-128 Key ──► 必要时 ffmpeg 转码 H.264
  Range 4~8 分片并发下载      解密 senc/tenc，剥离 sinf     本地 HTTP Range 缓存播放
```

### 核心接口总览

| 模块 | 方法 | 路径 | 鉴权方式 | 源码参考位置 |
| --- | --- | --- | --- | --- |
| 频道元信息 / 题材筛选器 | `GET` | `/reading/bookapi/bookmall/tab/v` | V5 签名 + Cookie | `src-tauri/src/site.rs` |
| 首页分区 / 分类筛选 / 榜单分页 | `GET` | `/reading/bookapi/bookmall/cell/change/v1/` | V5 签名 + Cookie | `src-tauri/src/site.rs` |
| 剧集搜索 | `GET` | `/reading/bookapi/search/tab/v` | V5 签名 + Cookie | `src-tauri/src/site.rs` |
| 详情与全量目录（全集 `item_id`） | `GET` | `/reading/bookapi/directory/all_items/v/` | V5 签名 + Cookie | `src-tauri/src/appapi/directory.rs` |
| **播放模型（主通道，全集可用）** | `GET` | `/reading/bookapi/video_tab/multi_video_model/v/` | **免 V5 复杂签名**（常规 Query + `x-khronos`） | `src-tauri/src/appapi/playback.rs` |
| 播放模型（备用通道） | `POST` | `/novel/player/multi_video_model/preload/v1` | V5 签名 + Gzip Body + Cookie | `src-tauri/src/appapi/playback.rs` |

---

## 2. 基础设施：域名容灾、设备身份与 V5 签名机制

### 2.1 多域名按序故障切换

上游边缘节点偶发波动或限流，客户端为不同通道维护独立的域名优先级队列，遇到网络超时或非预期响应时按序降级重试：

| 通道类型 | 域名故障切换顺序 |
| --- | --- |
| 通用业务接口（V5 GET） | `api5-normal-sinfonlineb.fqnovel.com` → `api5-normal-hl.fqnovel.com` |
| 播放主通道 | `api5-normal-sinfonlineb.fqnovel.com` → `api5-normal-sinfonlinec.fqnovel.com` → `api5-normal-hl.fqnovel.com` → `api5-normal-lf.fqnovel.com` → `reading.snssdk.com` |
| 播放备用通道 | `reading.snssdk.com` → `api5-normal-sinfonlineb.fqnovel.com` → `api5-normal-hl.fqnovel.com` → `api5-normal-lf.fqnovel.com` |

### 2.2 匿名设备身份与环境变量覆盖

只读浏览、目录拉取以及播放主通道均可在匿名设备身份下直接运行，无需登录态。生产部署或遇到风控时，可通过环境变量替换为真机抓包参数：

| 环境变量 | 参数含义 | 内置默认匿名示例值 |
| --- | --- | --- |
| `HONGGUO_DEVICE_ID` | 设备 ID（`device_id`） | `1624456208323876` |
| `HONGGUO_INSTALL_ID` | 安装 ID（`iid`） | `1624456208327972` |
| `HONGGUO_CDID` | 客户端设备 UUID（`cdid`） | `91d56f7e-c027-4ce9-9a3c-229d59a13c3b` |
| `HONGGUO_COOKIE` | 请求 Cookie | `install_id=<iid>; store-region=cn-bj; store-region-src=did` |

### 2.3 V5 签名通道规范

频道、分类/榜单、搜索、目录以及备用播放接口均需走 V5 签名通道（实现于 `src-tauri/src/appapi/v5.rs` 与 `crypto.rs`），有三个必须严格满足的协议约束：

#### 1. 顺序敏感的基础 Query 参数

所有基础参数必须按固定顺序拼接，随后紧接设备身份参数、接口业务参数（`extra_pairs`），最后追加 `_rticket`：

```text
aid=8662 & app_name=novelread & version_code=74532 & version_name=7.4.5.32
& update_version_code=74532 & manifest_version_code=74532 & os=android & ssmix=a
& channel=update_64 & device_platform=android & device_type=25053RT47C
& device_brand=Redmi & os_version=16 & os_api=36 & ac=wifi & language=zh
& host_abi=arm64-v8a
& iid=<iid> & cdid=<cdid> & device_id=<device_id>
& <extra_pairs...>
& _rticket=<ts_ms + offset>
```

> **`_rticket` 偏移搜索技巧**：V5 签名在计算分支向量时依赖 `branch_v5(sm3(query), md5(body), ts)`。客户端通过在当前毫秒时间戳上尝试 `0..1024` 的微小偏移量微调 `_rticket`，直到命中可签名分支 `iv & 0xF == 12`，从而保证后续 Medusa/Helios 签名稳定生成。

#### 2. 签名与通用请求头

| Header | 规范说明 |
| --- | --- |
| `User-Agent` | `com.phoenix.read/73932 (Linux; U; Android 16; zh_CN; 25053RT47C; Build/BP2A.250605.031.A3; Cronet/TTNetVersion:04657795 2026-01-23 QuicVersion:c67e9834 2025-09-08)` |
| `Accept` / `Accept-Language` | `application/json; charset=utf-8` / `zh-CN,zh;q=0.9` |
| `Cookie` | `install_id=<iid>; store-region=cn-bj; store-region-src=did` |
| `x-khronos` | 秒级 Unix 时间戳（需与签名内 `ts` 严格一致） |
| `x-helios` | Base64 编码的 Helios 令牌 |
| `x-medusa` | Base64 编码的 Medusa V5 Protobuf 加密载荷 |
| `x-ss-stub`（仅 POST） | 请求体原始字节（如 gzip 压缩后的字节流）的大写 MD5 Hex，同时附加 `Content-Type: application/json; charset=utf-8` |

#### 3. 公共响应校验

响应 JSON 中若存在 `code` 字段且 `code != 0`，即判定为业务失败，错误信息参考 `message` 字段。

---

## 3. 内容发现与全量目录接口实战

### 3.1 频道元信息与动态题材筛选器

- **Endpoint**：`GET /reading/bookapi/bookmall/tab/v`（V5 签名 + Cookie）
- **业务 Query**：`tab_type`（频道 ID）、`offset=0`、`client_template=0`

该接口负责为各内容维度提供动态主容器 `cell_id` 以及题材筛选列表（漫画频道则直接从本接口节点提取内容）：

| 业务维度 | `tab_type` | 说明 | 默认主容器 `cell_id` |
| --- | --- | --- | --- |
| 全部 / 找剧 / AI剧 | `8` | 找剧总频道（覆盖真人剧/漫剧/AI剧） | `6952850996422770718` |
| 真人剧 | `38` | 真人短剧频道 | `7641597426175836222` |
| 漫剧 | `32` | 动态漫 / 漫剧频道 | `7529494301202448446` |
| 电影 | `14` | 电影频道 | `7309671837091233818` |
| 漫画 | `9` | 漫画频道（直接解析 `tab_item`，无 `cell_id`） | 无 |

**响应解析路径**：
- 在 `data.tab_item[]` 中匹配当前 `tab_type`；
- 动态刷新 `cell_id`：优先取 `cell_data[0].cell_id_str`，为空时回退 `cell_data[0].cell_id`；
- 题材筛选列表：`cell_data[0].cell_selector.outer_row.items[]`，其中 `selector_item_id`（如 `cate_1`，忽略 `all`）作为下游 `selected_items` 入参，`show_name` 用于前端展示。

### 3.2 首页分区、分类筛选与榜单并发分页

- **Endpoint**：`GET /reading/bookapi/bookmall/cell/change/v1/`（V5 签名 + Cookie）
- **核心 Query 参数**：`cell_id`、`tab_type`、`offset`、`limit`（如 `20`），以及可选的 `selected_items`（一级内容/题材筛选）、`sub_selected_items`（二级榜单类型）、`algo_type`（算法排序类型）。

> **分页吞吐特征与并发拼接**：实测尽管 `limit=20`，上游单次调用往往仅返回约 **6 条卡片**。为了避免前端瀑布流一屏数据不足，客户端采用**多批偏移并发拉取 + 按 `series_id` 去重**策略：
> - **首页 4 大分区**：每区并发拉取 `offset=0` 与 `offset=6` 两批，去重后取前 12 条（其中「精选推荐」前 5 条兼作顶部 Banner）；
> - **榜单页**：每页并发拉取 4 批（`offset` 步长 `24`），去重后截取 20 条。

#### 典型场景参数矩阵

1. **首页 4 大分区**：
   - 精选推荐：`tab_type=8`, `cell_id=6952850996422770718`, `selected_items=all`
   - 热播真人剧：`tab_type=38`, `cell_id=7641597426175836222`
   - 人气漫剧：`tab_type=32`, `cell_id=7529494301202448446`
   - AI 短剧：`tab_type=8`, `cell_id=6952850996422770718`, `selected_items=ai_playlet`

2. **分类筛选**：
   - 真人剧（`tab_type=38`）、漫剧（`tab_type=32`）、电影（`tab_type=14`）均可附加可选 `selected_items=<selector_item_id>`；
   - AI 剧固定走 `tab_type=8` + `selected_items=ai_playlet`；
   - 漫画不走本接口，直接请求 `bookmall/tab/v?tab_type=9&offset=0&client_template=0`。

3. **4 大榜单 × 4 类内容正交组合**（固定 `tab_type=8`、`cell_id=6952850996422770718`）：

| 榜单维度 | `algo_type` | `sub_selected_items` | 内容维度 | `selected_items` |
| --- | --- | --- | --- | --- |
| 热播榜（`hot`） | `101` | `ranklist_hot_sc` | 全部（`drama`） | `all` |
| 新剧榜（`new`） | `108` | `ranklist_new_sc` | 真人剧（`real-drama`） | `playlet` |
| 黑马榜（`darkhorse`） | `102` | `ranklist_darkhorse_sc` | 漫剧（`comic-drama`） | `motion_comic` |
| 口碑榜（`prestige`） | `200` | `ranklist_score_sc` | AI 剧（`ai-drama`） | `ai_playlet` |

响应中以 `data.has_more` 判断分页状态，递归提取 `data.cell_view` 下的 `video_data` / `book_data` 节点并按 `series_id` 去重。

### 3.3 剧集搜索与全量目录

#### 1. 剧集搜索

- **Endpoint**：`GET /reading/bookapi/search/tab/v`（V5 签名 + Cookie）
- **参数**：`query`、`offset`（`(page - 1) * count`）、`count`（如 `10`）、`tab_type=29`（剧集 Tab）、`passback`（与 `offset` 一致）。
- **解析要点**：在顶层 `search_tabs[]` 中优先定位 `tab_type == 29`（缺失时回退 `tab_type == 11`），读取 `has_more`，并遍历 `data[]` 优先提取 `video_data[]`（缺失时回退 `book_data[]`）。该接口也可复用为「相关推荐」——取当前剧集首标签或标题前 4 字检索。

#### 2. 详情与全量目录（突破网页端集数限制）

- **Endpoint**：`GET /reading/bookapi/directory/all_items/v/`（V5 签名 + Cookie）
- **参数**：`book_id`（即纯数字 `series_id`，如 `7711348853382843454`）、`need_version=true`。

与网页端仅返回前几集试看目录不同，App 全量目录接口一次性返回剧集完整元数据与全部分集的纯数字 `item_id`：

```json
{
  "code": 0,
  "data": {
    "book_info": {
      "book_id": "7711348853382843454",
      "book_name": "剧名",
      "thumb_url": "https://...",
      "abstract": "简介...",
      "score": "8.5",
      "serial_count": "140",
      "tags": "都市,逆袭"
    },
    "item_data_list": [
      { "item_id": "7711349000000000001", "title": "第1集" }
    ]
  }
}
```

> **防误判排序与缓存建议**：解析分集序号时，应优先匹配 `title` 中「第」字后紧跟的数字，避免直接取首个数字把类似 `2024特别篇` 中的年份误判为第 2024 集；若正则未命中则回退数组下标 `position + 1`，最终按集号升序排列。同一 `book_id` 建议做 **5 分钟** 内存缓存以降低上游压力。

---

## 4. 全集播放模型：免签名主通道与备用降级

拿到全集 `item_id` 后，下一步是换取加密 MP4 的 CDN 播放地址与 CENC 密钥种子 `spade_a`。实践中采用了**免签名主通道优先 + V5 Gzip 备用通道降级**的双轨设计。

### 4.1 推荐主通道：免 V5 复杂签名的全集接口

- **Endpoint**：`GET /reading/bookapi/video_tab/multi_video_model/v/`
- **核心优势**：通过伪装为新版番茄主客户端参数（`aid=1967`、`app_name=novelapp`、`version_code=74732`），**无需计算 `x-medusa` / `x-helios` 签名，也不强制要求登录 Cookie**，仅需常规 19 项 Query 参数 + `x-khronos` 秒级时间戳即可拉取全集播放模型。

#### 请求头与 19 项 Query 参数

请求头固定为：
- `User-Agent`: `com.dragon.read/74732 (Linux; U; Android 15; zh_CN; 25053RT47C; Build/BP2A.250605.031.A3; Cronet/TTNetVersion:04657795)`
- `Accept`: `application/json`
- `x-khronos`: 当前秒级 Unix 时间戳字符串

| 参数类别 | 参数与固定/示例值 |
| --- | --- |
| 应用与版本 | `aid=1967`, `app_name=novelapp`, `version_code=74732`, `update_version_code=74732`, `version_name=7.4.7.32` |
| 平台与渠道 | `device_platform=android`, `os_version=15`, `channel=novelread_seo_laxin_pc`, `device_level=2` |
| 设备与时间 | `device_id=1624456208323876`, `iid=1624456208327972`, `_rticket=<毫秒级时间戳>` |
| 播放控制 | `video_id=<item_id>`, `video_id_type=0`, `video_platform=1024`, `source=0`, `need_all_video_definition=true`, `need_mp4_align=false`, `use_os_player=false` |

#### 最小可运行 `curl` 示例

```bash
TS=$(date +%s)
RTICKET="${TS}000"
ITEM_ID="7711349000000000001"

curl -G "https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/video_tab/multi_video_model/v/" \
  -H "User-Agent: com.dragon.read/74732 (Linux; U; Android 15; zh_CN; 25053RT47C; Build/BP2A.250605.031.A3; Cronet/TTNetVersion:04657795)" \
  -H "Accept: application/json" \
  -H "x-khronos: ${TS}" \
  --data-urlencode "aid=1967" \
  --data-urlencode "app_name=novelapp" \
  --data-urlencode "version_code=74732" \
  --data-urlencode "update_version_code=74732" \
  --data-urlencode "version_name=7.4.7.32" \
  --data-urlencode "device_platform=android" \
  --data-urlencode "os_version=15" \
  --data-urlencode "channel=novelread_seo_laxin_pc" \
  --data-urlencode "device_id=1624456208323876" \
  --data-urlencode "iid=1624456208327972" \
  --data-urlencode "_rticket=${RTICKET}" \
  --data-urlencode "video_id=${ITEM_ID}" \
  --data-urlencode "video_id_type=0" \
  --data-urlencode "video_platform=1024" \
  --data-urlencode "source=0" \
  --data-urlencode "device_level=2" \
  --data-urlencode "need_all_video_definition=true" \
  --data-urlencode "need_mp4_align=false" \
  --data-urlencode "use_os_player=false"
```

### 4.2 备用通道：Gzip + V5 签名预加载接口

- **Endpoint**：`POST /novel/player/multi_video_model/preload/v1`
- **鉴权**：V5 签名 + Gzip 压缩请求体 + Cookie（注意：`x-ss-stub` 与 V5 签名必须基于 **gzip 压缩后的 body 字节** 计算，UA 为 `Dalvik/2.1.0 (Linux; U; Android 16; 25053RT47C Build/BP2A.250605.031.A3)`，携带 `Content-Encoding: gzip`）。

由于该接口对设备指纹和风控审查较严，匿名设备容易收到 `0 bytes` 空响应，因此仅作为主通道全部域名失败时的降级手段。压缩前 JSON 请求体如下：

```json
{
  "biz_param": {
    "detail_page_version": 0,
    "device_level": 2,
    "disable_digg_stat": false,
    "disable_video_relate_book": false,
    "need_all_video_definition": true,
    "need_mp4_align": false,
    "use_os_player": false,
    "use_server_dns": false,
    "video_platform": 1024
  },
  "mixed_video_id_map": {
    "1004": ["<item_id>"]
  },
  "dr_scene": "preload"
}
```

### 4.3 `video_model` 解析与智能选流策略

主、备两个通道返回的播放模型结构一致，解析时遵循 4 个步骤：

1. **错误码判断**：同时兼容 `code` 与 `Code` 字段，非 `0` 即失败。
2. **三路径回退定位分集**：依次检查 `data.video_model_data.<item_id>` → `data["1004"].<item_id>` → `data.<item_id>`。
3. **二次反序列化 `video_model`**：`entry.video_model` 可能是 JSON 字符串也可能是 JSON 对象；为字符串时先做一次 `JSON.parse`，再提取 `video_duration`（秒）与片源列表 `video_list[]`：

| 字段路径 | 含义 |
| --- | --- |
| `main_url` / `backup_url` | 加密 MP4 片源 CDN 地址（优先 `main_url`） |
| `encrypt_info.spade_a`（或顶层 `spade_a`） | CENC 密钥派生种子（Base64 / Base64URL） |
| `codec_type`（或 `video_meta.codec_type`） | 编码：`h264`/`avc1`、`hevc`/`hvc1`/`bytevc1`、`bytevc2`/`bvc2` |
| `quality_type` | 清晰度档位整数枚举 |
| `video_meta.vwidth` / `video_meta.vheight` | 视频宽高（短边 `min(vwidth, vheight)` 用于档位比较） |
| `definition` | 清晰度文案（如 `720p`，宽高缺失时做正则兜底） |

4. **兼容优先的选流策略**：
   - **过滤私有编码**：直接剔除 `bytevc2` / `bvc2`（字节私有编码，常规桌面解码器无法播放）；
   - **编码优先级**：`H.264 (0)` > `HEVC (1)` > `未知 (2)`；
   - **清晰度平衡**：优先在短边 $\le 720$ 的档位中选取清晰度最高且编码兼容度最优的流；若全部流分辨率均高于 $720$，则退而取最小短边档位，在画质、下载速度与解码兼容性间取得平衡。

---

## 5. 片源下载、CENC 解密与转码播放流水线

上游返回的 MP4 通常是 **CENC-AES-128-CTR 加密的 HEVC 容器**（内部携带 `encv` / `sinf` / `tenc` / `senc` 盒子），直接丢给前端 `<video>` 会立即触发 `MEDIA_ERR_DECODE`。客户端需通过 4 步流水线将其还原为可流畅播放的本地媒体流。

### 5.1 CDN 分片并发下载

拉取 `main_url` 时需携带 `User-Agent: Dalvik/2.1.0 (Linux; U; Android 16; 25053RT47C Build/BP2A.250605.031.A3)` 与 `Accept-Encoding: identity`。

由于视频 CDN 对单连接常有限速，客户端采用 **Range 探测 + 多分片并发** 策略：
1. 先发起轻量 `Range: bytes=0-0` 请求，从响应头 `Content-Range` 解析总字节数（单集安全上限 `64MB`）；
2. 将文件切分为 **4~8 个分片** 并发下载并在内存中按偏移拼接；
3. 若节点不支持 Range，则自动回退至整段流式下载。

### 5.2 从 `spade_a` 派生 16 字节 AES-128 内容密钥

密钥派生逻辑（`src-tauri/src/cenc.rs::derive_content_key`）将接口返回的 `spade_a` 字符串转换为 16 字节的 AES-128 Key，完整步骤如下：

1. **Base64 归一化解码**：去除 `spade_a` 首尾空白，将 URL-safe 字符 `-` 替换为 `+`、`_` 替换为 `/`，执行标准 Base64 解码得到原始字节数组 $\text{raw}$（长度须满足 $|\text{raw}| \ge 3$）。
2. **计算工作窗口长度**（要求 $\text{len} \ge 33$）：

   $$
   \begin{aligned}
   \text{xor} &= \text{raw}[0] \oplus \text{raw}[1] \oplus \text{raw}[2] \\
   \text{len} &= \min\big(|\text{raw}| - \text{xor} + 47,\ |\text{raw}| - 1\big)
   \end{aligned}
   $$

3. **双状态变量逐字节变换**：截取切片 $\text{work} = \text{raw}[1 \dots 1 + \text{len}]$，初始化两个滚动状态变量 $a = 85$、$b = 246$，对 $i = 0, 1, \dots, \text{len} - 1$ 依次更新：
   - 记录当前原值 $\text{old} = \text{work}[i]$；
   - 若 $i$ 为奇数，取 $\text{prev} = a$ 并更新 $a \leftarrow \text{old}$；若 $i$ 为偶数，取 $\text{prev} = b$ 并更新 $b \leftarrow \text{old}$；
   - 计算还原字节（其中 $\text{popcount}(i)$ 为索引 $i$ 二进制表示中 `1` 的个数）：

   $$
   \text{work}[i] = \big(-21 - \text{popcount}(i) + (\text{prev} \oplus \text{old})\big) \bmod 256
   $$
4. **Hex 解码输出密钥**：取变换后的 $\text{work}[1 \dots 33]$，其内容恰好为 **32 位十六进制 ASCII 字符串**，每两位解码为 1 个字节，即得到最终的 **16 字节 AES-128 内容密钥**。

对应的等价 Rust 伪代码实现如下，逻辑一目了然：

```rust
fn derive_content_key(spade_a: &str) -> Result<[u8; 16], Error> {
    let normalized = spade_a.trim().replace('-', "+").replace('_', "/");
    let raw = base64_decode(&normalized)?;
    ensure!(raw.len() >= 3);

    let xor = (raw[0] ^ raw[1] ^ raw[2]) as usize;
    let len = (raw.len().saturating_sub(xor) + 47).min(raw.len() - 1);
    ensure!(len >= 33);

    let mut work = raw[1..1 + len].to_vec();
    let (mut a, mut b) = (85u8, 246u8);

    for (i, byte) in work.iter_mut().enumerate() {
        let old = *byte;
        let prev = if i % 2 == 1 {
            let p = a; a = old; p
        } else {
            let p = b; b = old; p
        };
        let val = (-21i32) - (i.count_ones() as i32) + ((prev ^ old) as i32);
        *byte = (val & 0xFF) as u8;
    }

    // work[1..33] 为 32 字符 ASCII Hex，解码为 16 字节 AES-128 Key
    hex_decode_16(&work[1..33])
}
```

### 5.3 MP4 CENC 解密与容器结构还原

取得 16 字节密钥后，按 ISO/IEC 23001-7（Common Encryption）规范对 MP4 文件执行容器级原地解密：

1. **解析加密元数据**：读取 `moov`/`moof` 中的 `tenc`（Track Encryption Box）与 `senc`（Sample Encryption Box），提取每个视频样本对应的 **8 字节初始化向量（IV）**（整样本加密模式）；
2. **样本级解密**：使用 `16 字节密钥 + 样本 8 字节 IV` 执行 **AES-128-CTR** 解密，覆盖加密媒体数据；
3. **重写容器头**：将 `moov` 中的加密样本条目类型 `encv` 还原为真实明文编码标识（`hvc1` 或 `avc1`），并彻底剥离 `sinf`（Protection Scheme Information Box），输出符合标准 MP4 规范的明文文件。

### 5.4 FFmpeg 兼容转码与本地 Range 播放

解密完成后，还需迈过桌面播放器的最后一关——**编解码兼容性**：
- 若解密后的片源为 HEVC（`hvc1`），而宿主系统或 WebView2 未安装 HEVC 硬件解码扩展，则调用内置 `ffmpeg` 将其快速转码为几乎全平台原生支持的 **H.264 MP4**（若转码失败，仍保留回退机制尝试直接播放明文原片）。
- 成品文件落盘至本地缓存目录，按容量与数量执行淘汰策略（**最多保留 40 个文件或 1GB**），最后由内嵌本地 HTTP 服务以标准 `HTTP Range` 流形式喂给前端 `<video>`，实现拖动进度条秒开与零卡顿回放。

---

## 6. 数据归一化与排障手册

### 6.1 上游卡片字段归一化对照表

由于频道、分区、搜索与目录接口分别返回 `video_data`、`book_data`、`book_info` 等异构节点，解析层统一按以下优先级做字段归一化，屏蔽上游差异：

| 统一业务字段 | 上游候选字段（按降级优先级） |
| --- | --- |
| `series_id` | `series_id` → `book_id` |
| `title` | `title` → `book_name` |
| `cover` | `cover` → `detail_page_thumb_url` → `thumb_url` → `horiz_cover` |
| `heat` | `play_cnt`（格式化为万/亿热度）→ `read_count` → `read_cnt_text` → `rec_text` |
| `score` | `score` |
| `tags` | `pure_category_tags` / `tags` / `category`（按 `,` `，` `/` `·` `|` 空格切分，去重取前 4 个） |
| `episode_cnt` | `episode_cnt` → `serial_count` |
| `intro` | `video_desc` → `book_abstract_v2` → `abstract` → `sub_abstract` |

### 6.2 常见问题与排查对照

| 异常现象 | 根因分析与处理方案 |
| --- | --- |
| 备用播放通道返回 `0 bytes` 空响应 | 匿名设备指纹或签名在 `preload/v1` 触发风控拦截。请优先使用免签名主通道 `GET /reading/bookapi/video_tab/multi_video_model/v/`，或通过环境变量注入真机抓包的 `HONGGUO_DEVICE_ID` / `HONGGUO_INSTALL_ID` / `HONGGUO_COOKIE`。 |
| 播放页报 `MEDIA_ERR_DECODE` | 两个高频原因：一是片源尚未完成 CENC 解密或未移除 `sinf`/`encv`；二是明文片源为 HEVC 且本机缺少 HEVC 解码器，需启用 `ffmpeg` 自动转码为 H.264。 |
| 提示「本集仅提供 ByteVC2 片源」 | 上游 `video_list` 中所有清晰度档位均仅提供字节私有编码 `bytevc2`，当前常规解码器暂不支持解码。 |
| 验证接口连通性（回归测试） | 业务发现接口：`cargo test --lib -- --ignored site_live --nocapture`<br>目录与播放链路：`cargo test --lib -- --ignored appapi_live --nocapture` |

---

## 7. 总结与延伸阅读

这套红果短剧接入方案最值得借鉴的工程经验在于**务实的协议降维与端到端闭环设计**：

- 在发现与目录层，遵循 V5 签名与顺序敏感参数规范，同时通过多域名故障切换和并发批次去重弥补上游单次条数偏少的短板；
- 在核心播放层，发现了无需复杂签名的全集主通道，大幅降低了风控脆弱性，同时保留 V5 Gzip 备用通道作为容灾；
- 在媒体消费层，从 Range 并发提速、`spade_a` 密钥派生、MP4 盒级 CENC 解密到 FFmpeg 兜底转码，环环相扣地打通了从加密片源到浏览器原生 `<video>` 的最后一公里。

> **关联阅读**：如果你想进一步了解同一 `fqnovel.com` 上游体系在文字小说场景下的三层架构设计、DH+AES-256 正文解密与官方账号双向同步机制，请参阅姊妹篇：[番茄小说客户端三层 API 架构与协议实践解析](/posts/fanqie-novel-three-tier-api-architecture/)。
