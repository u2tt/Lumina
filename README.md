<div align="center">
  <img src="docs/readme-assets/lumina-app-icon.png" alt="Lumina macOS 应用图标" width="128">
  <p><sub>Lumina macOS 应用图标</sub></p>
  <h1>Lumina</h1>
  <p><strong>把本地视频，变成 macOS 桌面动态壁纸。</strong></p>
  <p><a href="https://github.com/u2tt/Lumina/releases"><strong>查看 Releases</strong></a> &nbsp;·&nbsp; <a href="https://github.com/u2tt/Lumina"><strong>浏览源码</strong></a></p>
  <p>
    <a href="https://github.com/u2tt/Lumina/releases/latest"><img src="https://img.shields.io/github/v/release/u2tt/Lumina?display_name=tag&amp;style=flat-square" alt="Lumina 最新 Release"></a>
    <a href="https://github.com/u2tt/Lumina/releases"><img src="https://img.shields.io/github/downloads/u2tt/Lumina/total?style=flat-square" alt="GitHub Release 下载量"></a>
    <a href="https://github.com/u2tt/Lumina/blob/main/LICENSE"><img src="https://img.shields.io/github/license/u2tt/Lumina?style=flat-square" alt="MIT 许可证"></a>
    <a href="https://github.com/u2tt/Lumina/stargazers"><img src="https://img.shields.io/github/stars/u2tt/Lumina?style=flat-square" alt="GitHub Stars"></a>
    <img src="https://img.shields.io/badge/target-macOS%2013%2B-6e7681?logo=apple&amp;logoColor=white&amp;style=flat-square" alt="macOS 13+ 目标版本">
    <img src="https://img.shields.io/badge/architecture-Apple%20Silicon%20arm64-555?logo=apple&amp;logoColor=white&amp;style=flat-square" alt="Apple Silicon arm64">
    <img src="https://img.shields.io/badge/language-Swift-FA7343?style=flat-square" alt="Swift">
  </p>
</div>

Lumina 使用 Swift 和 macOS 系统框架播放本地视频。默认壁纸窗口位于系统壁纸之上、桌面图标之下；它不接收鼠标事件，也不会遮挡普通应用窗口。

## 功能

- 单个视频循环播放；选择文件夹则按文件名顺序轮播其中的视频，支持每轮不重复的随机顺序。
- 菜单栏提供暂停、下一幅、选择视频、随机播放和设置入口；设置窗口也可拖入视频文件。
- 提供 0.5×、1×、1.5×、2×、3×、5× 播放速度，以及画面填充、音量和压暗设置。
- 可选在全屏应用、电池供电或壁纸被窗口完全遮挡时暂停；锁屏和屏幕休眠时会暂停。
- 多显示器分别显示壁纸；显示器配置变化时会重建壁纸窗口。
- 只记录视频路径，不复制或移动源文件。

## 隐私与本地数据

视频从所选本地路径读取。设置（包括视频路径）保存在本机 macOS `UserDefaults` 中；日志写入 `~/Library/Logs/Lumina.log`。设置无法解码时，应用还可能在 `~/Library/Logs/Lumina.settings.corrupt.json` 留下损坏设置备份。日志或备份可能包含文件名和路径，分享前请检查。

## 系统要求

- macOS 13 或更高版本
- Apple Silicon（arm64）

## 安装

### 预编译版本

前往 [Releases](https://github.com/u2tt/Lumina/releases) 查看当前版本、可用附件及该版本的安装说明。当前可确认的 Release 为 [v1.8.0](https://github.com/u2tt/Lumina/releases/tag/v1.8.0)。

发布包使用 ad-hoc 签名，首次打开时 macOS 可能显示安全提示；请按 Release 页面说明处理。

### 从源码构建

需要 Xcode Command Line Tools（不需要完整 Xcode）。**运行脚本前先看清清理范围**：`build/build.sh` 默认会结束运行中的 Lumina 并替换 `/Applications/Lumina.app`；使用 `--no-install` 可跳过这一步，但脚本仍会删除仓库根目录和 `dist/` 中匹配的 `*.app`，并清理 `dist/Lumina-*.zip` 后生成新包。运行前请确认这些位置没有需要保留的应用包或 ZIP。

```bash
xcode-select --install

git clone https://github.com/u2tt/Lumina.git
cd Lumina
bash build/build.sh --no-install
```

`--no-install` 生成 `dist/Lumina-<version>.zip`，但不替换 `/Applications/Lumina.app`。

## 使用

从菜单栏 Lumina 图标打开「选择视频…」：选一个文件可循环播放，选文件夹会将其中的视频加入播放列表。文件夹扫描不递归子目录。也可以把单个视频拖入设置窗口。

命令行示例（安装后的默认路径）：

```bash
# 播放并循环单个视频
/Applications/Lumina.app/Contents/MacOS/Lumina --video "$HOME/Movies/wallpaper.mp4"

# 播放文件夹中的视频并随机排序
/Applications/Lumina.app/Contents/MacOS/Lumina --video "$HOME/Movies/壁纸" --shuffle

# 2 倍速、音量 0.3，并压暗画面
/Applications/Lumina.app/Contents/MacOS/Lumina \
  --video "$HOME/Movies/wallpaper.mp4" --speed 2 --volume 0.3 --dim 0.2
```

| 参数 | 说明 |
|---|---|
| `--video <路径…>` | 一个或多个视频文件或文件夹；文件夹只扫描当前目录 |
| `--shuffle` | 随机播放；每轮不重复 |
| `--fill <模式>` | `fill` 裁切铺满（默认）、`fit` 保留比例或 `stretch` 拉伸 |
| `--volume <0–1>` | 音量，默认 `0`（静音） |
| `--speed <倍率>` | `0.5`、`1`、`1.5`、`2`、`3` 或 `5`；其他数值吸附到最近档位 |
| `--dim <0–0.8>` | 压暗画面 |
| `--dump` | 打印当前设置后退出 |
| `--reset` | 清除 Lumina 的应用偏好设置后退出；不清除单独保存的登录启动设置 |

首次运行时，如果系统 Aerial 素材目录中存在可读的 `.mov` 文件，Lumina 会选取其中一个作为默认视频。视频移走、重命名或删除后，已保存的路径会失效；重新选择视频即可恢复。

## 开发与测试

应用源码位于 `Sources/Lumina/`，构建与打包脚本位于 `build/`。冒烟测试脚本为 `build/smoke_test.sh`，需要 `ffmpeg`，并要求 Lumina 已安装。

> **注意：** 冒烟测试会结束运行中的 Lumina、清空应用偏好设置和 `~/Library/Logs/Lumina.log`，且不会恢复这些数据；单独保存的登录启动设置不会由此清除。只在可丢弃的测试环境运行。

## 许可证

[MIT](LICENSE)
