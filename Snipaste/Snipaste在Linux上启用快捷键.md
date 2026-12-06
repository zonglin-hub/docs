---
标题: Snipaste 在 Linux 上启用快捷键
创建时间: 2026-12-06
修改时间: 2026-12-06
标签:
  - Ubuntu26.04
  - Snipaste
  - Portal
---

Snipaste 在 Linux 上启用快捷键
---

手动点击能用但快捷键失效，这个情况在 Ubuntu 26.04 上很典型。根本原因通常在于
Ubuntu 默认使用的 **Wayland 显示服务器**，它出于安全考虑，**不允许一个应用
（Snipaste）监听来自其他应用的全局键盘输入**。因此，Snipaste 自己注册的快捷键在
Wayland 环境下基本是无效的。

不过有几种方法可以解决，你可以按顺序试试看。

### 🛠️ 方法一：通过系统自定义快捷键（推荐，最直接）

利用 GNOME 桌面环境本身来捕获按键，然后再去调用 Snipaste 的截图命令。这样快捷键
由系统层面接管，就能跨应用生效了。

1. 打开 **“设置”** → **“键盘”** → 查看并点击 **“自定义快捷键”**。
2. 点击 **“+”** 号新建一个快捷键。
3. 在“命令”一栏中，填入你的 Snipaste 可执行文件路径，后面加上 `snip` 参数。
   - 例如：`/opt/Snipaste/Snipaste.AppImage snip`（请根据你的实际安装路径调
     整）。
4. 在“快捷键”一栏，按下你习惯的键位（比如 `F1` 或 `Ctrl+Shift+A`）。
5. 保存后，这个新的系统级快捷键就能正常唤起 Snipaste 截图了。

### 📦 方法二：安装必要的 Portal 组件

如果方法一不奏效，或者你想从根本上提升 Wayland 兼容性，可以安装
`xdg-desktop-portal` 系列组件。这些是 Wayland 下实现截屏、录屏等功能的标准化桥
梁，很多现代应用都依赖它。

在终端中执行：
```bash
sudo apt update
sudo apt install xdg-desktop-portal xdg-desktop-portal-gnome xdg-desktop-portal-wlr
```

<details><summary>📋 三个包各自扮演什么角色？</summary>

- **`xdg-desktop-portal`：核心框架**

    它是**必须安装**的基础包。没有它，应用就无法以符合 Wayland 安全模型的方式，
    请求文件选择器、截屏、屏幕共享等通用功能。它负责接收请求，并决定交给哪个后端
    处理。

- **`xdg-desktop-portal-gnome`：为 GNOME 桌面服务的后端**

    你的 Ubuntu 26.04 默认使用 **GNOME 桌面环境**。这个包就是 GNOME 的“办事员”，
    它利用 GNOME Shell 和 GNOME 的服务来实际完成截图、弹出权限确认对话框等操作。

    在 GNOME + Wayland 的组合下，当 Snipaste 通过 Portal 请求截图时，最终是由
    `xdg-desktop-portal-gnome` 来弹出那个“是否允许截图”的系统对话框，并执行捕捉
    画面的动作。

- **`xdg-desktop-portal-wlr`：为 wlroots 系合成器服务的后端**

    这个包服务于 **wlroots** 系列 Wayland 合成器（如 Sway, Hyprland 等）。**在你
    的Ubuntu + GNOME 环境中，它通常不是必需的**。安装它更像是为了覆盖一种可能
    性，或者如果你之后切换到其他窗口管理器，它能派上用场。它的主要职责是为
    wlroots 环境提供截图和屏幕录制支持。

- 🔗 为什么这对你解决 Snipaste 快捷键问题有帮助？

    你之前的快捷键失效，根源是 Wayland 不允许 Snipaste 直接“窃听”全局键盘。而
    Portal提供了一条**合规的替代路径**：应用（Snipaste）通过 Portal 请求功
    能，Portal 再让系统（GNOME）来处理。

    安装 `xdg-desktop-portal` 和 `xdg-desktop-portal-gnome`，**本质上是确保这条
    “请求-审批-执行”的通道是完整可用的**。这样，即使 Snipaste 的全局快捷键本身不
    被Wayland 支持，你也可以通过**方法一（系统自定义快捷键）** 来触发它，届时
    Snipaste会通过 Portal 这条合规通道去申请截图权限，从而绕过 Wayland 对直接监
    听键盘的限制。

    `xdg-desktop-portal` 是服务总台，`-gnome` 是你当前桌面环境下的执行者，而
    `-wlr`是备用的另一套执行者。在 Ubuntu 上解决 Snipaste 的问题，关键是前两个包
    要正常工作。

</details>

<p>&nbsp;</p>

安装完成后，**注销并重新登录**，使配置生效，然后再试试 Snipaste 的快捷键。

另外，Snipaste 自身也提供了一个 `--enable-portal` 启动参数，可以尝试用它来启动程
序，以启用对 Portal 的支持：
```bash
/path/to/Snipaste.AppImage --enable-portal
```
