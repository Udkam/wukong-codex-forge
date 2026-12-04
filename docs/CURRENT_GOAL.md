# 当前目标与发行状态

2026-12-04，开发运行时 **v136-composer-paint-ownership** 已修复新版首页输入框左侧直角底板，并注入本机；用户已确认“已恢复圆角”。215 文件独立源码的 **229/229 检查及 Studio 端到端通过**。用户已授权发布 **v0.18.18**，216 文件正式输入 229/229 与 Studio E2E、38 文件包及同包恢复／前台应用均通过，正在推送源码和上传资产；正式下载暂为 **v0.18.17**。

当前原生来源为 Windows Codex **26.1123.13983.0**。新版将 UI 独立到 `app/resources/webview.asar`；Electron 壳 `app.asar` 的包内版本为 **26.1123.101703**。两个归档的身份分开记录，测试使用当前 UI 归档。

首页 Root 已不再发布旧 utility-bar DOM 标记；它只做布局，真正的 ComposerSurface Body 负责底色、圆角和高光。普通对话仍由 Root 绘制，托管首页可在 Body 外多一层透明 relative transport。正文避让按实际绘制节点测量，并保留 Goal／队列祖先的圆角裁切。

壁纸、字体、首页字标、输入框材质和原生尺寸沿用现有设置。回归及只读实机证据见 [验证记录](VALIDATION.md)，开发交付见 [下一次发行说明](RELEASE_NEXT.md)，预览来源见 [组件预览](previews/README.md)。

[v0.18.17 发行页](https://github.com/Udkam/wukong-codex-theme/releases/tag/v0.18.17) · [Windows 运行包](https://github.com/Udkam/wukong-codex-theme/releases/download/v0.18.17/Wukong-Codex-Theme-0.18.17-Windows.zip) · [SHA256SUMS.txt](https://github.com/Udkam/wukong-codex-theme/releases/download/v0.18.17/SHA256SUMS.txt)。
