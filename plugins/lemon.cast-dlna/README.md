# `lemon.cast-dlna` — DLNA / UPnP 外部投屏与队列续播插件

适用版本：Lemon Music `pluginApiVersion = 1`（零宿主源码改动、零外部重依赖）。

## 核心功能

1. **双模式设备发现**
   - **SSDP 自动发现**：适用于宿主机直接运行或 Docker `network_mode: host` 模式。
   - **手动添加 / 局域网单播探测**：专为 Docker bridge 容器模式（如 `ports: 7983:7983`）设计，支持直接输入设备 UPnP Description XML URL 或仅输入局域网 IP/端口自动探测常见路径。
   - **局域网 `publicBaseUrl` 配置**：显式配置音箱/电视可访问的 Lemon 宿主机地址（如 `http://192.168.1.100:7983`）。
2. **队列托管续播与播放控制**
   - 支持单曲、本地曲库整页、个人收藏/自定义歌单整单投屏。
   - 后台定时轮询设备 `AVTransport` 状态，自动推进下一首；支持「顺序 / 列表循环 / 单曲循环 / 随机」模式。
   - 支持播放/暂停/停止/上一首/下一首/队列跳转、音量/静音（`RenderingControl`）、进度条 Seek（不支持 Seek 的设备自动优雅降级提示），以及小米 hyperDLNA 墙钟估算兼容。
3. **短时效签票与安全边界**
   - 严格复用 Lemon 现有 `POST /api/play/ticket`（兼容 `ttlSec <= 1800`）与 `POST /api/play/url`，按需即时签票 + 仅预签下一首 1 首歌；绝不持久化会话 token、绝不开放免鉴权代理、绝不在日志或接口回显原始票据。
   - 严格 SSRF 防护：全角色禁止云元数据（`169.254.169.254` 等）、禁止环回/公网 IP、校验 XML `controlURL` 同主机、禁止跟随 3xx 重定向、响应体大小与超时上限。
   - 权限隔离：添加/删除设备与修改全局配置仅限管理员；投屏操控默认仅管理员，可由管理员按需显式放行普通用户。

## 数据目录

持久化文件位于 `<CONFIG_PATH>/plugin-data/lemon.cast-dlna/`（目录 `0700`，文件 `0600` 原子写入）：
- `config.json`：局域网 `publicBaseUrl` 与全局投屏设置
- `devices.json`：手动登记的局域网 DLNA 设备元数据
