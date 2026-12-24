# TeleSec Workbench

用于通信日志脱敏、表格批处理和文件加密的 Windows 桌面工具。本仓库提供软件下载与校验文件。

## Windows 64 位 · v1.1.0

选择一个版本即可。两者功能相同，无需登录 GitHub。

| 下载 | 大小 | 使用方式 |
| --- | ---: | --- |
| [**便携版 portable.exe**](https://github.com/bingkele540-dot/telesec-workbench-downloads/releases/download/v1.1.0/TeleSec-Workbench-1.1.0-portable.exe) | 107.3 MiB | 双击运行，无需安装 |
| [**安装版 setup.exe**](https://github.com/bingkele540-dot/telesec-workbench-downloads/releases/download/v1.1.0/TeleSec-Workbench-1.1.0-setup.exe) | 119.2 MiB | 按向导安装，可创建快捷方式 |

[下载 SHA-256 校验文件](https://github.com/bingkele540-dot/telesec-workbench-downloads/releases/download/v1.1.0/SHA256SUMS.txt)

两个程序均未进行代码签名。运行前可在下载目录打开 PowerShell，执行 `Get-FileHash .\TeleSec-Workbench-1.1.0-*.exe -Algorithm SHA256`，与校验文件逐项比对。

## 使用提示

- 便携版的密钥簿也保存在本机用户目录。换机前请备份密钥，使用令牌化时还需备份映射库。请将备份口令与文件分开保管。
- 表格只导出当前工作表，首行按表头处理。自动识别可能遗漏敏感信息，外发前请人工复核。
- 还原文件时请选择空目录，程序不会覆盖已有同名文件。

[全部版本](https://github.com/bingkele540-dot/telesec-workbench-downloads/releases)
