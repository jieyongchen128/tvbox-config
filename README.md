# tvbox-config（合法版）

配置链接：https://raw.githubusercontent.com/jieyongchen128/tvbox-config/main/tvbox.json

## 内容
- 点播：Internet Archive 公版影视 py 源（`py/archive.py`），4 个集合入口：公版电影 / Prelinger 档案 / 经典电视 / 经典动画。仅访问 archive.org 公开 API。
- 直播：官方国际新闻（DW / Al Jazeera / Euronews 官方流，见 `live.m3u`）+ iptv-org 公开直播列表（中国 / 台湾 / 全球新闻）。
- 保留原配置的 ijk 解码、ads 域名、doh（修正 Quad9 地址）。

## 2026-12-31 整理记录
- 原配置 51 站 + 4 直播；HTTP 接口实测 43 个（38 站 + 3 直播 + spider + wallpaper），41 个有响应、2 个超时；13 个 type3 站引用仓库内不存在的 ./lib、./ext 文件，单独加载必然失效。
- 按“只做合法、不做盗版绕验证”：移除全部采集/成人站、原直播列表、未知 jar spider 与原壁纸接口。
- 新增 4 个 Archive py 站 + 4 组合法直播。
- 未在电视端实测播放；Archive 为英文公版内容为主，无中文字幕保证。直播可用性随地区/运营商变化。
