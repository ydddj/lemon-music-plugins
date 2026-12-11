# 追更与边听边存（`lemon.chart-sync` v2.3.0）

Lemon Music `pluginApiVersion = 1` 官方生态整合插件，将**多平台榜单定时追更（`lemon.chart-sync`）**与**边听边存与收藏自动入库（`lemon.tee-save`）**深度整合为一套统一策略体系，提供 4 Tab 界面、纯 `transform` 弹簧滑块导航、胶囊开关、悬浮 Toast 反馈与 100% 对齐宿主主题的 CSS 配色。

## 核心能力

### 1. 统一核心下载与过滤策略（v2.3.0 新增收口）
- **单一音质与底线策略**：榜单追更与边听边存共用 `preferredQuality` / `enableQualityFloor` / `qualityFloor`（全 8 档音质阶梯，默认 `master` + `floor: flac`），彻底消除两套策略分叉；向下兼容旧版 `v2.0.0`/`v2.2.0` 落盘文件与历史接口字段。
- **共享单日自动下载配额**：榜单追更与边听边存共用 `dailyDownloadLimit`（`0` 表示不限，按 `Asia/Shanghai` 零点重置），通过同用户原子锁与预留/提交/释放协调防止并发超发；同日旧账单调平滑迁移绝不回退。
- **共享黑白名单过滤器**：`sourceWhitelist` / `sourceBlacklist` / `artistWhitelist` / `artistBlacklist`（黑名单优先）同时作用于边听边存与榜单追更（含 Dry-run 预览与正式追更）；命中本地曲库不受影响，未入库命中规则时跳过自动下载且不扣配额。
- **管理员全员默认策略**：插件级 `global-defaults.json`（`0600` 原子写）统一分发音质、共享每日配额、黑白名单与边听触发默认值（严格排除管理员 `.m3u8` 路径），支持用户一键恢复跟随全员默认。

### 2. 多平台榜单定时追更
- **榜单浏览与订阅**：支持 QQ 音乐 (`tx`)、网易云 (`wy`)、酷我 (`kw`)、酷狗 (`kg`)、咪咕 (`mg`)，支持自定义歌单名与重名防覆盖提示。
- **Lemon 歌单后端直写与 `.m3u8` 原子生成**：支持无人值守定时追更（`manual` / `interval` / `daily`）、下载后 15 分钟内自动轻量续刷、Dry-run 预览（含规则跳过明细）、本地无损占比统计、一键清空执行历史（页内二次确认）与管理员受控 `.m3u8` 原子写盘。

### 3. 边听边存 & 收藏自动入库
- **受控事件订阅与 `floor` 硬门槛**：订阅宿主 `play.resolved` 与 `library.favorites.changed`，向宿主透传 `qualityPolicy: 'floor'` / `qualityFloor` / `autoCascade: false`，并强制跳过 `origin === 'backup'` 备份恢复事件。
- **精简双子 Tab 交互**：页顶展示当前生效的统一策略胶囊并提供一键跳转「统一设置」，保留「概览与待触发」与「规则试测与审计台账」两个清晰子视图。

### 4. 新交互体系（对齐宿主主题变量）
- 主 Tab 栏与子 Tab 栏采用纯 `transform` 物理弹簧滑块指示器（支持 `ResizeObserver`、`prefers-reduced-motion` 与卸载全量资源清理）。
- 配置页开关全面升级为胶囊开关（`role="switch"`），低频高级参数默认折叠，操作/保存结果通过轻量悬浮 Toast 队列呈现。

## 安装与打包

1. 在 Lemon Music「插件管理」上传 `lemon.chart-sync.zip`（根目录直接包含 `lemon-plugin.json`，零第三方依赖）。
2. 启用后刷新页面，侧栏将显示「追更与边听边存」（路径 `/chart-sync`）。

## 运行测试

```bash
node --test plugins-dev/lemon.chart-sync/test/*.test.js
```
