---
标题: 使用 ssfconv 转换 Fcitx5 可用的搜狗皮肤主题
创建时间: 2026-12-21
修改时间: 2026-12-21
标签:
  - fcitx5
  - ssfconv
  - Ubuntu 26.04
---


使用 ssfconv 转换 Fcitx5 可用的搜狗皮肤主题
---

### 一、ssfconv 简介

在 Linux（Debian/Ubuntu 系）上使用 fcitx5 输入法框架，希望将搜狗输入法的 `.ssf`
皮肤文件转换为 fcitx5 可用的主题，并启用。

涉及工具：`ssfconv`（输入法皮肤格式转换工具，Debian 仓库版本 `1.2.2-1.1`，由
RadND 维护）。

`ssfconv` 是一个**皮肤格式转换工具**，不是输入法本身。核心功能：

- 在搜狗 `.ssf` 皮肤、解包文件夹、fcitx 皮肤、fcitx5 主题之间相互转换。
- 让 Linux 用户也能用上搜狗风格的输入法外观。

开发语言 Python，GPL 协议，基于早期 `ssf2fcitx` 项目演进。

- **当前版本的帮助输出**：

    ```bash
    $ ssfconv -h
    usage: ssfconv [-h] {unpack,convert} ...
      {unpack,convert}
        unpack          Unpack skin
        convert         Convert skin file

    $ ssfconv unpack -h
    usage: ssfconv unpack [-h] [-t {ssf}] [-f] src [dest]
      src   Skin file
      dest  Output folder name, default is same as Skin file name

    $ ssfconv convert -h
    usage: ssfconv convert [-h] [-t {fcitx,fcitx5}] [-i] src
      src   Input folder
      -t, --type {fcitx,fcitx5}   Output skin type
      -i, --install               Install the convert result to it's default install location
    ```

    - `unpack` 的输入是 `.ssf` 文件，可选指定输出文件夹名。
    - `convert` 的输入是**解包后的文件夹**，且**只接受一个位置参数**，没有 `dest` 参
      数，输出名由输入文件夹名自动决定。
    - `convert` 默认输出 fcitx5 格式，`-t fcitx5` 可写可不写。
    - `-i` 可直接安装到默认主题目录。

- **路径说明**：

    - `~/.local/share/fcitx5/themes/` 存放**主题资源**（图片、`theme.conf` 等），主
      题文件夹放这里
    - `~/.config/fcitx5/` 存放**配置文件**，如 `conf/classicui.conf`（通过 `Theme=`
      指定启用哪个主题）

### 二、完整操作流程

1. 确认/安装 ssfconv

    ```bash
    apt list ssfconv          # 确认仓库中有 1.2.2-1.1
    sudo apt install ssfconv  # 如未安装则安装
    ```

2. 获取搜狗皮肤文件

    从[搜狗输入法官网](https://pinyin.sogou.com/skins/)下载到的皮肤文件格式为
    `.ssf`，该文件格式无法直接被 `Fcitx5` 使用，需要拆解成图片后做成文件夹丢到
    `/home/coldrain/.local/share/fcitx5/themes` 里。

3. 解包 .ssf 文件

    ```bash
    ssfconv unpack 极光黑夜.ssf
    ```

    执行后生成 `极光黑夜` 文件夹（内含解包资源）。

4. 转换为 fcitx5 主题

    ```bash
    ssfconv convert -t fcitx5 极光黑夜
    # 或带安装选项一步到位：
    ssfconv convert -t fcitx5 -i 极光黑夜
    ```

    `-i` 会把结果安装到 fcitx5 默认主题目录，省去手动复制。

5. 手动复制到主题目录（若未用 -i）

    ```bash
    mkdir -p ~/.local/share/fcitx5/themes/
    cp -r 极光黑夜 ~/.local/share/fcitx5/themes/
    ```

6. 启用主题

    **方式一：图形界面（推荐）**

    ```bash
    fcitx5-configtool
    ```

    路径：**“附加组件”标签页 → 找到“经典用户界面” → 点击配置按钮（齿轮/扳手）→ 主题
    下拉列表中选择 `极光黑夜`**。

    **方式二：手动写配置文件**

    `~/.config/fcitx5/conf/classicui.conf` 修改以下参数

    ```bash
    Theme=极光黑夜
    DarkTheme=极光黑夜
    ```

    然后重启 fcitx5：

    ```bash
    fcitx5 -r
    ```