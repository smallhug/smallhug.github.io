---
title: "番茄小说客户端三层 API 架构与协议实践解析"
date: "2026-12-05T04:50:00+08:00"
tags: "API设计, Rust, 逆向工程, 架构"
status: "PUBLISHED"
summary: "深入剖析基于 Rust 多 Crate 构建的番茄小说三层 API 体系，涵盖匿名设备池签名与 DH+AES-256 正文解密、抓取与账号通道的物理隔离、Web 扫码登录状态机、云端书架与阅读进度双向同步，以及本地 HTTP 服务设计。"
---

## 1. 引言与三层架构全景

在构建一个功能完整的第三方桌面/本地小说阅读器时，如果将「内容抓取」「官方账号同步」与「本地存储服务」混杂在同一套 HTTP 客户端与路由体系中，不仅会让模块职责边界模糊，更会带来严重的风控耦合——一旦高频正文拉取触发上游风控，极易牵连真实用户的登录态与账号安全。

一套成熟的工程实践是将整个客户端的接口能力拆分为**三层解耦的 API 体系**，分别承担上游内容聚合、官方账号双向同步与本地服务暴露三种职责：

```text
+-------------------------------------------------------------------------+
|                    调用方（Desktop / CLI / 外部工具）                     |
+-----------------------+---------------------------+---------------------+
                        |                           |
                        v                           v
+---------------------------------------+  +------------------------------+
|  第一层：上游内容与发现 (fqapi-core)   |  | 第二层：官方账号同步          |
|  - 内部统一分发路由 /api/v1/* (11个)   |  | (novel-desktop)              |
|  - 匿名设备池签名 (DeviceSigned)       |  | - 独立 FanqieAccountClient   |
|  - DH 握手 + AES-256 批量解密正文      |  | - 扫码登录 / CSRF / 手动跟跳  |
|  - 不携带任何用户 Cookie               |  | - 云端书架 & 进度双向同步     |
+-------------------+-------------------+  +--------------+---------------+
                    |                                     |
        [ 物理隔离：独立 reqwest::Client 与状态存储，绝不共享 Cookie/指纹 ]
                    |                                     |
                    v                                     v
      fqnovel.com / snssdk.com                     fanqienovel.com
          (App 上游协议)                            (Web 官方接口)

+-------------------------------------------------------------------------+
|                  第三层：本地 HTTP 服务 (novel-server)                   |
|  - 默认监听 http://127.0.0.1:3210 (9个本地无鉴权路由)                    |
|  - 整合 fqapi-core 与 SQLite 本地书库，提供缓存正文、任务管理与 TXT 导出  |
+-------------------------------------------------------------------------+
```

### 三层能力总览

| 所属模块 | 核心职责 | 接口数 | 通道与认证方式 |
| --- | --- | --- | --- |
| `fqapi-core` | 书籍目录、加密正文、搜索、推荐、榜单、书评/段评/回复、相似推荐、作者、频道 | 11 | 匿名设备池签名（`DeviceSigned`），不携带用户 Cookie |
| `novel-desktop` | 官方扫码登录、用户信息、退出登录、云书架、阅读进度双向同步 | 11 | 独立 Web Cookie + `x-tt-passport-csrf-token` |
| `novel-server` | 健康检查、本地书库、下载/导出任务、目录、章节缓存与 TXT 导出 | 9 | 本地 HTTP（无鉴权，默认端口 `3210`） |

> **核心安全边界**：`fqapi-core`（匿名正文抓取与发现）与 `FanqieAccountClient`（真实账号、书架与进度同步）使用完全隔离的 `reqwest::Client` 实例和独立持久化状态，两者**绝不共享 Cookie 或设备指纹**。这种隔离从架构层面切断了抓取行为对用户账号的污染风险。

---

## 2. 第一层：上游内容与发现 API（`fqapi-core`）

`fqapi-core` 负责将上游复杂的设备参数注入、签名计算、域名分流与加解密逻辑收口，通过 `fqapi_core::dispatch`（定义于 `crates/fqapi-core/src/endpoints/router.rs`）统一映射为 11 个内部 `/api/v1/*` 语义化路由，供上层的 `novel-fetcher`、`novel-desktop`、`novel-server` 与 `novel-cli` 复用。

### 2.1 上游域名分工与设备池注入

上游请求按业务类型分流到两个核心 Host，所有接口均返回标准上游 JSON（通常以 `code: 0` 表示成功，`data` 承载业务数据）：

- **常规发现与元数据 Host**：`https://api5-normal-sinfonlineb.fqnovel.com`
- **加密正文批量拉取 Host**：`https://novelfm-hl.snssdk.com`

在发出请求前，`fqapi-core` 会自动从匿名设备池挑选设备身份，注入 `device_id`、`iid`（`install_id`）以及对应的 Android 客户端标识，并完成签名：
- 常规业务接口默认使用 `aid=1967`、`app_name=novelapp`、`version_code=72432`（部分老协议接口使用 `65132` 或 `58932`）；
- 正文批量接口使用独立的 `aid=3040`。

### 2.2 书籍详情、全量目录与正文解密

#### 1. 获取书籍详情与全量目录

- **内部路由**：`GET /api/v1/books/{book_id}/directory`（Handler：`directory`）
- **上游端点**：`GET https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/directory/all_items/v`

传入路径参数 `book_id`（番茄书籍纯数字 ID，如 `7143038691944959011`），一次请求即可拿全书籍元信息与全量章节表：

- `data.book_info`：包含 `book_name`（书名）、`author`（作者）、`detail_page_thumb_url` / `thumb_url`（封面）、`cover_primary_color`（封面主色，便于前端做沉浸式渐变背景）、`book_abstract_v2` / `abstract`（简介）、`score`（评分）、`word_number`（字数）、在读人数、连载状态、分类标签、主角名及最新章节信息。
- `data.item_data_list[]`：全量章节数组，每项包含 `item_id`、`title`、`chapter_word_number`、`volume_name`（分卷名）、`first_pass_time`（发布时间）以及 **`version`（章节版本号）**。

> **工程提示**：务必在本地缓存目录时保留章节的 `version` 字段——后续查询章节段落评论（段评）与段评计数时，需要将其作为 `item_version` 传入上游。

#### 2. 批量获取并解密章节正文

- **内部路由**：`GET /api/v1/chapters/full`（Handler：`full`）
- **上游端点**：`POST https://novelfm-hl.snssdk.com/novelfm/playerapi/full/mget/v1/`

| 参数名 | 位置 | 必填 | 说明 |
| --- | --- | --- | --- |
| `book_id` | Query | 是 | 书籍 ID |
| `item_ids` | Query | 是 | 章节 ID 列表，支持逗号分隔（`1,2,3`）或 JSON 数组（`["1","2"]`），**单次上限 3000 章** |

上游返回的正文是加密密文，`fqapi-core` 在内部透明完成了两步密码学处理：
1. 执行 **CM Diffie-Hellman（DH）密钥协商握手**，获取当前会话密钥；
2. 对每个章节的 **AES-256 密文** 执行解密，同时产出两份结果挂载在 `data.item_infos` 下：
   - `content`：清洗后的纯文本正文，适合 TXT 导出与快速检索；
   - `raw_html`：保留 `<p idx="...">` 段落索引和 `<img>` 插图标签的原始 HTML，供 `novel-fetcher` 解析为结构化的 `ContentBlock::Paragraph` 与 `ContentBlock::Image`，同时也为段评锚点定位提供了精确的 `idx` 坐标。

### 2.3 搜索、推荐、频道与分类榜单

#### 1. 全站搜索与本地派生热搜/联想

- **内部路由**：`GET /api/v1/search`（Handler：`search`）
- **上游端点**：`GET https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/search/tab/v`

| 参数名 | 位置 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `query` 或 `q` | Query | 是 | — | 搜索关键词（书名/作者/主角），优先读取 `query` |
| `offset` | Query | 否 | `0` | 分页偏移量 |
| `count` | Query | 否 | `10` | 每页返回条数 |
| `tab_type` | Query | 否 | `1` | 搜索 Tab 类型（由响应 `search_tabs[].tab_type` 动态驱动） |
| `passback` | Query | 否 | 同 `offset` | 分页透传游标 |

**实测解析与降级策略**：
- 上游响应顶层 `search_tabs[]` 实际返回 9 个标签页，但只有 **`综合(1)`、`听书(2)`、`书籍(3)`** 能够解析出有效 `data[].book_data[]` 书籍列表，桌面端过滤其余 Tab 只展示这三类。
- 原上游搜索联想词（`/api/v1/search/suggest`）与热门搜索（`/api/v1/search/hot`）在当前版本均返回 `HTTP 404`。为保持上层体验不中断，`novel-fetcher` 在应用层采用了**本地派生兜底**：
  - `search_suggest`：直接调用 `/api/v1/search` 取前 8 条结果，抽取书名与作者名作为联想建议；
  - `hot_search`：拉取默认推荐榜，截取前 12 本书名作为热搜词。

#### 2. 书城频道表与首页推荐

频道列表与首页推荐共用同一上游端点 `GET https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/bookmall/tab/v`，分别封装为两个内部路由：

- **频道表**：`GET /api/v1/recommend/channels`（参数：`tab_type=2`、`last_tab_type=-1`）
  - 从 `data.tab_item[]` 提取完整频道，纯小说阅读场景仅保留 **`推荐(2)`、`小说(25)`、`经典(11)`、`知识(12)`、`短篇(103)`、`新书(31)`**，过滤掉听书、看剧、视频、漫画与商城频道。
- **首页推荐**：`GET /api/v1/recommend/homepage`
  - 接收 `tab_type`（默认 `2`）、`offset`（默认 `0`，下一页传 `next_offset`）、`client_template`（默认 `0`）、`session_id`（会话翻页标识，下一页回传上次响应值）。
  - 响应 `data.tab_item[]` 包含当前频道的分组书单 `cell_data[]`（含 `cell_name` 与 `book_data[]`），以及顶层 `session_id`、`next_offset`、`has_more`。
  - **关键联动**：`novel-fetcher` 会自动从 `cell_data[]` 中识别名称含「排行」或匹配默认榜单容器 ID 的 cell，记录其 `cell_id` 供后续分类榜单接口复用。（注：实测推荐 Tab 经常在首页即返回 `has_more=false`。）

#### 3. 分类榜单体系（11 种榜单）

- **内部路由**：`GET /api/v1/rank/{rank_id}`（Handler：`rank_data`）
- **上游端点**：`GET https://api5-normal-sinfonlineb.fqnovel.com/reading/bookapi/bookmall/cell/change/v1/`

核心参数包括路径 `rank_id`（即榜单容器 `cell_id`，传入空值或 `"1"` 时自动回退为默认容器 `7098235271900037133`），以及 Query 参数 `algo_type`（默认 `101`）、`genre_tab`（默认 `2`，枚举：`2`=小说、`3`=出版、`4`=短剧、`5`=漫剧、`6`=听书、`7`=短篇）、`offset`（`0`）、`limit`（`20`）、`gender`（`2`，同步映射 `cell_gender`）、`rank_sub_info_id`（`2`）、`rank_sub_info_type`（`0`）、`list_type`（`daily`）、`book_type`（`0`）。

11 种已验证的 `algo_type` 榜单对照如下：

| `algo_type` | 榜单名称 | `algo_type` | 榜单名称 |
| --- | --- | --- | --- |
| `101` | 推荐榜 | `200` | 巅峰榜 |
| `100` | 完本榜 | `208` | 书荒榜 |
| `108` | 新书榜 | `111` | 阅读榜 |
| `109` | 追更榜 | `207` | 书友榜 |
| `102` | 黑马榜 | `188` | 礼物榜 |
| `205` | 作者榜 | — | — |

> **实测适配细节**：
> 1. **作者榜（`205`）异构解析**：实测 `205` 依然返回 `book_data[]`，其中作者信息藏在每条记录的 `original_author_infos[]`（`AuthorIdStr` / `AuthorName`）中，`book_name` 为其代表作；同时解析层需兼容 `author_data[]` 与 `user_data[]` 等可能结构。
> 2. **筛选参数边界**：在固定 `cell_id` 下，`gender` 与 `genre_tab` 仅影响排序或局部子集，无法稳定切换男/女频或作品形态，需要配合动态榜单 `cell_id` 才能真正实现多维切换。

#### 4. 相似推荐与作者主页

| 能力 | 内部路由 | 上游端点 | 参数与返回要点 |
| --- | --- | --- | --- |
| 相似推荐 | `GET /api/v1/books/{book_id}/related` | `GET /reading/reader/book/recommend_data_plan/v` | Path: `book_id`；返回 `data.cell_data[].book_data[]` 及分页字段 `has_more`/`next_offset` |
| 作者信息 | `GET /api/v1/authors/{author_id}` | `GET /reading/user/basic_info/get/v` | Path: `author_id`（来自目录 `book_info.author_id`，形如 `2_6914903776998462727`）；返回 `user_id`、`user_name`、`user_avatar`、`description`、`author_book_num`、`fans_num` 及 `author_book_info[]` |

### 2.4 书评、段评与楼中楼互动体系

番茄小说的阅读互动由三个接口协同构成，其中最巧妙的设计是**全书书评、正文段评与章末评论复用同一个上游评论列表端点**，仅通过参数组合区分语义。

#### 1. 书评与段评统一列表

- **内部路由**：`GET /api/v1/books/{book_id}/reviews`（Handler：`book_reviews`）
- **上游端点**：`POST https://api5-normal-sinfonlineb.fqnovel.com/novel/commentapi/comment/list/{group_id}/v1`

下表对比了三种场景的参数矩阵：

| 参数名 | 全书书评（默认） | 正文第 N 段段评 | 章末评论 | 说明 |
| --- | --- | --- | --- | --- |
| `group_id` | `{book_id}` | `{item_id}` | `{item_id}` | 评论宿主 ID |
| `group_type` | `1` | `15` | `15` | `1`=书籍，`15`=章节 |
| `comment_source` | `1` | `2` | `2` | `1`=书评区，`2`=章节段评 |
| `comment_type` | `2` | `1` | `1` | `2`=书评，`1`=段评 |
| `server_channel` | `7` | `0` | `0` | 书评固定 `7`，段评固定 `0` |
| `para_index` | `0`（忽略） | `N`（来自 `<p idx="N">`） | **`10000`** | `10000` 为上游约定的章末评论专用桶 |
| `item_version` | 空 | 章节 `version` | 章节 `version` | 来自全量目录接口 |
| `sort` | `1` / `3` | `1` / `3` | `1` / `3` | **`1`=最热， `3`=最新**（实测 `2` 返回空） |

辅助分页参数还包括 `count`（默认 `20`）、`cursor`（游标分页，下一页传上次响应的 `data.common_list_info.cursor`）、`fold_type`（默认 `1`）与 `item_count`（默认 `0`）。响应体 `data.data_list[]` 中每条评论包含 `comment.comment_id`、正文 `comment.common.content.text`、用户信息 `comment.common.user_info.base_info`、星级 `comment.expand.score`、点赞/回复统计 `comment.stat.{digg_count, reply_count}` 与创建时间戳。

典型调用示例：

```http
# 最热全书书评
GET /api/v1/books/{book_id}/reviews?count=20&sort=1&cursor=

# 最新全书书评
GET /api/v1/books/{book_id}/reviews?count=20&sort=3&cursor=

# 第 N 段段评（将 para_index 改为 10000 即为章末评论）
GET /api/v1/books/{book_id}/reviews?group_id={item_id}&group_type=15&comment_source=2&comment_type=1&server_channel=0&sort=1&para_index={N}&item_version={version}&count=20&cursor=
```

#### 2. 章节各段落段评计数（气泡角标）

- **内部路由**：`GET /api/v1/chapters/{item_id}/ideas`（Handler：`idea_list`）
- **上游端点**：`POST https://api5-normal-sinfonlineb.fqnovel.com/novel/commentapi/idea/list/{item_id}/v1/`
- **参数**：Path `item_id`，Query `item_version`（目录版本号）、`comment_source`（默认 `3`）。
- **返回结构**：`data.data` 为以段落索引为 Key 的字典（如 `{"0": {"count": 12}, "3": {"count": 5}, "10000": {"count": 48}}`）。`novel-fetcher` 会自动把 `10000` 拆出归入 `ChapterIdeas.chapter_end`，其余归入 `ChapterIdeas.paragraphs`，用于在阅读器段落末尾渲染段评气泡。

#### 3. 评论楼中楼回复列表

- **内部路由**：`GET /api/v1/comments/{comment_id}/replies`（Handler：`comment_replies`）
- **上游端点**：`POST https://api5-normal-sinfonlineb.fqnovel.com/novel/commentapi/reply/list/{comment_id}/v1/`
- **参数**：Path `comment_id`（父评论 ID），Query 必填 `book_id`、`group_id`（书评为 `book_id`，段评为 `item_id`），可选 `count`（默认 `10`）、`cursor`（游标分页）。

---

## 3. 第二层：官方账号与双向同步 API（`novel-desktop`）

官方账号通道实现于 `crates/novel-desktop/src/account.rs`（`FanqieAccountClient`），直接对接 `https://fanqienovel.com` 的官方 Web 接口，提供与官方 App 完全一致的云端书架与阅读进度漫游能力。

### 3.1 会话管理、CSRF 镜像与手动重定向

为了在无浏览器环境中稳定模拟 Web 登录态，`FanqieAccountClient` 严格遵循以下 HTTP 协议约定：

1. **固定来源与指纹**：始终携带 `Origin: https://fanqienovel.com`、`Referer: https://fanqienovel.com/` 以及标准桌面 Chrome `User-Agent`。
2. **增量 Cookie Jar**：每次响应解析全部 `Set-Cookie` 并与当前会话增量合并（显式处理过期或 `Max-Age=0` 的删除指令）。
3. **Passport CSRF 双写校验**：调用 `/passport/web/*` 路径时，自动从本地 Cookie 池提取 `passport_csrf_token`（若无则回退 `passport_csrf_token_default`），镜像写入请求头 `x-tt-passport-csrf-token`。
4. **禁止自动跳转，手动跟跳捕获 Cookie**：HTTP 客户端**显式关闭自动重定向**。原因是扫码确认后服务端返回的 `redirect_url` 往往会经历多次 302 跳转并在中间节点下发核心认证 `Set-Cookie`；客户端需要手动跟踪最多 **6 跳**，逐跳收集并合并沿途的所有 Cookie，才能建立完整有效的登录态。

### 3.2 二维码扫码登录完整状态机

整个扫码登录流程基于 Passport Web SDK（`aid=2503`、`account_sdk_source=web`、`sdk_version=2.2.6-beta.2`）构建，分为「获取二维码 → 状态轮询 → 手动跟跳补全 Cookie → 三级兜底拉取用户信息」四个阶段：

```text
[GET /passport/web/get_qrcode/]
   ├─ 捕获 Set-Cookie: passport_csrf_token
   └─ 返回 Base64 PNG 二维码 + token + expire_time
            │
            v  (每隔 1.8s 携带 Cookie + CSRF 头轮询)
[GET /passport/web/check_qrconnect/?token=...]
   ├─ new / 1      ──► 等待扫码，继续轮询
   ├─ scanned / 2  ──► 提示用户在手机端（番茄/抖音/作家助手）确认
   ├─ expired / 4  ──► 停止轮询，提示刷新二维码
   ├─ refused / 5  ──► 用户取消登录，停止轮询
   └─ confirmed / 3
            │
            v
[收集响应 Set-Cookie；若有 data.redirect_url，手动跟跳 ≤ 6 跳补全登录 Cookie]
            │
            v
[三级兜底拉取用户信息]
   1. GET /api/user/info
   2. GET /api/reader/user/info
   3. GET /passport/web/account/info/?aid=2503&account_sdk_source=web (带 CSRF 头)
```

#### 接口细节速查

- **获取二维码**：`GET https://fanqienovel.com/passport/web/get_qrcode/?next=https://fanqienovel.com&aid=2503&account_sdk_source=web&sdk_version=2.2.6-beta.2`（需 CSRF 头）。当 `message == "success"` 且 `data.error_code == 0` 时，取 `data.token`、`data.qrcode`（Base64 PNG）与 `data.expire_time`（秒级时间戳）。
- **轮询状态**：`GET https://fanqienovel.com/passport/web/check_qrconnect/`（同上 Query 参数外加 `token`，需 CSRF 头）。
- **用户信息字段兼容**：由于三个兜底接口字段命名不完全一致，解析器按以下别名做归一化：
  - `user_id` ← `user_id` / `uid` / `id`
  - `name` ← `name` / `screen_name` / `user_name` / `nickname`
  - `avatar_url` ← `avatar_url` / `avatar` / `user_avatar`
  - `is_vip` ← `is_vip` / `vip` / `vip_status`
- **退出登录**：`GET https://fanqienovel.com/passport/web/logout/?aid=2503&account_sdk_source=web`（需 CSRF 头），通知服务端销毁会话并同步清空本地 SQLite `kv_settings` 中的 `fanqie_account_session`。

### 3.3 云端书架与阅读进度双向同步

获得有效登录态 Cookie 后，即可在本地 SQLite 与云端之间执行书架和进度的双向同步。

#### 1. 云端书架（拉取 / 加入 / 移出）

书架系列接口统一附加固定 Query 参数：`aid=1967&iid=0&version_code=57700&update_version_code=57700`。

| 操作 | 方法与路径 | 说明 |
| --- | --- | --- |
| 拉取书架 | `GET /reading/bookapi/bookshelf/info/v:version/` | `code == 0` 时兼容解析 `data.book_shelf_info[]`，提取 `book_id`、`book_type`、`group_name`、`add_shelf_time`、`modify_time`、`asterisked` |
| 加入书架 | `POST /reading/bookapi/bookshelf/add/v:version` | JSON Body，客户端按**每批最多 20 本**分片提交 |
| 移出书架 | `POST /reading/bookapi/bookshelf/delete/v:version/` | JSON Body，同样按**每批最多 20 本**分片提交 |

加入与移出书架的请求体结构高度对称（移出时去掉 `add_book_source` 字段即可）：

```json
{
  "identify_data": [
    {
      "asterisked": false,
      "modify_time": 1733200000000,
      "book_type": 0,
      "book_id": "7143038691944959011"
    }
  ],
  "add_book_source": 1
}
```

> 注意：`modify_time` 为**毫秒级** Unix 时间戳，`add_book_source` 固定传 `1`，`book_type` 默认为 `0`。

#### 2. 云端阅读进度（拉取 / 单本上报 / 批量上报）

- **拉取进度**：`GET https://fanqienovel.com/api/reader/book/progress`
  - 返回各书的 `book_id`、`item_id`、`index`（1-based 章节序号）、`read_progress`、`read_timestamp`（**秒级** Unix 时间戳）与 `genre_type`。
- **单本上报**：`POST https://fanqienovel.com/api/reader/book/update_progress`

```json
{
  "book_id": "7143038691944959011",
  "item_id": "7143038691944959999",
  "read_progress": 0,
  "index": 12,
  "read_timestamp": "1733200000",
  "genre_type": 0
}
```

- **批量上报**：`POST https://fanqienovel.com/api/reader/book/batch_update_progress`，将多本进度以 `book_id` 为 Key 聚合在 `book_read_progress` 字典内一次性提交：

```json
{
  "book_read_progress": {
    "7143038691944959011": {
      "book_id": "7143038691944959011",
      "item_id": "7143038691944959999",
      "read_progress": 0,
      "index": 12,
      "read_timestamp": "1733200000",
      "genre_type": 0
    }
  }
}
```

> **类型陷阱提醒**：在进度上报 JSON 中，`read_timestamp` 是**字符串形式的秒级时间戳**（`"1733200000"`），而云书架增删接口里的 `modify_time` 是**数值型的毫秒级时间戳**（`1733200000000`），序列化时切勿混用。

---

## 4. 第三层：本地 HTTP 服务 API（`novel-server`）

`novel-server`（定义于 `crates/novel-server/src/lib.rs`）是一个纯粹的本地 API 服务（不内置 Web UI），默认监听 `http://127.0.0.1:3210`（可通过环境变量 `PORT` 覆盖），用于在无桌面界面环境或外部脚本集成场景下，直接操作本地 SQLite 书库、读取缓存正文、管理下载任务与导出 TXT。

> **路由边界说明**：第一层的 `/api/v1/*` 是 `fqapi-core` 的进程内分发路径，**并未直接暴露**在 `novel-server` 的 HTTP 端口上；外部程序可直接访问的本机路由均为本节列出的 `/api/*` 端点。

### 快速连通性验证

启动服务后，可通过只读健康检查确认内容源与本地书库是否就绪：

```bash
curl http://127.0.0.1:3210/api/health
# 典型响应：{"ok": true, "source": true, "repository": true}
```

其中 `source` 表示上游内容源是否初始化成功，`repository` 表示本地 SQLite 存储库是否就绪。

### 本地 HTTP 路由速查表

| 方法 | 路径 | 参数 | 返回说明 |
| --- | --- | --- | --- |
| `GET` | `/api/health` | 无 | `{"ok": true, "source": bool, "repository": bool}` |
| `GET` | `/api/library` | 无 | 本地 SQLite 书架列表（`Vec<BookSummary>`，含缓存章数、阅读进度、`cloud_status` 等） |
| `GET` | `/api/jobs` | 无 | 所有下载/导出任务记录（`Vec<Job>`） |
| `POST` | `/api/jobs/{id}/cancel` | Path: `id`（`i64`） | 取消运行中任务，返回 `{"id": id, "state": "cancelled"}` |
| `GET` | `/api/books/{id}/directory` | Path: `id` | 调用上游实时拉取书籍元信息与全量目录（`Directory`） |
| `GET` | `/api/books/{id}/chapters` | Path: `id` | 返回该书已缓存在本地的章节列表 |
| `GET` | `/api/books/{id}/chapters/{item_id}` | Path: `id`, `item_id` | 从上游实时拉取并解密单章正文（`ChapterContent`，含 `text` 与 `blocks`） |
| `GET` | `/api/books/{id}/chapters/{item_id}/text` | Path: `id`, `item_id` | 读取本地已缓存的单章纯文本 `{"id", "text"}`；未缓存返回 `404` |
| `GET` | `/api/books/{id}/export` | Path: `id`；Query 见下表 | 批量抓取区间章节、保存本地快照并导出 `{book_id}.txt`，返回 `{"path", "chapters", "job_id"}` |

#### `/api/books/{id}/export` 区间导出参数

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `start` | `usize` | 否 | 起始章节序号（默认从第 1 章开始） |
| `end` | `usize` | 否 | 结束章节序号（默认到末章） |
| `concurrency` | `usize` | 否 | 并发抓取请求数 |
| `batch_size` | `usize` | 否 | 单批次拉取章数 |

#### 错误码语义约定

- `404 Not Found`：书籍、本地缓存章节或指定任务 ID 不存在；
- `502 Bad Gateway`：上游内容源请求失败或本地存储读写异常；
- `503 Service Unavailable`：内容源（`source`）或本地书库（`repository`）尚未完成初始化。

---

## 5. 总结与延伸阅读

回顾这套三层 API 架构，真正值得在其他桌面端或跨端内容客户端中复用的设计理念有四点：

1. **职责与风控物理隔离**：将匿名内容抓取与真实用户账号拆分为独立的 HTTP Client 与状态存储，避免业务耦合与账号风控穿透。
2. **语义收口与容错降级**：在内部路由层统一消化上游多域名、加密握手、异构字段（如作者榜与用户信息三级兜底）与上游 404 接口的本地派生。
3. **协议细节的显式控制**：诸如关闭自动重定向以手动捕获 6 跳 `Set-Cookie`、CSRF Cookie 镜像双写、批量操作 20 本分片等细节，决定了客户端在真实网络环境下的长期稳定性。
4. **本地优先与可编程扩展**：通过轻量级 `novel-server` 将缓存、任务队列和导出能力开放给本机工具链，兼顾交互体验与自动化脚本需求。

> **关联阅读**：如果你对同一 `fqnovel.com` / `snssdk.com` 上游生态在**短视频与短剧领域**的协议形态、V5 签名机制以及 CENC 加密视频解密感兴趣，可以继续阅读姊妹篇：[红果短剧官方 App 接口协议与 CENC 片源解密全链路解析](/posts/hongguo-short-drama-api-and-cenc-decryption/)。
