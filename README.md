# Limbus-Like Lyric Simulator

中文歌词悬浮渲染工具（类 Limbus 风格）：透明无边框、置顶、鼠标穿透的歌词悬浮窗，支持从音乐播放器自动获取歌词、播放进度同步与双语显示。

## 使用说明

1. 打开音乐播放器并播放歌曲（推荐网易云音乐，支持 SMTC 的播放器亦可）
2. 运行本程序
3. 点击 **从播放器获取当前歌词**，或勾选 **自动同步（SMTC/网易云）** 后自动跟随播放
4. 点击 **开始**，歌词悬浮窗开始渲染

## 支持的功能

- **歌词来源**：网易云、QQ音乐、酷狗；网易云支持 **songId 精准歌词**（本地缓存 → songId 歌词 API → 歌名/歌手搜索兜底），避免同名/翻唱版本错配
- **自动同步**（勾选「自动同步（SMTC/网易云）」）：
  - 优先读取网易云本地日志 `cloudmusic.elog`（真实 songId、播放进度、暂停/继续、拖动 seek）
  - 其他播放器回退到 Windows SMTC（系统媒体会话）
  - 暂停 → 歌词冻结在当前句；继续 → 从暂停点恢复；拖动进度条 → 跳到对应时间句
  - 切歌自动重新获取歌词；无歌词/纯音乐时停显并自动重试（2/5/10/20/30s，最多 5 次）
- **歌词显示模式**：原文 / 翻译 / 双语（原文+翻译上下两行）/ 有翻译则翻译
- **渲染效果**：逐字打字动画、随机位置/角度、透视、发光/阴影/描边、淡出残影（每句最多显示两次）、单曲循环、自动切换歌曲、启动延时、界面缩放、预设配色
- **悬浮窗**：透明无边框、置顶、鼠标穿透、无系统阴影（仅覆盖工作区，不含任务栏）
- **界面**：深色 Limbus 风格主题、分组布局、状态栏显示歌词来源

## 依赖

运行时：`PyQt5`、`requests`、`psutil`、`pywin32`、`winrt-Windows.Media.Control`、`winrt-Windows.Foundation`、`netease-cloudmusic-detector`

构建：`pyinstaller`

## 打包（EXE）

本地：

```
.venv\Scripts\python.exe -m PyInstaller --noconfirm --onefile --windowed --collect-all winrt --name LimbusLyricSimulator testauto.py
```

GitHub Action：推送 `vX.Y.Z` 形式的 tag（如 `v1.0.0`）自动在 Windows / Linux / macOS 上构建单文件二进制并附加到 Release。

## 演示

- 演示视频：https://www.bilibili.com/video/BV1UKun6wEbc/?spm_id_from=333.1387.homepage.video_card.click
