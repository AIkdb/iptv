# 家庭直播源（AIkdb/iptv）

自家用 M3U 直播源，供 iPhone 上的 DashCast / APTV 订阅。内容随更新推送，**订阅地址不变**。

## 订阅地址

| 用途 | 地址 |
|---|---|
| 主用（raw） | `https://raw.githubusercontent.com/AIkdb/iptv/main/family.m3u` |
| 国内加速（jsDelivr） | `https://cdn.jsdelivr.net/gh/AIkdb/iptv@main/family.m3u` |
| 备用代理（gh-proxy） | `https://gh-proxy.com/https://raw.githubusercontent.com/AIkdb/iptv/main/family.m3u` |
| 旧版 21 台 | `https://raw.githubusercontent.com/AIkdb/iptv/main/family21.m3u` |

## 文件

- `family.m3u` — 50 台 / 10 分组：央视(7)、国内卫视(3)、青少年素养(5)、英语新闻(3)、德语(6)、法语(4)、科技商业(4)、音乐(4)、纪录片与演讲(4)、精品新增(10：NHK World-Japan / Curiosity / WildEarth / CCTV-4 欧洲 / Arirang / Euronews EN / Al Jazeera EN / Qello / Movie Music / DW Español)
- `family21.m3u` — 早期 21 台版本，保留备查

## 说明

- 大陆频道走福建移动 IPTV（厦门实测 50–110ms）；CCTV1 / CCTV6 走 `live.php` 动态入口，对 UA 敏感，文件内已带 `#EXTVLCOPT:http-user-agent`。
- 国际台依赖境外 CDN，属「通时断」，配合 Shadowrocket 规则使用更稳。
- 更新时间：2026-12-21。
