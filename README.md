# Wukong Codex Theme

为 Windows Codex / ChatGPT 桌面客户端带来悟空背景与玻璃材质，支持深色和浅色主题。内置 10 张战斗图与 3 张风景图，可用快捷键切换。

**[下载 Windows 运行包](https://github.com/Udkam/wukong-codex-theme/releases/download/v0.18.17/Wukong-Codex-Theme-0.18.17-Windows.zip)** · [使用说明](docs/QUICK_START.txt) · [更新记录](https://github.com/Udkam/wukong-codex-theme/releases)

## 效果预览

v0.18.18 的修正适配 Windows Codex 26.1123.13983.0：新对话高光只绘制在原生圆角底板，正文避让也跟随实际底板；普通对话、项目条、Goal 和排队消息保留各自绘制归属。首页字标、壁纸、字体、输入框材质和原生尺寸沿用现有设置。**已获发布授权，正在完成发行验证；上方正式下载暂为 v0.18.17。** [版本状态](docs/CURRENT_GOAL.md) · [组件预览](docs/previews/README.md)

| 深色 | 浅色 |
| :---: | :---: |
| ![深色新版首页输入框组件夹具](docs/previews/dark-native-composer-corners-fixture-20261204.png) | ![浅色新版首页输入框组件夹具](docs/previews/light-native-composer-corners-fixture-20261204.png) |

预览由当前安装包的真实输入组件、原生 CSS 和示例内容生成，属于组件夹具，并非实际聊天截图。实机读取和用户确认范围见 [验证记录](docs/VALIDATION.md)。

## 开始使用

需要 Windows 和已安装的官方桌面客户端，无需另装 Node.js、Python 或 npm。

1. 下载上方 Windows 运行包，完整解压到固定文件夹。
2. 完全退出 Codex / ChatGPT，包括系统托盘中的后台实例。
3. 双击解压目录中的 **start.cmd**。

保留整个解压目录；日常使用主题时也从 start.cmd 启动。背景切换等快捷键见 [使用说明](docs/QUICK_START.txt)。

恢复原生界面：完全退出应用，再从官方入口启动。

---

[开发文档](docs/DEVELOPMENT.md) · [当前发行说明](docs/RELEASE_0.18.17.md) · [验证记录](docs/VALIDATION.md) · [问题反馈](https://github.com/Udkam/wukong-codex-theme/issues)
