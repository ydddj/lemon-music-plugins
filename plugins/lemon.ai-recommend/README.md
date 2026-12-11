# `lemon.ai-recommend` — AI 音乐推荐与歌单管家

面向 Lemon Music（`pluginApiVersion = 1`）的独立扩展插件。

## 核心能力

1. **OpenAI 兼容模型接入与连通性测试**：支持配置 Base URL / Model / API Key / Temperature / 超时时间与一键测试。
2. **每日推荐 & 心情/场景歌单**：读取 Lemon 本地曲库、最近播放、听歌排行与红心收藏画像，生成个性化推荐并自动与本地曲库归一化/模糊匹配。
3. **一键保存为柠檬歌单**：将命中本地曲库的推荐条目以 Lemon 原生 `user-data` 歌单结构写入（带 `baseRevision` 乐观并发校验）。
4. **Asia/Shanghai 自然日 Token 限额账本**：每日零点（UTC+8）自动复位，达限自动熔断（HTTP 429），精细分类记录 `httpError` / `transportError` / `invalidResponse` / `missingUsage`。
5. **全链路凭据脱敏**：持久化数据存于插件安装目录外的 `CONFIG_PATH/plugin-data/lemon.ai-recommend`（`0600`），对外接口、错误信息、日志与账本均不回显明文 API Key。

## 测试与打包

```bash
# 运行单元测试
node --test test/*.test.js
```

打包为 `.zip` 时仅包含：`lemon-plugin.json`、`package.json`、`index.js`、`lib/`、`web/`、`README.md`（根目录直接放置 `lemon-plugin.json`，不打入 `node_modules` 与测试文件）。
