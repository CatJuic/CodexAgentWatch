# Codex 子代理监测 · CodexAgentWatch

在任务栏查看正在运行的 Codex 子代理数量。展开面板可以按置顶计划查看分工、状态和哪些任务还在运行。

[**下载 v0.2.13 · Windows x64**](https://raw.githubusercontent.com/CatJuic/CodexAgentWatch/cda31235e90521316ef908ce49b6066ea4e1bdbf/v0.2.13/CodexAgentWatch-v0.2.13-win-x64.zip)　·　[SHA-256 校验值](https://raw.githubusercontent.com/CatJuic/CodexAgentWatch/cda31235e90521316ef908ce49b6066ea4e1bdbf/v0.2.13/SHA256SUMS.txt)　·　[反馈问题](https://github.com/CatJuic/CodexAgentWatch/issues)

支持彩色和磨砂玻璃两种外观，可以分别调节透明度和磨砂强度。文字与图标保持清晰，整块面板按背景亮度统一字色。

![三个任务栏工具的演示界面](overview.png)

*左起为系统监控、Codex 用量监控、Codex 子代理监测。图中均为演示数据，三个程序可以独立使用。*

## 第一次使用

1. 在 Windows 上打开 Codex 桌面版，置顶想跟踪的本地对话。使用过子代理的计划可显示更完整的明细。
2. 完整解压到有写入权限的独立文件夹，双击 **CodexAgentWatch.exe**。单击任务栏计数展开，右键打开设置。
3. 在「活跃」「最近」「全部」之间切换，点击一条计划查看子代理。显示「待核实」时请回到对应对话确认。
4. 需要调整分工时，程序可以把增加或停止子代理的请求复制到剪贴板，并尝试打开主对话。请粘贴、核对任务和轮次后自行发送。程序不会自动发送请求或终止进程。

## 数据与卸载

从本机 Codex 数据库和会话记录读取状态，默认使用当前用户的 `.codex`，也支持 `CODEX_HOME`。数据结构变化可能导致暂时无法识别。任务计数可能有延迟，最终状态以原对话为准。

偏好保存在程序目录。反馈问题时请遮住计划名、路径和会话编号。卸载前关闭自启动，从系统托盘选择「退出子代理监测」，再移除单独解压的程序目录。请保留 Codex 自身的数据。

本工具由 CatJuic 独立发布，与 OpenAI 无隶属关系。

## 下载说明

适用于 Windows 11 x64 和 .NET Framework 4.8。主程序未签名。请通过页首链接下载 **CodexAgentWatch-v0.2.13-win-x64.zip** 并对照 SHA256SUMS.txt 校验。请使用上方的 Windows 包，GitHub 的 Source code 压缩包不含可执行程序。

其他任务栏工具　[系统监控](https://github.com/CatJuic/PulseMonitor) · [Codex 用量监控](https://github.com/CatJuic/CodexMeter)

## 支持作者

如果这个工具帮你省了时间，欢迎[用微信赞赏作者](https://github.com/CatJuic/CodexMeter/blob/main/SUPPORT.md)，也可以点个 Star。赞赏完全自愿，所有功能都可以免费使用。
