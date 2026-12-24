# 故障排除文档

遇到问题时，先按下面的顺序试一遍：

1. 确认使用的是 Releases 页面上**最新版本**的对应平台文件；
2. 在抖音 App 里重新点「分享 → 复制链接」，把整段分享文本原样粘贴进去；
3. 换一个公开视频试试，判断是单个视频的问题还是整个工具的问题；
4. 开启调试模式（见文末），把终端输出和 `debug_page.html` 留下来排查。

## 常见错误与解决方法

### `未找到有效的抖音链接`

粘贴的文本里没有程序认识的链接。程序目前只匹配：

- `https://v.douyin.com/...`（标准短链接，以及带 `-` 的新格式）
- `https://www.douyin.com/video/数字ID`
- `https://www.iesdouyin.com/share/video/数字ID`
- `https://www.douyin.com/note/数字ID`

检查链接是否以 `https://` 开头、是否被换行或空格截断。详见 [链接格式说明](LINK_FORMATS.md)。

### `未找到重定向地址`

程序会请求提取出的链接并读取响应头里的 `Location`。出现这个错误通常是：

- 短链接已过期，或需要登录/验证；
- 网络问题导致请求没有正常返回；
- 所用链接本身不返回 302 跳转（可以换用抖音 App 直接复制出来的 `v.douyin.com` 短链接）。

重新复制一条新的分享链接，稍等片刻再试。如果一直失败，检查当前网络能否正常打开这个链接。

### `无法提取任何视频地址` / `无法提取视频地址`

页面里既没有解析到 `bit_rate`，也没能从常见字段里拿到视频地址。可能的原因：

- 抖音页面结构发生了变化（需要更新程序）；
- 视频已被删除、设为私密，或需要登录才能观看；
- 该链接是纯图文笔记，没有视频；
- 使用的是 `note` 链接，但内容里没有可下载的视频。

可以先拿一个公开视频验证；如果所有视频都失败，带上调试信息提 Issue。

### `没有找到可用的视频`

页面解析完成后一个清晰度都没有拿到。处理方式与上一条相同：换一个公开视频重试，
确认网络正常；如果持续出现，说明页面结构可能变了。

### `无法从页面中提取视频地址`

这是早期 README 里提到的报错，含义和上一条相同：页面里没找到可用的视频地址。
按上面的方法排查即可。

### 下载过程中断、卡住或报网络错误

- 检查网络连接，稍后重试；
- 视频越大下载时间越长，留意终端里的 `下载进度: xx%` 有没有在变化；
- 如果是公司网络/代理环境，确认能访问 `douyin.com` 相关的 CDN 地址；
- 重新运行程序，换一个清晰度再试一次。

### macOS：`Bad CPU type in executable`

下载了和本机芯片不匹配的版本。在终端执行 `uname -m`：

- 输出 `arm64` → 下载 `douyin_downloader-macos-arm64`；
- 输出 `x86_64` → 下载 `douyin_downloader-macos-x64`。

Apple Silicon 机器如果安装了 Rosetta 2 也能运行 x64 版本，但推荐直接用 arm64 版本。

### macOS：`Permission denied` / `zsh: permission denied`

GitHub 的下载文件不保留可执行权限，需要手动加：

```bash
chmod +x douyin_downloader-macos-arm64   # Intel 用 douyin_downloader-macos-x64
./douyin_downloader-macos-arm64
```

如果是在 Finder 里双击打开的，请改为在终端中运行。

### macOS：提示「无法打开，因为无法验证开发者」

这是 Gatekeeper 对未公证程序的提示。可以执行下面的命令后重试：

```bash
xattr -d com.apple.quarantine douyin_downloader-macos-arm64
```

或者 打开「系统设置 → 隐私与安全性」，在底部找到被阻止的程序，点击「仍要打开」。
详见 [README 的 macOS 用户注意事项](README.md#macos-用户注意事项-)。

### Windows：提示「Windows 已保护你的电脑」

这是 SmartScreen 对没有数字签名程序的提示。点击「更多信息」→「仍要运行」即可。

### 下载的视频带有水印

请参考 [无水印下载说明](NO_WATERMARK.md)。

### 视频保存在哪里？

程序会保存到**系统默认下载目录**下的 `douyin_videos` 文件夹：

- macOS：`~/Downloads/douyin_videos/`
- Windows：一般是 `C:\Users\<用户名>\Downloads\douyin_videos\`
- Linux：一般是 `~/Downloads/douyin_videos/`

如果程序拿不到系统下载目录，会退回到程序当前目录下的 `video/douyin_videos/`。
程序启动时会打印 `视频保存目录: ...`，以那一行显示的路径为准。

文件名为 `douyin_<Unix 时间戳>.mp4`，例如 `douyin_1706342400.mp4`。

### 找不到 `video` 文件夹

实际上默认目录是下载目录下的 `douyin_videos`（见上一条），不是程序旁边的 `video` 文件夹。
请看程序启动时打印的 `视频保存目录: ...`。

## 调试模式

设置环境变量 `DEBUG=1` 后运行，程序会把抓到的页面 HTML 保存到**当前工作目录**下的
`debug_page.html`：

```bash
# macOS / Linux
DEBUG=1 ./douyin_downloader-macos-arm64
```

```cmd
:: Windows cmd
set DEBUG=1
douyin_downloader-windows-x64.exe
```

```powershell
# Windows PowerShell
$env:DEBUG=1
.\douyin_downloader-windows-x64.exe
```

在 `debug_page.html` 里可以搜索 `bit_rate`、`download_addr`、`play_addr` 等字段，确认页面里到底有没有
可用的地址。该文件可能包含页面信息，提 Issue 前请自行检查，不要公开敏感内容。

## 提 Issue 时请附上

- 操作系统和版本；
- 使用的程序版本（例如 v1.0.1）和下载的文件名；
- 使用的分享链接（确认是公开视频再发）；
- 终端完整输出（尤其是错误信息）；
- 如果开启了 `DEBUG=1`，`debug_page.html` 里与视频地址相关的片段（注意去除敏感信息）。

## 相关文档

- [链接格式说明](LINK_FORMATS.md)
- [多清晰度说明](MULTI_QUALITY.md)
- [无水印下载说明](NO_WATERMARK.md)
- [返回 README](README.md)
