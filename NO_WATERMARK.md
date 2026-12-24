# 无水印下载说明

## 一句话说明

程序**不会重新编码、裁剪或涂抹视频**，它做的是：尽量选用抖音页面返回的无水印播放地址，
并对 URL 做规范化处理（把带水印的播放路径改成无水印播放路径）。

因此，能否真的拿到无水印文件取决于抖音页面当时返回的数据，程序只能提高拿到无水印版本的概率，
不能 100% 保证。

## 程序做了哪些事

核心逻辑在 `src/main.rs` 的 `remove_watermark_from_url()`：

```rust
if clean_url.contains("/playwm/") {
    clean_url = clean_url.replace("/playwm/", "/play/");
}

if clean_url.contains("watermark=1") {
    clean_url = clean_url.replace("watermark=1", "watermark=0");
}
```

在下载之前，程序还会先把从页面里拿到的地址做一次清理：

- 把 JSON 中的转义 `\/` 还原成 `/`
- 把 `\uXXXX` 形式的 Unicode 转义还原成字符

然后再应用上面的两处 URL 替换。

### 1. 多清晰度解析路径（主要的路径）

页面里能解析出 `bit_rate` 数组时（绝大多数情况），程序会：

1. 在数组的每个 `play_addr` 对象里取 `url_list` 的第一个地址；
2. 对地址执行 `remove_watermark_from_url()` 的转换；
3. 用转换后的地址下载。

按 `quality_type` 显示的清晰度名称见 [多清晰度说明](MULTI_QUALITY.md)。

### 2. 标准兜底路径（没有解析到 `bit_rate` 时）

如果页面里没有可用的 `bit_rate`，程序会按下面的**优先级**从页面 HTML 里尝试提取地址：

| 优先级 | 字段 | 说明 |
| --- | --- | --- |
| 1 | `download_addr` | 通常是抖音返回的无水印下载地址 |
| 2 | `play_addr` | 常规播放地址 |
| 3 | `playAddr` | 另一种写法的播放地址 |
| 4 | `playApi` | 播放接口地址 |
| 5 | `video_url` | 通用视频地址字段 |

每条提取出来的地址同样会经过上面的转义还原和 URL 转换。
终端会打印类似 `[成功] 使用方法: download_addr` 的提示，表示命中了哪一种字段。

> 注意：只有在走兜底路径时才会优先尝试 `download_addr`；如果能解析出 `bit_rate`，
> 程序使用的是各清晰度 `play_addr` 的地址并做 URL 转换。

## 如果下载下来的视频还有水印

可以先按下面的顺序排查：

1. **确认看的是下载后的文件**：水印可能是抖音客户端预览里的，不一定写进了文件。
2. **换一个清晰度试试**：不同清晰度的地址可能来自页面的不同字段。
3. **重新复制分享链接后再试**：链接过期或页面内容变化，解析到的地址也可能不同。
4. **开启调试模式**：运行前设置环境变量 `DEBUG=1`，程序会把解析到的页面 HTML 保存为
   当前目录下的 `debug_page.html`，可以在里面搜索 `download_addr`、`play_addr`、`bit_rate`，
   看看是否有可用的无水印地址。

   ```bash
   # macOS / Linux
   DEBUG=1 ./douyin_downloader-macos-arm64
   ```

   ```cmd
   :: Windows cmd
   set DEBUG=1
   douyin_downloader-windows-x64.exe
   ```

5. **更新到最新版本**：抖音页面结构可能变化，新版本可能已经适配。

如果以上都试过仍然有水印，欢迎带上**视频分享链接、选择的清晰度、程序版本和终端输出**提 Issue。

## 程序不会做的事

- 不会用 ffmpeg 重新封装或转码视频；
- 不会裁剪画面、打码或算法去水印；
- 不会处理已经烧录在画面像素里的水印。

所以如果抖音返回的本身就是带水印的视频，仅靠替换 URL 是去不掉的。

## 相关文档

- [多清晰度说明](MULTI_QUALITY.md)
- [链接格式说明](LINK_FORMATS.md)
- [故障排除文档](TROUBLESHOOTING.md)
- [返回 README](README.md)
