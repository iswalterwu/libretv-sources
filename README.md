# libretv-sources

基于 [`hthyeah/libretv-sources`](https://github.com/hthyeah/libretv-sources) 架构配置的 LibreTV 自动源列表仓库（融合指定 Gist 源与每日自动探活），供局域网绿联 NAS `LibreTV` 通过 `DEFAULT_SUBSCRIPTIONS` 每日静默刷新。

- 订阅地址（jsDelivr 国内加速）：`https://cdn.jsdelivr.net/gh/iswalterwu/libretv-sources@main/sources.json`
- 直播镜像地址：`https://cdn.jsdelivr.net/gh/iswalterwu/libretv-sources@main/live.m3u`
- 默认开启 `FILTER_ADULT=1` 剔除成人源，适配家庭客厅环境。
