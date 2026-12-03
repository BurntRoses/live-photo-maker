# 一刻 LIVE · Live Photo Maker

简体中文 · [English](README.en.md)

**让静态照片拥有短暂的镜头运动。**

一刻 LIVE 是在浏览器中运行的实况照片制作工具。导入照片或视频，调整镜头运动、景深、声音和画面细节，预览满意后导出适合不同设备的动态照片或视频。

[在线使用](https://burntroses.github.io/live-photo-maker/) · [下载离线入口与 Mac 导入工具](https://github.com/BurntRoses/live-photo-maker/releases)

## 特色功能

- **照片转实况**：模拟手持镜头、推拉、远近视差、对焦和运动模糊，让静态画面产生自然的短暂运动。
- **视频转实况**：从视频提取主图和动态片段。
- **画面与声音**：可加入热气、烛光、环境声，调整效果后反复预览。
- **照片信息**：读取与编辑照片元数据。
- **本地处理**：照片、视频在浏览器内处理；识别模型和兼容编码器按需联网加载。

## 使用与导出

导入照片或视频，调整效果并预览，选择目标格式：

| 格式 | 用途 |
| --- | --- |
| 安卓动态照片 / 华为格式 | 保存原文件并传输至目标设备，图库识别取决于设备和系统版本。 |
| 苹果 Live Photo | 导出 JPG＋MOV 配对包；解压后用下载页的 Mac 导入工具存入照片图库，再同步至 iPhone。 |
| MP4 | 通用动态视频。 |
| GIF | 无声动图。 |

下载的 HTML 可直接打开；内置声音从在线资源加载，首次使用全部功能并非完全离线。

## 开发

Node.js 24、pnpm 11：

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
pnpm preview
```

构建输出为 `dist/index.html` 和 `dist/audio/`。Mac 导入工具需 Xcode Command Line Tools：

```sh
sh tools/macos/build.sh
```

## macOS 导入工具首次打开

项目的本地构建脚本使用临时签名，未经过 Apple 公证。若从项目 Release 下载的导入工具首次打开时出现「无法验证开发者」或「无法打开」等提示，请先确认下载来源。在「系统设置 → 隐私与安全性」中选择「仍要打开」（如可用）。

若已将导入工具放入「应用程序」，且确认来源可信，可在终端执行：

```sh
xattr -dr com.apple.quarantine "/Applications/Live Photo Importer.app"
```

此命令只移除指定应用的下载隔离属性，不关闭全局安全保护。仍提示损坏时请重新下载；不要绕过明确的恶意软件警告。[Apple 官方说明](https://support.apple.com/zh-cn/102445)。

## 许可

[GPL-3.0-or-later](LICENSE)。第三方软件和 CC0 音频的版权、来源与许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) 和 [licenses/](licenses/)。
