# catl-app

macOS 常用工具与应用的 ZIP 镜像下载仓库，统一通过 **GitHub Releases** 分发（避免 Git LFS 免费额度限制，并方便无法直接下载 DMG 的环境使用）。

- **最新正式版入口**：[Latest Release (`v2026.12.18`)](https://github.com/KurisuZhang/catl-app/releases/latest)
- **全部历史版本**：[All Releases](https://github.com/KurisuZhang/catl-app/releases)

## 最新安装包清单 (`v2026.12.18`)

| 应用 / 套件 | 版本 | 架构与系统要求 | 大小 | 下载链接 |
| :--- | :--- | :--- | ---: | :--- |
| **Antigravity** | `2.41.2` | Apple Silicon (`arm64`), macOS 13+ | 222.70 MB | [Antigravity-2.41.2-mac-arm64.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/Antigravity-2.41.2-mac-arm64.zip) |
| **DeepSeek Harness** | `0.3.0-rc.2` | Apple Silicon (`arm64`), macOS 13+ | 377.86 MB | [DeepSeek-Harness-0.3.0-rc.2-mac-arm64.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/DeepSeek-Harness-0.3.0-rc.2-mac-arm64.zip) |
| **MarkFlowy** | `1.5.0` | Apple Silicon (`arm64`), macOS 10.13+ | 28.29 MB | [MarkFlowy-1.5.0-mac-arm64.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/MarkFlowy-1.5.0-mac-arm64.zip) |
| **iTerm2** | `3.7.10` | Universal (`arm64` / `x86_64`), macOS 13+ | 76.97 MB | [iTerm2-3.7.10-mac-universal.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/iTerm2-3.7.10-mac-universal.zip) |
| **Obsidian** | `1.14.5` | Universal (`arm64` / `x86_64`), macOS 12+ | 225.02 MB | [Obsidian-1.14.5-mac-universal.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/Obsidian-1.14.5-mac-universal.zip) |
| **Maccy** | `2.7.1` | Universal (`arm64` / `x86_64`), macOS 14+ | 4.49 MB | [Maccy-2.7.1-mac-universal.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/Maccy-2.7.1-mac-universal.zip) |
| **Mac Terminal 离线安装套件** | iTerm2 3.7.6 + OMZ 等 | Apple Silicon (`arm64`), macOS 13+ | 67.87 MB | [Mac-Terminal-Offline-Complete.zip](https://github.com/KurisuZhang/catl-app/releases/download/v2026.12.18/Mac-Terminal-Offline-Complete.zip) |

## 使用说明

- **普通 `.app` 压缩包**：下载后解压，将 `.app` 拖入「应用程序」（`/Applications` 或 `~/Applications`）即可。
- **Mac Terminal 离线安装套件**：解压后进入 `mac-terminal-offline-kit` 目录执行 `bash install_offline.sh`（详见包内 `README.md`）。
- **SHA-256 校验**：每个安装包的 SHA-256 校验和均记录在对应 Release 说明页中，可用 `shasum -a 256 <文件名>` 核对。

## 维护说明

- `.gitignore` 已忽略新增的 `*.zip` 与 `.DS_Store`，请勿再将大体积压缩包提交到 Git LFS，统一通过 GitHub Releases 上传。
