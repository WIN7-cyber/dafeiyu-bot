# 大肥鱼 Bot v2.0.0 全功能整合包

Windows x64 的 QQ 陪伴机器人整合包：AstrBot + NapCat + 8 页本机控制台 + 发布agent（小红书/B站）+ gpt-image + bili-cli + 3 个 DSH 插件 + ffmpeg。

<img width="1549" height="1050" alt="ad98e47613608eda9ab27761817c8aee" src="https://github.com/user-attachments/assets/ff1880af-4270-4902-b75d-6a88f5b61dd4" />


## 下载与安装

- 打开本仓库的 **Releases**，下载 大肥鱼Bot安装包-v2.0-全功能.zip（约 291 MB）。
- 解压到普通目录（不要放 DSH 低完整性工作区），运行：

`powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -MasterQQ 主人QQ -BotQQ 机器人QQ
`

- 详细步骤、验收和排错见压缩包内 给DSH的安装说明.md。

## 说明

- 包内不含账号、API Key、登录缓存、聊天记录、outbox 内容。
- QQ 与 B站需要本人扫码；小红书发布需自行安装/配置蚁小二 yxer（UNLICENSED，不随包分发）。
- 安装器默认走阿里云 PyPI 镜像，可用 -IndexUrl https://pypi.org/simple 切换。
- 版本：v2.0.0，构建日期 2026-12-08。
