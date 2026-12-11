# 曲库治理中心 (`lemon.library-studio`)

> Lemon Music 官方插件规范（`pluginApiVersion = 1`）统一曲库治理插件，合并原 `lemon.auto-tagger` 与 `lemon.library-cleaner` 全部已审计能力，并打通「健康巡检 → 一键送去自动补全」闭环与全主题高对比视觉适配。

## 核心能力（5 大主 Tab）

1. **自动补全标签**：
   - 增量水位线扫描（上限 350,000 条，紧凑 JSON 批量原子刷盘）+ 默认优先宿主只读 SQLite `library_index` 分页早停（`forceDiskScan` / 0 条自动回退磁盘扫盘）；
   - `POST /tagger/dry-run`、`/tagger/run`、`/tagger/apply-preview` 走 `HTTP 202` 异步后台执行 + 实时进度条轮询 + 刷新页面自动接管；
   - 默认仅补空字段、`.wav` 写前全量合并防损、TOCTOU 写前复检、繁转简/乱码修复、五大平台封面补抓、默认关闭的安全首字母整理与后台定时管理员角色实时复核（fail-closed）；
   - 支持执行台账一键清空（`POST /tagger/history/clear`，页内二次确认，不影响水位线、忽略名单与音频文件）。
2. **待整理入库（Inbox 隔离刮削与归类，`v1.1.0` 新增 / `v1.1.1` 增强）**：
   - 隔离目录挂载（默认 `/inbox`，需配置 `TRIM_DATA_ACCESSIBLE_PATHS=/inbox`），严格双向防包含校验（严禁与 `/music` 相等或互相包含），未挂载时优雅降级提示；
   - 有界递归扫描（自动跳过 `.part`/`.partial`/`.tmp-*`/隐藏文件/符号链接/非音频）+ 三路多信号融合线索（内嵌标签乱码修复/繁转简/占位过滤并保护真歌《未知》、文件名兼容 ` _ ` 且禁用中文「和/与」误拆、仅取 `inboxDir` 相对父目录绝不误用 `inbox` 自身或单字母目录）；
   - 多平台刮削 + 防串歌护栏（占位拦截、拒裸歌手盲搜、歌手一致性、时长容差）+ `HTTP 202` 异步试跑预览；高置信且无冲突默认勾选，中/低置信或冲突默认不勾选并支持行内微调重配或手工确认；
   - **可配置曲库查重范围（`dedupScope`，`v1.1.1` 新增）**：默认 `same_album`（同专辑查重：仅当目标物理路径存在或曲库中同歌手+同歌名+同专辑/空未知专辑存在时判冲突，其他专辑收录仅展示非阻断弱提示且不影响勾选/自动入库及 `upgrade_only` 回收）；可选 `any_album`（跨专辑全库查重）；预览行清晰展示命中曲目的专辑、相对路径与格式/码率/采样规格/大小；
   - 无损写标（含 `.wav` 全量合并防损；非可写格式如 `.ogg`/`.wma` 绝不损坏原文件）+ 曲库防重碰撞（默认 `skip`；可选 `upgrade_only` 强制受控回收站先行移入并验真，失败 fail-closed）+ 跨挂载 `EXDEV` 原子暂存搬运 + 向上清理空子目录（绝不删除 `inboxDir` 根目录）+ 增量刷新宿主 `library_index`；
   - 可选定时自动巡检（默认关闭，开启后严格仅处理高置信且无冲突曲目，且 fail-closed 复核管理员角色）；支持入库历史一键清空（`POST /inbox/history/clear`，页内二次确认）。
3. **曲库健康巡检（毫秒级 + 一键补全联动）**：
   - 优先直读宿主 `library_index` 流式分页聚合全库元数据健康评分与 9 项缺陷（缺标题/歌手/专辑/封面/歌词、低码率、极小文件、疑似伪无损、时长异常），避免大曲库扫盘卡死；
   - 支持勾选单曲/多曲或批量将当前筛选结果直接「送去自动补全（试跑预览）」，通过 `POST /tagger/dry-run` 传入受控校验的 `targetFilePaths` 实现发现到修复的一站式闭环；
   - 支持导出 CSV（防公式注入 + UTF-8 BOM）与 JSON 报告。
4. **重复曲目去重与安全回收站**：
   - 歌名/歌手归一化、Live/Remix/伴奏变体风险标注、音质/标签评分与伪无损降权留存推荐；
   - 面向宿主 `api.services` 受控安全回收站适配，旧宿主自动优雅降级为 `readonly-degraded` 只读模式（绝不执行物理直删）。
5. **外部歌单导入增强**：
   - 支持 `M3U`/`M3U8`/`CSV`/`JSON`/纯文本解析（上限 2MB / 5000 首）、本地曲库模糊匹配、幂等写入 Lemon 个人歌单（`upsert`/`merge`/`create` + `baseRevision` 409 重试）与缺口清单导出；
   - 导入历史严格按 `req.user.id` 隔离。

## 平滑数据迁移

数据目录位于 `<CONFIG_PATH>/plugin-data/lemon.library-studio/`（目录 `0700`、文件 `0600` 原子写入）。首次启动时若缺失状态文件且同级存在旧目录 `../lemon.auto-tagger/` 或 `../lemon.library-cleaner/`，插件会按严格白名单只读导入配置、水位线、忽略名单、执行台账、预览、审计日志与导入历史，绝不删改旧目录。


## v1.2.0 增强与安全硬化摘要

- **升级入库事务化与补偿恢复**：`upgrade_only` 先写入目标同目录 staging 副本并完成写标验真，持久化 `inbox-tx-journal.json` 后再回收旧件与零覆盖发布；发布失败自动尝试从回收站还原旧件，重启自动巡检恢复未完成事务。
- **两阶段零覆盖搬运**：彻底移除 `renameSync` 覆盖窗口，发布与删源解耦（删源失败绝不误删已发布目标或误判冲突），并逐段锚定根目录防中间软链越界。
- **全局单写锁与提交点 TOCTOU**：自动补全、待整理入库与回收站共用单一曲库写锁；写标提交点强校验文件 `dev/ino/size/mtimeMs` 与 `allowedRoots`，支持协同宿主 `LH-15` `probeAudioFile` / `writeAudioTags`。
- **真实编码与时长门槛**：阻断短片段（如 `61s` 替代 `240s`）、探测失败、实测伪无损与无依据扩展名伪装升级；健康巡检支持索引快照元信息与按需真实编码深检（`POST /health/deep-probe`）。
- **版本/歌手/时长硬前提与精匹配**：阻断 Live/Remix/伴奏串标、禁用子串歌手误命中；外部歌单导入保序展示与候选切换，提交宿主 `PUT /api/library/user-data` 严格仅传 `{ playlists, baseRevision }`。
- **后台任务持久化与定时游标冷却**：`jobs-state.json` 重启中断标注、支持 `POST /tagger/cancel` 与 `POST /inbox/cancel`、定时入检游标轮转与阻断项冷却。

## v1.3.0 增强摘要（Inbox 删除源文件）

- **受控删源接口**：新增管理员专属 `POST /inbox/delete-sources`（复用全局单写锁、任务运行中 409、单批上限 100、强制 `confirm: true`），严禁接受客户端任意路径，仅凭持久化预览/历史 ID 解析并支持历史记录仅删 `failed`/`conflict`/`skipped` 状态。
- **全链路安全护栏**：逐段防软链锚定 `inboxReal`、双向非包含校验、未决升级事务保护、持久化 `srcIdentity`（`dev/ino/size/mtimeMs`）防 TOCTOU 误删新文件、`ENOENT` 幂等清理、仅删选中音频文件并向上清理空子目录（止步 `inboxDir` 根目录）。
- **联动清理与前端页内确认**：删除后自动同步清理预览并重算 KPI、标记同路径历史 `sourceDeleted: true` 并追加 `status: 'deleted'`（`GET /inbox/history?status=deleted`）、清理阻断冷却并落审计日志；前端解除预览行勾选限制、入库按钮严格隔离非可入库/冲突项、新增「仅选冲突/需复核」「取消全选」及批量/行内页内二次确认删除（含高置信可入库项醒目警示）。

## v1.4.0 交互与视觉体验升级摘要

- **胶囊开关体系**：将自动补全、待整理入库及重复去重配置中的功能与护栏开关全面升级为无障碍胶囊开关（`role="switch"` + `aria-checked`），同时完整保留全部表格/批处理与字段多选复选框清晰态。
- **纯 `transform` 物理弹簧滑块**：主 5 Tab 栏与自动补全 / 待整理子 Tab 栏全面接入基于真实 DOM 几何测量的纯 `transform` 弹簧指示器（零宽度/高度直写，支持 `syncLayout()` 布局响应、`ResizeObserver`、`prefers-reduced-motion` 降级与 `onUnmounted` 彻底释放）。
- **低频高级参数折叠、悬浮 Toast 与状态脉动胶囊**：自动补全与待整理低频高级参数默认折叠；页头紧凑状态胶囊配呼吸脉动指示点；操作与保存结果升级为轻量悬浮 Toast 队列并保留关键告警横幅；全量适配窄屏移动端与裁剪容器内嵌焦点环。
