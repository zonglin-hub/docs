---
标题: GNOME Display Manager 3
创建时间: 2026-12-13
修改时间: 2026-12-13
标签:
  - GNOME
  - GDM3
  - gdm-settings
  - dconf-editor
---

GNOME Display Manager 3
---


__GDM3 是 GNOME Display Manager 3__ 的缩写，中文通常称为“GNOME 显示管理器”。

### 🚪 它是登录流程的“总管家”

你可以把 GDM3 想象成一个专业的“前台接待员”：

-   __呈现登录屏幕__：在你开机后，由它负责显示那个你输入密码的图形化登录界面。
-   __验证身份并启动会话__：在你输入正确的用户名和密码后，GDM3 会验证你的身份，
    然后为你启动一个完整的 GNOME 桌面会话。
-   __选择桌面环境__：如果你的电脑安装了多个桌面环境（如 KDE、Xfce 等），GDM3 的
    登录界面会允许你在登录前选择要进入哪一个。

### 🔗 为什么“保留 GDM3”才能“继续登录 GNOME 桌面”？

这是你引述中那句话的核心逻辑。GDM3 是 GNOME 项目 __官方配套__ 的显示管理器。它在
设计之初就是为了和 GNOME 桌面环境完美协作，两者的视觉风格和底层集成度都是最高
的。

如果你将 GDM3 替换为其他显示管理器（如 LightDM），虽然 GNOME 桌面本身可能依然能
启动，但 __登录界面的外观和体验会发生变化__，甚至可能出现一些集成上的小问题。因
此，对于希望获得原生、完整 GNOME 桌面体验的 Ubuntu 用户来说，保留 GDM3 是最直接
的选择。

### GDM3 图形化配置工具

#### 🎯 方案一：首选工具：gdm-settings (专为 GDM3 打造)

`gdm-settings` 是一个专门为 GNOME 登录管理器（GDM）设计的图形化设置应用，旨在让
登录屏幕的自定义变得简单直观。

通过 Flatpak 安装原版 gdm-settings (最直接)

__安装命令：__

```bash
# 1. 确保已安装 Flatpak (如果尚未安装)
sudo apt install flatpak

# 2. 添加 Flathub 仓库
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# 3. 安装 GDM Settings
flatpak install flathub io.github.realmazharhussain.GdmSettings

# 4. 运行
flatpak run io.github.realmazharhussain.GdmSettings
```

> [!TIP]
>
> gdm-settings 在 Ubuntu 26.04 的官方软件源中确实缺失了，这主要是因为该项目的原
> 版维护目前处于暂停状态，尚未针对 Ubuntu 26.04 所搭载的 GNOME 50 环境进行适配。

#### 🔧 方案二：备选方案：dconf-editor (通用配置编辑器)

`dconf-editor` 是一个更底层的图形化工具，用于直接编辑 GNOME 的配置数据库
（dconf）。GDM3 的许多外观和行为设置都存储在这个数据库中，因此可以用它来精细调
整。

*   **如何使用**：安装后（`sudo apt install dconf-editor`），你可以导航到 `org
    -> gnome -> login-screen` 路径下，修改如 `logo`、`background` 等键值来定制登
    录界面。
*   **注意事项**：它并非 GDM3 专用，更像一个“高级设置”面板。操作时需要你对配置项
    的名称和路径有一定了解，适合喜欢深入自定义的用户。

#### 🔌 方案三：尝试 GDM Extension (在登录界面直接设置)

这是一个思路不同的替代品。**GDM Extension** 本身是一个 GNOME Shell 扩展，安装
后，你可以在**登录界面**的左上角找到一个菜单，直接通过它来配置背景、主题、字体
等。

它的一个显著优点是**支持 GNOME 42 到 50**，因此兼容 Ubuntu 26.04，并且社区反馈在
26.04 上运行良好。安装过程稍显手动，大致步骤如下：
1. 安装依赖：`sudo apt install git zip unzip`
2. 克隆源码：`git clone https://github.com/pratap-panabaka/gse-gdm-extension/`
3. 运行安装脚本：`cd gse-gdm-extension && sudo ./install.sh`

安装后注销，即可在登录界面进行设置。

#### ⚙️ 方案四：回归手动配置 (无需额外工具)

如果上述第三方工具让你感到不放心，Ubuntu 26.04 依然支持通过编辑配置文件来定制
GDM3。社区中已有用户验证了此方法的有效性。核心步骤是编辑
`/etc/gdm3/greeter.dconf-defaults` 文件，然后运行 `sudo
/usr/share/gdm/generate-config` 命令来应用更改。例如，要更换背景，可以在文件中添
加：
```ini
[com/ubuntu/login-screen]
background-picture-uri='file:///path/to/your/image.jpg'
background-size='cover'
```