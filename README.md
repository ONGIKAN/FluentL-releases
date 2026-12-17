# FluentL Downloads

FluentL 是一套用 Rust 实现的 LBM（格子玻尔兹曼）流体仿真软件。

本仓库**仅托管各版本安装包的 Release 附件**，不包含源码；源码仓库不对外公开。

## 下载入口

请到 **[Releases](https://github.com/ONGIKAN/FluentL-releases/releases/latest)** 页面获取最新安装包：

| 平台 | 格式 | 说明 |
| --- | --- | --- |
| Windows x64 | `.msi` | 桌面端安装包 |
| Linux x86_64 | `.AppImage` | 桌面端 AppImage（Ubuntu 22.04+，可执行后直接运行） |
| Android | `.apk` | 移动端安装包（arm64-v8a / x86_64） |
| Android | `.apk.idsig` | APK 签名校验文件（配合 APK 使用） |

每个 Release 均附带对应文件的 SHA-256 校验清单（`SHASUMS256.txt`），安装前建议核对哈希。

## 版本说明

- 安装包为测试构建（test build），功能与数值仍在持续迭代。
- 历史版本可在 [Releases](https://github.com/ONGIKAN/FluentL-releases/releases) 中按需下载。
