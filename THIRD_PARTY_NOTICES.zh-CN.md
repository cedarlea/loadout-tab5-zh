# 第三方组件声明（中文版固件）

本 Fork 发布的 `.bin` 由本仓库源码与以下组件编译链接而成，各组件**保持原有协议**。

## 一、本仓库源码

| 部分 | 版权 | 协议 |
| --- | --- | --- |
| LOADOUT 启动器（上游 [0day1day/loadout-tab5](https://github.com/0day1day/loadout-tab5) @ `2b10182`，v1.0.0 后 1 个提交） | Copyright (c) 2025 M5Stack Technology CO LTD 及 LOADOUT 作者 | MIT（`LICENSE`） |
| 汉化改动（界面文案、网页控制台、字体切换） | cedarlea | MIT（与上游相同） |
| 中文字体位图 `app/assets/lv_font_zh_*.c`（由 Noto Sans SC 子集化生成，223 字） | © 2014-2021 Adobe (http://www.adobe.com/) | SIL Open Font License 1.1（`app/assets/LICENSE-NotoSansSC-OFL.txt`） |

字体说明：生成物未使用 OFL 保留字体名；“Noto” 是 Google Inc. 的商标。

## 二、构建时由 `fetch_repos.py` / 组件管理器拉取并链接的组件

| 组件 | 版本 | 版权 | 协议 |
| --- | --- | --- | --- |
| LVGL | 9.2.2 | Copyright (c) 2021 LVGL Kft | MIT |
| mooncake | 2.1.0 | Copyright (c) 2023 Forairaaaaa | MIT |
| mooncake_log | 1.0.0 | Copyright (c) 2024 海底撩 | MIT |
| smooth_ui_toolkit | 2.0.0 | Copyright (c) 2023 Forairaaaaa | MIT |
| ESP-IDF（含 FreeRTOS、newlib、mbedTLS、lwIP 及预编译无线库） | 5.4.2 | Espressif Systems 及各组件作者 | Apache-2.0 及各组件协议（详见 ESP-IDF 仓库各组件 LICENSE） |
| espressif/* 托管组件（esp_hosted、esp_wifi_remote、esp_lcd_*、esp_codec_dev、esp_h264、led_strip、usb_host_hid 等） | 见 `platforms/tab5/dependencies.lock` | Espressif Systems | Apache-2.0 |
| chmorgan/esp-audio-player、esp-file-iterator | 1.0.7 / 1.0.0 | Chris Morgan | Apache-2.0 |
| chmorgan/esp-libhelix-mp3 封装 | 见 `dependencies.lock` | Chris Morgan | Apache-2.0 |
| **Helix MP3 解码器**（经 esp-libhelix-mp3 引入，未修改） | — | Copyright (c) 1995-2004 RealNetworks, Inc. | **RealNetworks Public Source License (RPSL) 1.0** |

### 关于 RPSL（Helix MP3 解码器）

固件中的 MP3 解码器来自 RealNetworks Helix DNA 项目，按 RPSL 1.0 分发，本项目**未作任何修改**。其完整源码可通过 ESP 组件注册表获取：<https://components.espressif.com/components/chmorgan/esp-libhelix-mp3>（源码目录 `libhelix-mp3/`），协议全文随 Release 附件 `RPSL.txt` 提供。

## 三、商标与声明

M5Stack、Tab5 是 M5Stack Technology Co., Ltd. 的商标。本 Fork 为社区汉化，与 M5Stack 官方及 LOADOUT 原作者无隶属或背书关系。
