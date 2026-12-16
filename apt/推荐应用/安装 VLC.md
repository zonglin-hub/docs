---
标题: Ubuntu 安装 VLC 及优化
创建时间: 2024-04-13
修改时间: 2025-12-16
标签:
  - Ubuntu 24.04, 26.04
  - VLC
---

Ubuntu 安装 VLC 及优化
---

VLC 是一款自由、开源的跨平台多媒体播放器及框架，可播放大多数多媒体文件，以及
DVD、音频 CD、VCD 及各类流媒体协议。

### ⚙️ 必备解码器支持

若遇 MP4 无法播放（尤其是 H.265/HEVC 编码），安装解码包：

__方案一：针对性安装（推荐，更轻量）__

```bash
sudo apt install ffmpeg libx265-215 libavcodec-extra
```

> [!TIP]
> 
> - __ffmpeg__：核心多媒体处理工具
> - __libx265-215__：H.265/HEVC 编码库，注意 __Ubuntu 26.04__ 包名已从
>     libx265-199 更新为 libx265-215
> - __libavcodec-extra__：额外的编解码器库（26.04 中 libavcodec-extra 依赖于更新
>     的 FFmpeg 8.x 库）

这些包组合在一起提供了一个完整的多媒体处理环境，支持现代视频格式的编解码和转换。

__方案二：完整多媒体支持包__

```bash
sudo apt install ubuntu-restricted-extras  # Ubuntu 开箱即用媒体增强包
```
> 注：安装过程中需手动接受 [EULA 协
> 议](https://www.minecraft.net/zh-hans/eula)（按 Tab 键选中 "Yes" 回车）。


### 🎥 VLC 媒体播放器
   
-  __特点__：开源全能播放器，支持几乎所有视频格式（包括 MP4），无需额外解码器。
-  __安装命令__：

    ```bash
    sudo apt update # 更新系统软件包
    sudo apt install vlc # 安装 VLC
    ```

-  __优势__：硬件加速、字幕同步、流媒体播放、视频滤镜等高级功能。

---

安装后右键点击 MP4 文件，选择“用其他应用程序打开”即可关联到新安装的播放器。