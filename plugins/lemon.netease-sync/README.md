# `lemon.netease-sync` — 网易云歌单同步插件（方案 A）

> 契约版本：`pluginApiVersion = 1` · 零第三方 npm 依赖 · 独立 zip 安装包

## 功能概览

1. **外置兼容 API 适配（方案 A）**：对接用户自建或可信的 `NeteaseCloudMusicApi` 兼容服务（底层保留 `NeteaseProvider` 抽象接口），仅拉取歌单与曲目元数据，不做任何 VIP 音频破解。
2. **独立前端页扫码登录**：在 Lemon 侧栏「网易云同步」页内直接完成二维码生成与 `800`/`801`/`802`/`803` 状态机轮询（纯 DataURL 图片、不加载外链 CDN），支持登录态校验与一键登出销毁本地 Cookie。
3. **红心 / 自建 / 收藏歌单拉取与本地曲库匹配**：
   - 串行限速分页拉取曲目（并发 = 1，默认单页 `limit=200`，内置 5 分钟防风控短缓存）；
   - 遇 `-460` / `-462` / HTTP `429` 自动指数退避并在超限后中止本轮同步；
   - 本地曲库归一化（NFKC、去 `(Live)/(Remastered)/(feat. ...)` 修饰、多歌手拆分、别名/译名兜底）与模糊匹配；
   - 输出命中本地曲目清单 + 缺失缺口单（支持导出 `.txt` / `.json` 与一键复制）。
4. **幂等写入柠檬歌单与可选红心合并**：
   - 通过 `PUT /api/library/user-data`（带 `baseRevision` 乐观锁与 `409 REVISION_CONFLICT` 自动重试）写入；
   - 使用 `importSource: "lemon.netease-sync"` 与 `importUrl: "netease://playlist/<id>"` 作为幂等锚点，重复同步原地更新而非产生重复歌单；
   - 支持可选去重追加至柠檬「我的红心」（仅追加，绝不覆盖或清空原有红心）。

## 安全与隔离基线（复用 `PLUG-001`）

- **强用户态校验**：缺失 `req.user.id` 的请求一律返回 `401 UNAUTHORIZED`。
- **多用户物理隔离**：配置、会话 Cookie 与同步状态按 Lemon `req.user.id` 落盘于插件安装目录外的 `<CONFIG_PATH>/plugin-data/lemon.netease-sync/users/<userKey>/`（目录 `0700`、文件 `0600` + `crypto.randomUUID()` 原子写）。
- **零 Cookie 回显与全链路脱敏**：`MUSIC_U`、`__csrf`、`NMTID`、`Cookie`、`Set-Cookie` 永不出现在接口响应、前端状态、URL Query 参数或错误日志中。
- **SSRF 与响应体防护**：
  - 全角色（含管理员）强制阻断云元数据与链路本地地址（`169.254.0.0/16`、`100.100.100.200`、`0.0.0.0/8`、`fe80::/10`、`fd00:ec2::254` 等）；
  - 普通用户禁止访问环回/私网及解析到内网 IP 的域名（防 DNS 重绑定）；管理员角色或服务端环境变量 `LEMON_NETEASE_ALLOW_PRIVATE_API=1` 可放行自建内网 `NeteaseCloudMusicApi`；
  - 所有出站 `fetch` 强制 `redirect: "error"` 阻断 3xx 重定向，并实施流式响应体 4MB 上限。

## 安装与使用

1. 在 Lemon Music「插件」页上传 `lemon.netease-sync.zip` 并启用插件（启用后按 `F5` 刷新侧栏）。
2. 进入侧栏「网易云同步」→「接口配置」，填写自建 `NeteaseCloudMusicApi` 地址（例如 Docker 内网容器地址）并测试连通性。
3. 切换至「扫码登录」生成二维码，使用网易云音乐 App 扫码确认。
4. 切回「歌单同步」，选择歌单点击「匹配」即可查看本地命中与缺失清单，并一键幂等同步至柠檬歌单。
