# OAL Releases

本仓库仅用于 **OAL（OriginArc Launcher）** 官方安装包与自动更新包分发，不包含项目源代码。

## Release Tag 与资产约定

| 版本线 | Tag 格式 | 安装包资产 | 校验文件 |
| --- | --- | --- | --- |
| 玩家版 (OAL) | `player-v<version>` | `OAL_<version>_x64-setup.exe` | `OAL_<version>_x64-setup.exe.sha256` |
| 管理版 (OAL Admin) | `admin-v<version>` | `OAL-Admin_<version>_x64-setup.exe` | `OAL-Admin_<version>_x64-setup.exe.sha256` |

- 校验文件格式：`<64位小写hex> *<安装包文件名>`（与 GitHub Release API 原生 `digest` 字段均会被客户端自动识别）。
- 官网：https://bcatf.com