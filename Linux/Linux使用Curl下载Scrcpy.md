---
标题: 使用 curl 命令下载 scrcpy
创建时间: 2026-03-02
修改时间: 2026-12-06
标签:
  - curl
  - scrcpy
---

使用 curl 命令下载 scrcpy
---

### 使用 curl

```bash
# 方法1：直接指定完整路径（推荐，明确文件名）
curl -L -o ~/Programs/scrcpy.tar.gz https://github.com/Genymobile/scrcpy/releases/download/v3.3.4/scrcpy-linux-x86_64-v3.3.4.tar.gz

# 方法2：使用 --output-dir 和 -O（需确保目录存在，且自动使用远程文件名）
curl -L --output-dir ~/Programs -O https://github.com/Genymobile/scrcpy/releases/download/v3.3.4/scrcpy-linux-x86_64-v3.3.4.tar.gz
```
> [!TIP] 提示
> 
> - `-o <file>`：将输出保存到指定文件（与 wget 的 `-O` 类似）。
> - `-O`：使用 URL 末尾的文件名作为本地文件名（需要 URL 指向明确文件名）。
> - `-L`：跟随重定向（GitHub 的下载链接通常有重定向，必须加 `-L`）。
> - `--output-dir <dir>`：指定输出目录（curl 7.73.0+ 支持），常与 `-O` 搭配。

> [!NOTE] 注意
> 
> - `-L` 必须加，否则可能只下载一个重定向页面。
> - 如果目录不存在，curl 也会报错。请先创建目录：`mkdir -p /home/zonglin/Programs`。

### 解压和使用 scrcpy

下载的 `.tar.gz` 文件需要解压：

```bash
tar -xzf scrcpy-linux-x86_64-v3.3.4.tar.gz -C ~/Programs/
```