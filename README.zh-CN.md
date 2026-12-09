# LOADOUT 中文版（loadout-tab5-zh）

本仓库是 [0day1day/loadout-tab5](https://github.com/0day1day/loadout-tab5)（基于 v1.0.0 之后的提交 `2b10182`）的**简体中文汉化 Fork**，基于原项目 MIT 协议发布。LOADOUT 是 M5Stack Tab5（ESP32-P4）的多固件启动器与硬件工具箱：从 microSD 列出 `.bin` 一键刷入启动、通过 GitHub Releases OTA 自更新、A/B 槽位回滚防砖，并提供相机、IMU、GPIO、I2C、UART、电源、音乐、文件管理、AI 问答等工具。

> 原作者：idiotsandwich.club（0day1day）；原项目又基于 M5Stack 官方 M5Tab5-UserDemo。本 Fork 仅做汉化，功能与原版一致。中文版维护：[cedarlea](https://github.com/cedarlea)，汉化工具链见 [m5stack-tab5-zh-pack](https://github.com/cedarlea/m5stack-tab5-zh-pack)。

## 汉化范围

| 部分 | 内容 |
| --- | --- |
| 主屏 | 6 个功能卡片、状态栏、星期显示、键盘连接提示、锁屏与 PIN 键盘 |
| 窗口 | 启动器、OTA 更新、文件管理（打开/新建/复制/剪切/粘贴/改名/删除）、文本编辑、相机、音乐、问 AI、工具箱（IMU/GPIO/I2C/UART/电源/录屏）、设置（主题/背景/家庭 Wi-Fi/时钟/锁屏 PIN）、Wi-Fi 热点、关于 |
| HAL 提示 | OTA 进度与错误、AI 对话错误、家庭 Wi-Fi 状态、刷机进度 |
| 网页控制台 | 手机连 `LOADOUT` 热点后访问 `http://192.168.4.1` 的全部按钮、标签与提示（并修正为 `charset=utf-8`） |
| 配置模板 | 首次启动写入 SD 卡的 `loadout.conf` 注释（原为西班牙语） |

未汉化：从官方 UserDemo 继承、但 LOADOUT 未实例化的 `panel_*.cpp`（不显示在屏幕上）；串口日志；配置键名（`wifi_sta_ssid=` 等必须保持英文）。

## 中文字体方案

LVGL 内置的 `lv_font_montserrat_N` 是 `const` 对象，运行时无法给它挂 fallback。因此本 Fork：

1. 用思源黑体（Noto Sans SC, SIL OFL 1.1）按 UI **实际用到的 223 个汉字**生成 `app/assets/lv_font_zh_{16,18,20,22,24,28,36,44}.c`；
2. 每个中文字体的 `.fallback` 指向同字号的 Montserrat，英文、数字与 `LV_SYMBOL_*` 图标仍由原字体渲染；
3. 中文字体的 `line_height` / `base_line` 改为与同字号 Montserrat 一致，原布局不变；
4. 界面代码中的 `&lv_font_montserrat_N` 换为 `&lv_font_zh_N`，并把屏幕与顶层的默认字体设为 `lv_font_zh_22`（原默认为 montserrat_22）。

## 构建

与原项目相同（ESP-IDF **v5.4.x**，目标 `esp32p4`）：

```bash
python ./fetch_repos.py
cd platforms/tab5
idf.py build
```

产物：`build/m5stack_tab5.bin`（App，OTA 用，偏移 `0x20000`）；完整镜像用 `esptool.py --chip esp32p4 merge_bin -o loadout-tab5-zh-factory.bin @flash_args`（在 `build/` 目录下执行）。

## 下载与刷入

从本仓库 [Releases](../../releases) 下载：

| 文件 | 用途 |
| --- | --- |
| `loadout-tab5-zh-v1.0.0-zh1-factory.bin` | 完整镜像（bootloader + 分区表 + App），从 `0x0` 整片刷入 |
| `loadout-tab5-zh-v1.0.0-zh1.bin` | 纯 App 镜像（偏移 `0x20000`），用于已装 LOADOUT 的设备 OTA/槽位更新 |
| `SHA256SUMS.txt` | 校验值 |

```bash
esptool --chip esp32p4 write_flash 0x0 loadout-tab5-zh-v1.0.0-zh1-factory.bin
```

注意：整片刷入会覆盖原来的 LOADOUT 与 NVS 设置。OTA 自更新默认未配置（`ota_url` 为空）；如果把 `ota_url` 指回原作者仓库，OTA 会更新成英文原版。

## 协议

- 代码：MIT（见 `LICENSE`，原版权 Copyright (c) 2025 M5Stack Technology CO LTD；LOADOUT 改动版权归原作者，汉化改动同样以 MIT 发布）。
- 中文字体位图：SIL OFL 1.1，见 `app/assets/LICENSE-NotoSansSC-OFL.txt`。
- 固件链接的第三方组件（LVGL、ESP-IDF、Helix MP3 解码器 RPSL 等）见 [THIRD_PARTY_NOTICES.zh-CN.md](THIRD_PARTY_NOTICES.zh-CN.md)。
- 本项目为社区汉化，与 M5Stack 官方及原作者无隶属关系。
