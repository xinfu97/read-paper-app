# 科研文献整理助手 · ReadPaper Assistant

面向科研工作的 Windows 桌面软件，集文献检索、文献管理、研究知识库、AI 辅助筛选、思维导图、待办清单、日历、Word/PPT 引文插件于一体。

> 本仓库仅用于发布**稳定版**安装包、使用手册与版本说明，不包含程序源码。

## 下载最新稳定版：V1.2.7

- [前往 Releases 下载安装包与使用手册](https://github.com/xinfu97/read-paper-app/releases/tag/v1.2.7)

Release 资产包含：

- `ReadPaper-Assistant-v1.2.7-Setup.exe`：Windows 安装版（科研文献整理助手 v1.2.7 Setup.exe）
- `ReadPaper-Assistant-User-Manual-V1.2.7.pdf`：使用手册（科研文献整理助手_使用手册_V1.2.7.pdf）
- `SHA256SUMS.txt`：安装包与使用手册校验值

## V1.2.7 更新内容

- 修复 `win-unpacked` 绿色版与安装版侧边栏左上角 Logo 不显示的问题，同时修复窗口图标加载路径。
- 修复 Word 引文插件「删除整条引文」无响应，改为弹窗内二次确认。
- 「已选引文」标题栏与文献详情弹窗新增「清空已选」按钮。
- 修复主程序文献详情右上角操作按钮超出界面。
- 增强 AI「一键检查题录规范性」的返回解析与分批重试，减少 JSON 解析失败报错。

## 安装说明

1. 下载并运行 `ReadPaper-Assistant-v1.2.7-Setup.exe`，按向导完成安装。
2. 安装包未进行代码签名，Windows SmartScreen 可能提示未知发布者，请选择「仍要运行」。
3. 支持 Windows 10 / 11 64 位。
4. 数据保存在本机 `%APPDATA%\read-paper-app-1.2`，升级安装不会覆盖旧版归档目录。
5. 如遇杀毒软件误报，请将安装目录与数据目录加入信任；软件不会上传本地文献库数据（AI 功能仅在您配置并调用时发送必要文本）。

## 许可与版权

闭源专有软件，详见 [LICENSE.txt](./LICENSE.txt)。授权申请与联系邮箱：readpaper_assis01@163.com
