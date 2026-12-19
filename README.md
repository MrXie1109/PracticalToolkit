# PracticalToolkit

面向 Windows 的实用软件与浏览器扩展离线归档，方便在新机器或离线环境下一次备齐常用工具。

## 下载

- [Practical-Toolkit.zip](https://github.com/MrXie1109/PracticalToolkit/releases/latest/download/Practical-Toolkit.zip) — 约 1048.5 MiB，ZIP 已启用 Deflate 压缩
- [Practical-Toolkit.zip.sha256](https://github.com/MrXie1109/PracticalToolkit/releases/latest/download/Practical-Toolkit.zip.sha256) — 压缩包校验值
- [Software-List.html](https://github.com/MrXie1109/PracticalToolkit/releases/latest/download/Software-List.html) — 完整软件清单

## 归档内容

- 41 款软件、43 个文件，包含安装包、便携包、Chrome 扩展与 Infinity 主页模板
- 文件名统一去掉版本号与平台后缀，包内目录和文件名全部使用 ASCII，避免跨系统解压时出现文件名乱码
- 压缩包内附 `README.txt`、`Software-List.html`、`Verification.json` 及两份 SHA-256 清单，记录版本、来源、哈希与签名状态
- 涵盖系统工具、影音图像、文档阅读、网络传输、密码安全、开发工具、浏览器扩展与游戏加速等类别，完整列表见 `Software-List.html`

## 校验

`Practical-Toolkit.zip` 的 SHA-256：

```text
4b756493dc0ae1c3ab2886bb38c723b804a01c522f73dc917eddd04c105bff22
```

在 PowerShell 中校验：

```powershell
Get-FileHash -Algorithm SHA256 .\Practical-Toolkit.zip
```

## 说明

- 压缩包内各软件、扩展、模板及安装程序归各自权利人所有，遵循各自许可；使用前请阅读包内对应说明。
- 本仓库的 `LICENSE` 仅适用于仓库内的原创文档，不改变压缩包内第三方内容的许可与归属。
