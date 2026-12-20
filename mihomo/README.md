# Mihomo (Clash Meta) 跨端策略配置

本目录提供与当前 Surge 配置对齐的 **无密码 Mihomo 策略模板**，配合 NAS 上的 Sub-Store (`https://substore.suyon.cloud:5443/subs`) 使用，支持桌面端、移动端与软路由（OpenWrt OpenClash / Nikki / 纯 Mihomo 内核）。

## 两个模板如何选择

| 文件 | 适用方式 | 特点 |
| :--- | :--- | :--- |
| `config.yaml`（推荐） | **Sub-Store「文件」注入模式** | 在 Sub-Store 新建 Mihomo 文件引用本模板并关联节点订阅，由 Sub-Store 合成单条订阅链接下发给所有设备；客户端无需手动改任何 URL |
| `config-provider.yaml` | **客户端直拉 + `proxy-providers` 模式** | 客户端直接导入，并在本地/覆写脚本里填入 Sub-Store 的 `?target=ClashMeta` 节点下载链接 |

## 推荐用法：NAS Sub-Store「文件」合成（1 分钟完成）

1. 打开 `https://substore.suyon.cloud:5443/subs`，确认你的节点订阅中包含：
   - 日本节点（名称含 `JP` / `日本` / `🇯🇵`，建议把 `🇯🇵JP-snell-v6` 排在第一位，确保 `GOMAMI🇯🇵` 的 `fallback` 优先命中 Snell v6）
   - 美国节点（名称含 `US` / `RN` / `美国` / `🇺🇸`，如 `🇺🇸RN_Snellv6`）
2. 进入 Sub-Store **「文件」** → 新建 **「Mihomo 配置」**：
   - 模板来源选 **远程 URL**，填入：
     - GitHub Raw：`https://raw.githubusercontent.com/sun007002/sub_link/main/mihomo/config.yaml`
     - jsDelivr CDN：`https://cdn.jsdelivr.net/gh/sun007002/sub_link@main/mihomo/config.yaml`
   - 在「订阅 / 组合订阅」中选择你的节点订阅
3. 复制 Sub-Store 生成的文件下载链接，导入到各端客户端即可：
   - **桌面端**：Clash Verge Rev / Mihomo Party / FlClash（内核 ≥ Mihomo 1.19）
   - **移动端**：Clash Meta for Android / FlClash
   - **软路由**：OpenWrt OpenClash（Meta 内核）或 Nikki
