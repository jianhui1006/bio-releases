# Luma Windows 本地版

Luma 是用于荧光图像信号检测、细胞轮廓复核和定量结果导出的本地工作台。本仓库提供 Windows 发行文件、中文使用说明和验收报告。

**当前版本：[0.1.0 Preview 1（v0.1.0-preview.1）](https://github.com/jianhui1006/bio-releases/releases/tag/v0.1.0-preview.1)**

完整 EXE 安装器已通过独立验收，并追加到同一个版本。原便携 ZIP 保持不变，不创建新的应用版本；安装器中的应用、环境和模型也与该 ZIP 保持一致。

## 选择下载形式

| 形式 | 文件 | 使用方式 |
| --- | --- | --- |
| **推荐：完整 EXE 安装器** | [Luma-Setup-0.1.0-preview.1.exe](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/Luma-Setup-0.1.0-preview.1.exe) | 中文安装向导、开始菜单及可选桌面快捷方式，程序与数据分开存放 |
| ZIP 便携版 | [Luma-Windows-x64-20261205-tested.zip](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/Luma-Windows-x64-20261205-tested.zip) | 完整解压到可写目录，双击 `Start-Luma.cmd` |

在版本页面的 **Assets** 中选择对应文件。GitHub 自动提供的 `Source code` 压缩包不是可运行的软件包。下载需要网络；两种形式均带有运行环境、依赖和 cyto3 模型，安装及首次启动不下载依赖或模型，不需要 Python、uv 或镜像配置。

安装版默认只为当前用户安装到 `%LOCALAPPDATA%\Programs\Luma`。启动后仍在本机浏览器中打开，计算和数据保存在本机。使用期间保留启动窗口；结束时在该窗口按 **Ctrl+C**。安装器未做代码签名，Windows 可能显示“未知发布者”，请核对下载来源和下方校验值。

安装版数据默认位于 `%LOCALAPPDATA%\Luma\data`，原图资料库位于 `%LOCALAPPDATA%\Luma\source`；显式设置的 `BIO_DATA_DIR`、`BIO_SOURCE_DIR` 继续生效。升级和卸载保留数据。更改已安装的程序位置须先卸载再安装。从便携版迁移须先停止两个版本并完整备份 `data`、`source`，不能覆盖或合并两份已经使用过的数据库。

- [Windows 安装说明](Windows-安装说明.md)：安装、启动、数据位置、备份迁移和卸载。
- [Windows 使用说明](Windows-使用说明.md)：操作流程、测量定义和导出。
- [Windows 安装器验收报告 · 2026-12-05](Windows-安装器验收报告-20261205.md)：安装器独立验收范围与结果。
- [Windows 便携版验收报告 · 2026-12-05](Windows-验收报告-20261205.md)：原 ZIP 的测试范围、速度、内存和跨平台差异。
- [全部版本](https://github.com/jianhui1006/bio-releases/releases) · [便携版发行清单](release-manifest.json) · [便携版校验值](SHA256SUMS) · [安装器发行清单](installer-release-manifest.json) · [安装器校验值](INSTALLER-SHA256SUMS)

原便携版使用说明与验收报告也作为版本附件提供，文件名分别为 `Luma-Windows-User-Guide.md` 和 `Luma-Windows-Acceptance-20261205.md`。

## 验收范围

**便携 ZIP：**2026-12-05 在 Windows Server 2022 Datacenter x64、2 核 CPU、4 GB 内存、联网环境完成验收：17 项 HTTP 功能检查、9 项真实 Edge 页面自动检查通过，并另行确认桌面快捷方式双击后自动打开工作台。Windows 10/11、断网执行、普通非管理员账号、旧数据迁移未在这轮便携版验收中实测。

**EXE 安装器：**在同一 Windows Server 2022 环境通过 18 项安装流程、17 项 HTTP 和 9 项 Edge 检查；另在真正的非管理员账号下通过 13 项检查。卸载前后 61 个数据文件摘要相同，同路径重装后可重开保存结果。具体范围和限制见独立安装器报告。

自动检测和细胞建议仍需人工复核；执行验收不表示已经证明生物学识别准确率。

## 文件校验

| 文件 | 大小 | SHA-256 |
| --- | ---: | --- |
| `Luma-Setup-0.1.0-preview.1.exe` | 425,498,243 字节 | `0f032b12586f84e4a6b03458de0d7d046dd3fc66ef7aad21190e7db2cbf212d2` |
| `Luma-Windows-x64-20261205-tested.zip` | 495,979,014 字节 | `f00f6a933ee43d5a2a535157229d46b54083dcd66cafecc0b083d149e5a64318` |

包内 `package-manifest.json` 的 `windows_execution_validated: false` 及随包说明保留构建时状态。原 ZIP 及安装器内的对应载荷保持实测文件字节不变；实际验收结论以包外报告及其对应文件 SHA-256 为准。

## 第三方许可与源码

EXE 已包含第三方许可及 fastremap 1.21.0 原始源码补充材料，安装后位于 `licenses`，其他组件许可保留在 `app\runtime` 中。便携版的组件许可位于 ZIP 内相应目录；以下补充材料继续作为原版本附件提供，转交便携版时应一并保留：

- [fastremap 原始源码包](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0.tar.gz)
- [LGPL-3.0 许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-LICENSE.txt) · [GPL-3.0 许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-GPL-3.0.txt)
- [附带 winpthreads 的许可文本](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-WINPTHREADS-LICENSE.txt)
- [来源与校验说明](https://github.com/jianhui1006/bio-releases/releases/download/v0.1.0-preview.1/fastremap-1.21.0-NOTICE.md)
