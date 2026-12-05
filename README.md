# Luma Windows 便携版

Luma 是用于荧光图像信号检测、细胞轮廓复核和定量结果导出的本地工作台。这个仓库提供 Windows 便携包、中文使用说明和验收报告。

**当前版本：[0.1.0 Preview 1（v0.1.0-preview.1）](https://github.com/jianhui1006/bio-releases/releases/tag/v0.1.0-preview.1)**

## 下载并启动

1. 打开上面的版本页面，在 **Assets** 中下载 `Luma-Windows-x64-20261205-tested.zip`。下载软件包需要网络；GitHub 自动提供的 `Source code` 压缩包不是可运行的便携包。
2. 将 ZIP **完整解压**到自己的可写文件夹，打开其中的 `Luma-Windows-x64` 文件夹。不要直接在压缩包内启动，也不要放入 `Program Files`。
3. 双击 `Start-Luma.cmd`，等待自检完成，浏览器会自动打开本地工作台。包内包含应用代码、运行环境、依赖和 cyto3 细胞模型，不需要另装全局 Python 或 uv。
4. 按“图像 → 标定 → 检测 → 细胞”操作，复核后从“结果”导出。使用期间保留启动窗口；结束时在该窗口按 **Ctrl+C**。

安装器尚未提供，本次发布为解压使用的 x64 便携版。

- [Windows 使用说明](Windows-使用说明.md)：完整操作流程、数据备份恢复、PNG 与表格导出、测量定义。
- [Windows 验收报告 · 2026-12-05](Windows-验收报告-20261205.md)：测试范围、速度、内存和跨平台差异。
- [全部版本](https://github.com/jianhui1006/bio-releases/releases)
- [发行清单](release-manifest.json) · [文件校验值](SHA256SUMS)

上述两份说明也作为版本附件提供，下载文件名分别为 `Luma-Windows-User-Guide.md` 和 `Luma-Windows-Acceptance-20261205.md`，可下载后阅读。

## 本次验证范围

2026-12-05 在 **Windows Server 2022 Datacenter x64、2 核 CPU、4 GB 内存、联网环境**完成验收：17 项 HTTP 功能检查、9 项真实 Edge 页面自动检查通过，并另行确认了桌面快捷方式双击启动后自动打开工作台。

Windows 10/11、断网执行、普通非管理员账号、旧数据迁移未在本轮实测。自动检测和细胞建议仍需人工复核；验收通过不表示已证明生物学识别准确率。

## 软件包校验

| 项目 | 值 |
| --- | --- |
| 文件 | `Luma-Windows-x64-20261205-tested.zip` |
| 大小 | 495,979,014 字节（约 473 MiB） |
| SHA-256 | `f00f6a933ee43d5a2a535157229d46b54083dcd66cafecc0b083d149e5a64318` |

包内 `package-manifest.json` 的 `windows_execution_validated: false` 及随包说明保留构建时状态。发布的 ZIP 保持实测文件不变；验收结论以包外的本次验收报告及其对应 SHA-256 为准。

第三方组件及运行库的许可材料见 ZIP 内相应目录及发布附件。另附 fastremap 1.21.0 的原始源码包、许可文本和来源说明；主 ZIP 保持实测时的原始字节：

- [fastremap 原始源码包](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0.tar.gz)
- [LGPL-3.0 许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-LICENSE.txt) · [GPL-3.0 许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-GPL-3.0.txt)
- [附带 winpthreads 的许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-WINPTHREADS-LICENSE.txt)
- [来源与校验说明](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-NOTICE.md)
