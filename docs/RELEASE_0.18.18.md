# v0.18.18 新版输入框圆角与原生绘制层适配

已于 2026-12-04 发布为 GitHub Latest 正式版。源码提交 `a4015d7` 与 v0.18.18 标签已推送，两资产回下载校验通过。

运行时 **v136-composer-paint-ownership**，适配 Windows Codex **26.1123.13983.0**（Electron 壳包内 **26.1123.101703**）。正式输入、运行包与远程资产分别核验，完整证据见验证记录。

修复新对话输入框左侧的方形高光底板。新版首页由内层 Body 绘制圆角底板，主题改为跟随实际 ComposerSurface；普通对话仍由原生 Root 绘制。正文避让同步按真实底板测量，覆盖单多行、附件、托管包装及嵌套输入区，并保留 Goal／排队消息的原生祖先裁切。

壁纸、字体、首页字标、输入框材料和控件尺寸保持现有设置。用户已实机确认“已恢复圆角”。同步适配独立 webview.asar，并迁移首页、项目条、状态条、右侧标签页、设置图标及浮层回归输入，保留原生几何、交互、状态与恢复检查。

216 文件正式版本输入的完整检查 **229/229** 与 Studio 端到端通过。38 文件运行包通过白名单、源码／ZIP／解压哈希核验；同包恢复原生和前台重新应用通过。GitHub Latest、ZIP 与校验文件回下载及 GitHub digest 比对全部通过，详见 [验证记录](VALIDATION.md)。冷启动与卸载未执行。当前 [组件预览](previews/README.md) 使用真实原生展示组件、CSS 与示例内容，不是实际聊天截图。

解压 Windows 运行包后，完全退出桌面客户端，再双击 `start.cmd`。[使用说明](QUICK_START.txt)

[v0.18.18 发行页](https://github.com/Udkam/wukong-codex-theme/releases/tag/v0.18.18) · [Windows 运行包](https://github.com/Udkam/wukong-codex-theme/releases/download/v0.18.18/Wukong-Codex-Theme-0.18.18-Windows.zip) · [SHA256SUMS.txt](https://github.com/Udkam/wukong-codex-theme/releases/download/v0.18.18/SHA256SUMS.txt)。
