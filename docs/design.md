# 设计与参考记录

核对日期：2026-11-13。Issue #9 与用户本轮确认优先；最新音频、限速与续跑规则见末节，早期 Issue 的说明保留为历史记录，采用 Cloudflare Worker；代理默认 auto；新增目标补发未发送歌曲；默认偏好 audio；权限放 D1；Worker 使用 Infisical Cloud 的 Secret Sync。

## GitHub 检索与候选比较

已在 GitHub 搜索 `youtube music innertube`，找到 Metrolist、InnerTune 等候选，并进一步核对用户指定的 NeriPlayer 与 Python 备选 ytmusicapi。用于接口设计参考的候选均有明确许可证、较高星数、近期提交和已处理问题。

| 项目 | 维护与许可（核对时） | 实现、依赖 | 已知问题与本项目取舍 |
|---|---|---|---|
| [NeriPlayer](https://github.com/cwuom/NeriPlayer) | 4170 星；2026-11-11 有提交；GPL-3.0；#652/#653 有响应并关闭 | Kotlin/Android，OkHttp、JSON、浏览器认证、Innertube browse/player、独立播放仓库 | WebView 兼容问题、播放签名/挑战、分页中断。借鉴凭据上下文、分页及音源选择的职责划分；不引入 Android 栈，不复制 Kotlin；本项目遇到中断丢弃整份列表，防止错误基线 |
| [ytmusicapi](https://github.com/sigma67/ytmusicapi) | 3115 星；2026-11-04 有提交；MIT；#1025 修复重复 videoId 的问题 | Python、requests，浏览器 headers 认证、LM 收藏列表、browse continuation | 非官方接口会随 YouTube 改动，登录凭据有时失效。复用锁定版库作为方案 A 备用，浏览器登录态仍是唯一认证来源 |

研究过的具体源文件：

- [YouTubeMusicClient.kt](https://github.com/cwuom/NeriPlayer/blob/master/modules/platform/src/main/java/moe/ouom/neriplayer/platform/youtube/api/client/YouTubeMusicClient.kt)：收藏/歌单 browseId、续页、认证上下文。
- [YouTubeMusicPlaybackRepository.kt](https://github.com/cwuom/NeriPlayer/blob/master/modules/platform/src/main/java/moe/ouom/neriplayer/platform/youtube/repository/YouTubeMusicPlaybackRepository.kt)：播放信息和音源选择。
- [PlayerManagerUrlExtensions.kt](https://github.com/cwuom/NeriPlayer/blob/master/modules/playback/runtime/src/main/java/moe/ouom/neriplayer/core/player/url/PlayerManagerUrlExtensions.kt)：播放器与音源解析的分层。
- [ytmusicapi playlists.py](https://github.com/sigma67/ytmusicapi/blob/main/ytmusicapi/mixins/playlists.py)：LM → VLLM，get_playlist(limit=None) 与续页。

这些项目的许可证不转授权其媒体内容。本仓库自行编写实现，没有复制来源不明的代码或把 GPL 源码直接改写放入 MIT 文件。

## 使用的基础组件

- [DrissionPage](https://github.com/g1879/DrissionPage)：用户指定，锁定 4.1.1.4。[官方浏览器配置文档](https://www.drissionpage.cn/browser_control/browser_options/) 用于用户目录、自定义 ini、有头浏览器。其[自定义许可](https://github.com/g1879/DrissionPage/blob/master/LICENSE)限制商业使用，不能把它视为 MIT；本项目许可不替代依赖许可。
- [Mihomo](https://github.com/MetaCubeX/mihomo)：MIT，35705 星，核对时当天仍有提交。使用官方 TUN/controller 能力，不自行实现代理内核。
- [Infisical CLI](https://github.com/Infisical/cli)：锁定 0.45.6，检查该 tag 的 `packages/util/auth.go`，确认 login 支持 `INFISICAL_UNIVERSAL_AUTH_CLIENT_ID/SECRET`。显式 login 获取短期 Token，再用 run 注入密钥；凭证不放命令参数。[CLI #212](https://github.com/Infisical/cli/issues/212) 说明不能凭空假定所有命令都能自动推断认证。
- [Cloudflare D1 binding API](https://developers.cloudflare.com/d1/worker-api/d1-database/)：Worker 使用绑定和参数化语句；Runner 使用官方 REST query。Schema 在真实 SQLite 上测试，部署仍需 D1 集成验收。
- [Cloudflare R2 条件操作](https://developers.cloudflare.com/r2/api/s3/api/)：使用 S3 兼容接口、If-Match/If-None-Match、ETag，上传单独版本后才更新主对象。
- [Telegram sendAudio](https://core.telegram.org/bots/api#sendaudio)：当前官方播放器格式 MP3/M4A、Bot 文件限制 50 MB；实现留余量使用 49 MB。
- [Infisical Cloudflare Workers Secret Sync](https://infisical.com/docs/integrations/secret-syncs/cloudflare-workers)：独立目录同步 Worker Secrets；应用只请求各自目录。当前复用 Example Project 身份，身份本身不再保证 Runner 与 Worker 目录互相隔离。

Infisical 0.45.6 Linux amd64 包 SHA-256 为 `b427391e76113e351fa0509d6493cb400577dec26b28afb462c2c2f9c5a37d4d`；Mihomo 1.19.34 Linux amd64-v1 包为 `0c07340a01408d033dda4088ea2a4c1e4d82aeed7b2f84f7c046e93b6ff3290c`。来源是对应官方 GitHub Release asset digest，固定在安装脚本，运行时不接受未经校验的最新包。

## Infisical 共用身份的部署决定

用户已选择将密钥复制到 Example Project 的 prod `/tgmusic/github-actions`、`/tgmusic/cloudflare-worker`、`/tgmusic/shared`，复用其现有项目级身份，避免新增机器身份额度阻塞。运行代码已有 `INFISICAL_PROJECT_ID` 和 `INFISICAL_SECRET_PATH` 参数，因此只修改部署定位和文档，不新增前缀映射逻辑。原项目副本保留用于回退，不删除或变更其他应用的配置。

参考 [Infisical 官方 GitHub 机器身份文档](https://github.com/Infisical/infisical/blob/main/docs/documentation/platform/identities/machine-identities.mdx)和[官方文件夹说明](https://infisical.com/docs/documentation/platform/folder)：项目级身份只能访问自身项目，组织级身份才可加入多个项目；文件夹可按路径组织多个应用。当前共享身份沿用其原有权限，文件夹只防止应用取错配置，不提供仓库之间的权限隔离。这是用户对原独立身份方案的明确调整。

GitHub 启动 Secrets 仍只有 INFISICAL_CLIENT_ID 和 INFISICAL_CLIENT_SECRET，使用 [GitHub 官方 REST API 加密方案](https://docs.github.com/en/rest/guides/encrypting-secrets-for-the-rest-api)和 [PyNaCl](https://github.com/pyca/pynacl) 的 libsodium sealed box 写入。配置时仅在忽略的运行目录安装预构建 wheel，不编译、不加入应用依赖；不自行实现加密协议。

## Docker 登录与上传方式

沿用预构建的 [LinuxServer Chromium](https://github.com/linuxserver/docker-chromium)，浏览器与 Python 工具容器使用固定镜像摘要。Observer 只连接容器内的 DevTools；宿主只发布 127.0.0.1 的桌面端口。检测到 YouTube Music 登录有效后，宿主停止整个浏览器容器，再归档完整 ini 与完整用户目录，避免镜像的进程守护在归档期间重启 Chromium。完整目录包括缓存与空目录，只排除 Singleton 运行锁和 DevToolsActivePort。

恢复工作时检索并比较了两个已在本项目使用的上传候选：

| 项目 | 本轮核对的维护与许可 | 依赖与适用范围 | 决定 |
|---|---|---|---|
| [Cloudflare workers-sdk / Wrangler](https://github.com/cloudflare/workers-sdk) | 4719 星，近期持续提交，Apache-2.0；维护者已响应 [#13000](https://github.com/cloudflare/workers-sdk/issues/13000)，转为功能讨论 [#13169](https://github.com/cloudflare/workers-sdk/discussions/13169) | 已安装 CLI 4.160.1；Node.js；可利用现有登录管理 R2/D1 | 实际读取 CLI help 及官方 [`packages/wrangler/src/r2/helpers/object.ts`](https://github.com/cloudflare/workers-sdk/blob/main/packages/wrangler/src/r2/helpers/object.ts) 对应实现，确认 `r2 object put` 没有 If-Match/If-None-Match 与自定义元数据参数；不用于替换档案条件上传 |
| [boto3](https://github.com/boto/boto3) | 9937 星，近期持续提交，Apache-2.0；项目现有依赖及远端存储测试已经使用 | Python、botocore；需桶级 R2 S3 凭证；支持现有条件请求和元数据 | 保留现有客户端，继续先写独立版本，再条件更新主对象，不引入新 SDK |

官方 [R2 CLI 参考](https://developers.cloudflare.com/workers/wrangler/commands/r2/)与 [R2 条件操作](https://developers.cloudflare.com/r2/api/s3/conditional-operations/)分别说明两个接口的能力。CLI 优先意味着先检查其能力；不会把缺失的条件上传换成“先 get 再无条件 put”，也不假定官方 REST 对象上传接口支持未列出的条件和校验元数据。以上仅参考经过核对的设计，没有复制开源实现。

Docker 登录入口不要求 D1/Telegram 配置，因而没有取得同步主流程的 D1 租约。它在打开浏览器前读取主档案 ETag，上传时沿用该 ETag；首次档案则使用 If-None-Match。冲突保留云端当前对象与本地加密副本，交由用户核对后重新开展登录流程。

真实档案读回时发现，不能仅凭 `Default/Cache` 是否存在判断有无缓存：User Data 中还包括 GPUCache、Service Worker/CacheStorage 等缓存。本次档案共 673 项，其中 238 项路径与缓存有关。按 [Chromium 官方目录说明](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/user_data_dir.md#User-Cache-Directory)，Linux 的网页磁盘缓存也可能位于 User Data 之外的 `~/.cache/chromium`。当前归档范围是完整 Chromium User Data 与 ini，不包含外部 XDG 缓存或整个桌面容器配置目录。此次修正的是临时核对条件与文档描述，没有改归档代码。

## 状态与失败边界

D1 保存 installation、targets、history、roles、admin_targets、审计及命令限频。R2 保存独立安装标识、加密档案、逐首发送回执及 latest.md。安装标识及历史预计条数用于区分真实首次安装与意外数据丢失。

首次初始化只由 manage bootstrap 显式执行。旧 baseline/all 配置兼容保留，但 Issue #7 起所有目标都补发未发送歌曲，baseline 不再跳过；移除目标只是停用，不删除其历史，重新加入不会重复旧歌。

D1 租约与 Actions concurrency 防止同一安装重叠执行；租约 35 分钟，工作流最多 30 分钟，发送和档案更新前检查租约。R2 ETag 防止旧档案覆盖新档案。不尝试构造跨 Telegram、R2、D1 的分布式事务。

发送前 pending，明确拒绝 failed，明确成功 R2 receipt → D1 sent。收到不确定结果时保持 pending，只有现成回执或 Owner 核对才能恢复。网络超时不自动重发，因为 Bot API 无法自动查询任意消息历史。这个约束直接来自 Issue 的“成功后状态写失败可能重复”场景。

## 暂不假定已验证的事实

- 自建代码不保证非官方 YouTube API 永远有效；签名/反机器人挑战回退链接。
- 完整浏览器目录不代表跨操作系统、Chrome 版本和出口可无条件复用 Cookie；首次认证使用兼容 Linux 桌面环境。
- Xvfb 无法替人处理 Google 验证码。
- 确认有下载和再分发授权后才将 videoId 加入授权清单；默认偏好音频与实际发出音频是两件事。
- 仓库为空，没有原有 CI；本次为交付要求增加远端测试工作流，未引入本地编译验证流程。


## Issue #3：新 Runner 手动联调入口

PR #2 合并后，`sync.yml` 已注册在默认分支。原来的 job 开关同时挡住手动和定时任务，导致必须先开启定时才能验收。现在 `TGMUSIC_ENABLED` 只控制定时任务，显式 `workflow_dispatch` 可以运行；Worker 的 `/sync` 同属手动触发。手动输入 `operation` 默认 `sync`，只有选择 `bootstrap` 才调用现有管理命令初始化空安装，不将初始化混入正常同步。两种操作共用原来的 Actions concurrency。

本轮在 GitHub 检索了 [Infisical CLI](https://github.com/Infisical/cli) 和 [Infisical Secrets Action](https://github.com/Infisical/secrets-action)，比较现有 CLI 子进程注入与额外引入 JavaScript Action 的实现。2026-11-13 核对时，CLI 101 星、当天有提交，许可证明确区分普通代码的 MIT Expat 与 ee/ 的单独条款；Secrets Action 82 星、MIT、最近提交为 2026-09-14，近期关闭的问题包括 #40 的 project-id 支持。两者均不是高星的新候选，不引入任何新组件。本项目继续使用已锁定、已在 CI 验证的 CLI 0.45.6 与现有 `infisical_boot.py`，不复制其代码。

工作流条件和输入采用 [GitHub 官方手动触发文档](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow) 的事件与输入上下文；不依赖额外分发服务或第三方 Action。真实初始化前先只读核对 D1 installation/targets/history 均为 0，且 R2 没有安装标识。初始化后不能通过重跑 bootstrap 清空或修复生产状态。


新 Runner 暴露的网络误判：匿名 Python 请求拿到 HTTP 200，但响应不包含 `INNERTUBE_CONTEXT`，旧版把它判为网络不通，立即要求未配置的 Mihomo。网络探测现在只判断 HTTP 成功；应用和登录状态仍由恢复档案后的真实浏览器与收藏 API 判断，UNKNOWN / 收藏读取失败仍按原流程尝试备用代理。只记录失败 HTTP 状态或异常类型，不记录网页和凭证，也不再把缺代理配置描述成已证实被封锁。用户明确要求直连正常时不启用 Mihomo。


本地 Docker 实测进一步定位到正常页面流程缺失：原档案完整恢复后，Google Cookie 仍可使用，但 YouTube 需要点一次 Sign in 才会完成 `ServiceLogin → CheckCookie → SetSID` 跳转。用户亲自只点击 Sign in 后即恢复 VALID，不能据此宣称 Google 会话已经失效。本次在页面检测前处理已实际遇到的 `consent.youtube.com`，拒绝可选 Cookie 后返回 Music；Music 显示未登录时沿页面现有 Sign in 链接继续正常跳转。遇到密码/验证码仍停止，不自行填写或绕过验证。

依照 [DrissionPage 4.1.1.4 等待文档](https://www.drissionpage.cn/browser_control/waiting/)等待实际导航和文档加载；不自行实现 OAuth 或 Cookie 解密。另读取固定镜像 revision [LinuxServer Chromium 启动脚本](https://github.com/linuxserver/docker-chromium/blob/c4bbd54b9bb6a505f0decb422214c39dfdae7650/root/usr/bin/wrapped-chromium)，并在实际浏览器 `chrome://version` 核对目录为 `/config/.config/chromium/Default`，与归档根一致。用户明确选择仅保留完整 Chromium User Data，未扩展到整个容器 HOME，也无需新增归档格式。

用户提供的 `PLc_u7T_eRp6c` 已由正式读取器读取 91 首，原 LM 为 0；按用户要求将 TGMusic Infisical 的 `YOUTUBE_PLAYLIST_ID` 设置为此 ID。网页提示隐藏 40 个不可用视频；不把这些视频伪造为可下载或可发送项目。归档和账号密钥不写入 Git。

## Issue #5：每六小时同步与 Worker 上线

定时改用 GitHub 原生 cron `17 */6 * * *`，UTC 每天 00:17、06:17、12:17、18:17 执行。移除 Python 根据 `last_success` 再拦截任务的旧逻辑：否则 00:17 手动成功后，06:17 的任务可能因完成时间差被跳过，实际等到 12:17。`last_success` 继续用于状态展示；手动 `/sync` 不改变 cron。保留现有 concurrency、目标授权与逐首去重，不增加调度依赖。[GitHub 官方说明](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)指出 cron 运行默认分支且可能延迟；因此 PR review 合并前保持定时关闭，不能提前打开 main 中原有的五分钟调度。

Secret Sync 沿用现成的 [Infisical Cloudflare Workers Sync](https://infisical.com/docs/integrations/secret-syncs/cloudflare-workers)，源为 Example Project prod `/tgmusic/cloudflare-worker`，目标仅 `tgmusic-webhook`，保留四个敏感键的原名。与 [Wrangler secret bulk](https://developers.cloudflare.com/workers/wrangler/commands/workers/) 比较：前者在密钥变化后自动推送，需要持久的 Cloudflare App Connection；后者依赖部署者临时执行，不构成持续 Secret Sync。本次优先使用前者，不自行实现轮询密钥服务。

借鉴实现为 [Infisical/infisical](https://github.com/Infisical/infisical) 的 [Cloudflare 同步模块](https://github.com/Infisical/infisical/blob/main/backend/src/services/secret-sync/cloudflare-workers/cloudflare-workers-fns.ts)以及已使用的 [cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk)。前者使用 TypeScript 服务端任务和 Cloudflare API，非 ee 目录为 MIT Expat；后者是 Node CLI，Apache-2.0 / MIT 双许可。2026-11-13 GitHub API 核对：Infisical 30,476 星，当天提交，近期已关闭 PR #9452 有 5 条讨论；workers-sdk 4,723 星，当天提交，问题 #16881 已响应关闭。Infisical 已记录变量类型冲突及未部署版本导致同步失败等边界；当前仅同步加密 secret_text，先部署 Worker 再建立同步，不引入它们的服务端依赖、不复制源码。Cloudflare 连接需要 Workers Scripts Edit 与 Account Settings Read，现有仅 D1 Write 的 Runner Token 不能代替，详见[官方连接权限](https://infisical.com/docs/integrations/app-connections/cloudflare)。

Worker 是无外部 import 的原生 ES module，可用 `wrangler deploy --no-bundle --config worker/wrangler.toml` 直接上传，跳过本地构建步骤。打包与测试仍由现有 GitHub CI 执行。


### 音频实际验收暴露的下载入口问题

真实 Runner 登录为 VALID，但 `gHk8MIx6nfY` 的旧 `player` 调用返回不可播放、0 个音频地址，最终正式流程发送 link；这不是 Telegram 音频成功的证据。按用户建议检索成熟下载器，比较记录见 [YouTube 下载项目研究](audio-download-research.md)。选择 yt-dlp 2026.10.26 + EJS 0.8.0，使用现有 Python pip 二进制安装、现有 setup-node22 和原有 FFmpeg，不自写播放器签名解析，不复制开源源码。

下载器直接承担音源选择和下载，替换旧的自写直链流程；仅处理授权清单内 videoId。Cookie 从 DrissionPage 保存的 YouTube 域元数据注入 CookieJar，不把包含账号 Cookie / SAPISIDHASH 的整个 headers 字典当成全局媒体请求头。保留源域、路径和 Secure 属性；代理从正式 session 读取，空串显式直连，有代理时失败不回落。`max_filesize` 预检查和实际下载进度上限分别覆盖已知和未知 Content-Length；仍用 FFmpeg 生成 MP3/M4A，再走原来的 Telegram、R2 receipt 与 D1 去重。没有引入 CAPTCHA、外部 PO Token 服务或 DRM 解密。

自动测试使用远端 CI 内真实 yt-dlp GenericIE、HTTP downloader 和 FFmpeg，验证文件、Cookie / User-Agent、明确拒绝、已知及未知大小、代理失败。该夹具只证明下载/转换集成，不冒称验证 YouTube 线上提取器；真实样例另用 `check-audio` 和 Telegram 验收。

## Issue #7：按真实发送记录补发并更新仓库清单

用户已确认：Bot API 无法读取任意旧聊天历史时，使用现有成功发送记录和 Telegram 消息 ID 核对；并要求每次同步后自动提交 `docs/latest.md` 到仓库。D1 是去重来源，R2 receipt 恢复“发送已成功但 D1 写失败”的记录。Markdown 是展示，不能手工编辑它来改变发送状态。

实现顺序：完整读取歌单 → 每个授权且启用的聊天对比 D1 → 只跳过 sent，baseline/failed/无记录允许发送，pending 先恢复回执或等待人工核对 → 逐首写 R2 receipt、D1 sent → 导出所有未移除聊天的清单 → 更新 R2 副本与运行分支 `docs/latest.md` → 备份浏览器 → 无剩余歌曲才回复完成。局部同步不会发送其他聊天的歌曲；清单保留其他聊天原记录并注明本次未核对，不把旧记录假装为本次结果。清单保留已不在当前歌单中的历史记录，并逐首标明“本次歌单：是/否/未核对”；不在歌单中的旧未发送记录不阻止本轮歌单同步完成。

预算或发送时限耗尽仍导出未发送歌曲，并返回未完成；再次 `/sync` 继续剩余。403 暂停目标，pending 不确定发送仍由 Owner 核对。仓库发布失败也不会提示完成或更新 last_success；R2/D1 已保存的成功记录保留，下轮不会重发。每次更新后的文档有生成时间，不假定能检测聊天消息被删除。

### 检索与实现选择

2026-11-13 在 GitHub 检索并读取两个项目的持久化实现：

| 项目 | 维护与许可 | 实现、依赖和已知限制 | 本仓库采用方式 |
|---|---|---|---|
| [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 29,591 星，2026-11-12 有提交；[问题 #5270](https://github.com/python-telegram-bot/python-telegram-bot/issues/5270) 有 7 条讨论且已关闭；API 许可摘要 GPL-3.0，所读文件头明确 LGPL-3.0-or-later，使用时须以具体许可文件为准 | [`BasePersistence`](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/src/telegram/ext/_basepersistence.py) 按 chat_id 读写状态，框架异步处理，使用 HTTPX；持久化文档指出不要保存带旧 Token 的 Bot 实例，并提示并发刷新约束；不会提供任意聊天历史读取 | 参考按聊天持久化状态的思路；沿用现有 requests/D1，不引入框架或复制源码 |
| [aiogram](https://github.com/aiogram/aiogram) | 5,936 星，2026-11-10 有提交，MIT；[PR #2003](https://github.com/aiogram/aiogram/pull/2003) 有响应且已关闭 | [`StorageKey` / `BaseStorage`](https://github.com/aiogram/aiogram/blob/dev-3.x/aiogram/fsm/storage/base.py) 把 chat_id 纳入存储键，异步框架使用 aiohttp，持久化后端可选 Redis；PR #2003 记录复制消息时元数据丢失，说明不能凭消息显示猜测发送内容 | 参考存储按聊天隔离；保留现有 `(chat_id, video_id)` 与实际 message_id，不增加 Redis、aiohttp 或聊天爬取 |

仓库文档采用 GitHub 官方 [Contents API](https://docs.github.com/en/rest/repos/contents#create-or-update-file-contents)：读取运行分支现有文件 SHA，再创建或更新唯一的 `docs/latest.md`。使用现有 requests 与工作流短期 [GITHUB_TOKEN](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token)，仅同步 job 增加 contents: write，无新长期密钥。403/409 直接报未完成，不强推或自行扩权。只在 GitHub Actions 自动提交；手动在其他环境运行脚本仅写本机文档，部署验收仍以正式 Actions 为准。同步工作流的 contents 写入不用于修改代码或其他文件。


## Issue #9：音频补发、30 秒间隔与自动分轮

真实失败 [Runner 43433722679](https://github.com/C0verSnow/TGMusic/actions/runs/43433722679) 在 46 秒内发送 20 条 link，剩余 70 首；两个目标的 send_mode 均为 audio，而生产 AUDIO_AUTHORIZED_VIDEO_IDS 只放行此前验收的一首 gHk8MIx6nfY。正常解析没有被调用，也没有回退警告。旧代码把 link 记作 sent 后永久跳过，又在 20 首预算耗尽后要求人工再次 /sync。这三个行为与本 Issue 的预期不符。

按用户 2026-11-13 的选择，一次 /sync 后自动分轮继续，直到发完。正常音频同步不再使用样例名单，处理当前配置歌单；check-audio 也要求样例属于当前歌单。音频失败不发送链接，保留 failed；link 模式仍发送链接。audio 模式只有 sent/audio 算完成，旧 sent/link 展示为“待补音频”，会补发一次音频并更新回执。旧 link 回执不能恢复音频 pending；不确定发送仍由 Owner 核对，不擅自重发。

复用现有 requests、同步工作流、D1/R2 和短期 GITHUB_TOKEN，不引入异步框架、队列服务或新依赖。RequestPacer 用单调时钟分别约束下载与 Telegram，请求结束或失败后至少等待 30 秒；Telegram 的 retry_after 可以延长等待，不能缩短 30 秒间隔。三次 429 后不继续向其他目标发歌。文件重试仍 rewind 上传流，5xx/响应超时保留 pending。

每轮仍受 20 首和 20 分钟处理边界约束，先发布清单和备份登录档案，再以 actions: write 派发 sync.yml 下一轮；沿用当前分支、目标范围与原回执聊天。仅有进展、没有 failed/held/paused/不可用目标时续跑；失败、无进展、续跑派发失败都不自动循环。后续 Runner 经现有 concurrency 串行执行，queue: max 避免新的请求替换等待中的续跑；最终无剩余才报告同步完成。代码可回退，已发送的 Telegram 消息不会随回退消失。

### GitHub 检索和方案取舍

本轮在 GitHub 检索 python-telegram-bot、aiogram，再读取官方源码、许可证、提交与问题记录；只借鉴设计，不复制源码。

| 项目 | 活跃度与许可证 | 实现、依赖与限制 | 本仓库选择 |
|---|---|---|---|
| [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 29,592 星，2026-11-12 更新；[源码](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/src/telegram/ext/_aioratelimiter.py) 标明 LGPL-3.0-or-later；[#5270](https://github.com/python-telegram-bot/python-telegram-bot/issues/5270) 有讨论并关闭 | AIORateLimiter 将请求节流与 RetryAfter 冷却集中处理；依赖 asyncio、HTTPX、可选 aiolimiter。默认允许突发，不直接等于每 30 秒一首；文档说明 RetryAfter 可暂停全部请求 | 参考集中节流和全局冷却，使用现有同步 requests，不安装框架 |
| [aiogram](https://github.com/aiogram/aiogram) | 5,936 星，2026-11-10 更新；MIT；[#1981](https://github.com/aiogram/aiogram/issues/1981) 有响应并在 11 月 9 日关闭 | [Dispatcher](https://github.com/aiogram/aiogram/blob/dev-3.x/aiogram/dispatcher/dispatcher.py) 区分处理、持久化和异常；依赖 asyncio、aiohttp、Pydantic、aiofiles；异步并发本身不会保证歌曲间隔，仍需显式限速 | 保留现有串行发送，跨 Runner 用已存在的工作流分轮，减少改动范围 |

续跑使用 [GitHub 官方触发规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow)：GITHUB_TOKEN 的 workflow_dispatch 是能创建新运行的例外；不额外引入长期 Token。[并发队列规则](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) 明确 queue: max 可保留多个 pending 运行。R2 更新继续沿用已有条件写入，不引入新的存储流程。

本仓库流程优先于技能的一般迁移建议：TGMusic 现有 Bot API 的调用与回执不迁往个人账号 CLI；如读取真实聊天，使用已经授权的 gotd/cli tg 会话，不新增 Telegram 客户端。

## 本次组织配置统一（1794586463）

按 browser-persistent-runner 技能统一使用 Example Project dev，组织共用机器身份，仓库只提供应用目录 Secret；定位参数使用组织 Variables。原 prod 路径只作回退。沿用 [Infisical CLI](https://github.com/Infisical/cli) 0.45.6 和 [Workers Secret Sync](https://infisical.com/docs/integrations/secret-syncs/cloudflare-workers)，不新增存储或网络方案。再次核对 [Secrets Action](https://github.com/Infisical/secrets-action) 的 #40 已获响应关闭，CLI 当天有提交及近期 issue 讨论；继续使用已验证的 CLI，不引入新的 Action 依赖。


## Issue #11：正式 Bot 与群内选定目标

已有 `/addtarget <chat_id> [audio|link]`，以及只同步当前群的 `/sync`。缺少的是不用查群 ID 的授权入口，因此扩展原 `/addtarget`：群内不传 ID 时取当前聊天，仍只允许 D1 Owner 且是 Telegram 群管理员；私聊仍必须传数字 ID。保留原有审计、10 秒限流、初次补发和历史，授权不自动触发发送。没有新增角色、表或依赖。

2026-11-13 在 GitHub 检索并比较了 [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)（29,592 星，GPL-3.0，11 月 12 日有提交，近期关闭 #5388、#5386）和 [aiogram](https://github.com/aiogram/aiogram)（5,936 星，MIT，11 月 13 日有提交，近期关闭 #2003、#2002）。前者提供带上下文的命令处理和群管理员过滤，后者用类型对象封装 Bot API 方法与文件上传；二者都有活跃 Issue 响应。已知限制仍来自 Telegram：群隐私模式下应带 @用户名，可靠查询其他成员身份需要 Bot 为管理员，主用户名不能通过 Bot API 修改。项目现有 Worker 足够处理这两个参数分支，继续使用原生 fetch 与 requests，不引入任何框架，也不复制候选代码。

资料设置参考 [aiogram 的 set_my_profile_photo](https://github.com/aiogram/aiogram/blob/dev-3.x/aiogram/methods/set_my_profile_photo.py) 及 [官方 setMyProfilePhoto](https://core.telegram.org/bots/api#setmyprofilephoto)：JPG 通过 multipart 上传，photo 使用静态 InputProfilePhoto 和 attach://avatar。管理命令先核对 getMe 的实际用户名，避免把正式资料写给旧测试账号；这不是修改用户名的接口。用户选择通过 BotFather 新建 @C0verSnow_TGMusic_bot，迁移 Runner/Worker Token 与 Webhook，沿用原 D1/R2 的白名单与发送历史。

头像用内置 imagegen 生成，提示词为：

> Use case: logo-brand. Asset type: square Telegram bot profile avatar for TGMusic, a personal music playlist sharing bot. Primary request: an original minimalist music app icon: a crisp white pair of joined eighth notes, with a subtle paper-plane-shaped notch in the connecting beam. Backdrop: rich coral red to magenta gradient, flat full-bleed square background. Style: polished, simple app icon with clean edges and high contrast, readable at 48px. Composition: one large centered mark with generous safe margin for Telegram circular cropping. No letters, no text, no watermark, no Apple logo or existing brand logo. Output square PNG.

PNG 保存在 assets/bot-avatar.png，JPG 是同一图片的格式转换，供 Telegram 上传，不手工重绘。


## Issue #14：可通过 Telegram 管理的自动同步

2026-11-15 检查真实 Actions：`TGMUSIC_ENABLED=true`、`sync.yml` 为 active。schedule 43685415128 已读取 93 首、发送 13 首，但有 7 项音频失败，随后 Telegram 通知回执不确定；schedule 43647686836 有 10 项音频失败；schedule 43748868273 成功。因此不能将失败归因于“定时从来没触发”，也不改变现有音频失败与待核对处理。

调度复用已有 Worker、D1 与 GitHub workflow_dispatch：`*/5 * * * *` 检查 `sync_schedule`，默认 6 小时，范围 1–168 整数小时。Owner `/autosync [小时|on|off]` 管理全局开关和周期；修改或恢复从当前时间重新计时。只有 GitHub 返回 204 后才记录 `last_dispatch` 和下次到期，拒绝的请求留待下轮；下载或发送失败不等于调度失败。`last_dispatch` 和 installation.last_success 分别展示，手动同步和续跑不移动自动到期时间。已有 lease、没有启用目标或未 bootstrap 时跳过，本轮不修改 D1 的到期时间。

删除 GitHub 固定六小时 cron，避免两套调度共存；迁移先新增调度表，再部署原生 Worker，不改现有历史表或 Runner 业务。所有触发继续使用原 concurrency 和 History 租约。升级需在同一次维护完成合并、迁移和 Worker 部署；PR 等用户 review 时不提前迁移或部署。迁移/回退步骤见 README。

`/targetlist` 是原 `/targets` 的别名，沿用白名单、Admin 目标范围、限频、审计，显示暂停但未移除的目标。`/id` 属于公开只读指令，只返回经过 parseUpdate 验证的当前 chat.id；未授权新群也能使用，不读取其他聊天、不授予任何权限。继续支持私聊/群/超级群与 @Bot 命令，不扩展频道帖子处理。

本轮 GitHub 检索和比较：

| 项目 | 维护、许可 | 实现与取舍 |
|---|---|---|
| [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) | 29,594 星，GPL-3.0，2026-11-11 提交，#5398 有回复并关闭 | Python asyncio；[CommandHandler](https://github.com/python-telegram-bot/python-telegram-bot/blob/master/src/telegram/ext/_handlers/commandhandler.py) 按命令与 Bot 用户名匹配。参考其参数与上下文设计，不引入 Python Bot 运行时 |
| [Telegraf](https://github.com/telegraf/telegraf) | 9,208 星，MIT，2026-09-24 提交，#2095 有回复并关闭 | Node/TypeScript；[Context](https://github.com/telegraf/telegraf/blob/v4/src/context.ts) 从当前消息获取 chat。参考当前聊天 ID 的作用域，不引入框架。两个项目都不能替代 Telegram 隐私模式、管理员权限或外部调度 |

调度依据 [Cloudflare Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) 与 [scheduled handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/scheduled/)：scheduledTime 是毫秒，D1 存 Unix 秒；配置传播最多约 15 分钟。继续原生 fetch，不新增依赖，不复制候选源码。回归用现有 Node 测试入口、正式迁移和真实 SQLite，外部 Telegram/GitHub 保留现有 fetch 替身；所有执行在现有远端 CI。本地只做语法、阅读及差异检查。


## Issue #17：排查 run 47649608704 失败与潜在隐患修复

2026-12-06 核对失败运行 [run 47649608704](https://github.com/C0verSnow/TGMusic/actions/runs/47649608704) 及近期历史失败记录（46329272199、44524465972、44031674794），定位到直接原因与三处潜在隐患：

1. **yt-dlp 与 EJS 锁定版本过期**：run 47649608704 中新增歌曲 `fgOzN8pFnek`（跳楼机）在 `AudioResolver.resolve()` 下载失败导致本轮退出码 1。核对 GitHub 与 PyPI 发布记录，原锁定版本 `yt-dlp==2026.10.26` 与 `yt-dlp-ejs==0.8.0` 落后于 2026-11-23 与 2026-12-06 两次正式发布，缺少 YouTube 播放器 JS 重构（#18135）、默认客户端调整（#18131/#18187）、`web_embedded` 回退（#18188）、STS 临时修复（#18126）以及 [yt-dlp/ejs 0.9.0](https://github.com/yt-dlp/ejs/releases/tag/0.9.0) 的 `tcl` 变体支持。本次升级锁定至 `yt-dlp==2026.12.6` 和 `yt-dlp-ejs==0.9.0`（均为零传递依赖的纯 Python wheel，支持 Python >=3.11）。
2. **音频失败日志不透明及空结果防护**：原 `AudioResolver.resolve()` 吞掉所有异常细节且未输出 `video_id`，导致无法从 Actions 日志区分格式缺失、超限、HTTP 403 或转换错误；`extract_info()` 返回 `None` 时还会触发未捕获异常。现增加 `video_id`、异常类型和去 URL 脱敏摘要日志，并为 `extract_info()` 空结果与转码超限补齐处理。
3. **浏览器退出后备份档案偶发 `FileNotFoundError`**：历史 run 46329272199 在同步全部完成后 8.5 秒报 `FileNotFoundError`，根因是 `BrowserSession.close()` 发出退出指令后立刻执行 `profile_digest()` / `archive_profile()`，Chromium 尚未释放的瞬态文件在遍历中途消失。现于 `close()` 短暂等待运行锁文件释放（最多 5 秒），并在摘要与打包阶段跳过遍历途中消失的瞬态文件，仍保留 `Cookies` 存在性校验。
4. **Ubuntu 镜像瞬时 503**：历史 run 44524465972 因 `security.ubuntu.com` 返回 503 导致 `apt-get install` 失败，现为 `sync.yml` 和 `ci.yml` 的 `apt-get` 增加 `-o Acquire::Retries=3 --fix-missing`。

远端验证结果：未执行本地编译或本地测试运行；功能分支远端 CI（[run 47657521171](https://github.com/C0verSnow/TGMusic/actions/runs/47657521171)）的 `tests` 与 `docker_browser` 全部通过，远端 `check-audio` 探针（[run 47657538740](https://github.com/C0verSnow/TGMusic/actions/runs/47657538740)）实测原失败歌曲 `fgOzN8pFnek` 成功下载并转码为 `.mp3`（5,008,365 字节）。
