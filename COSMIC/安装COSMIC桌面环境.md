---
标题: 如何在 Ubuntu 24.04 LTS 上安装 COSMIC 桌面环境
创建时间: 2026-12-13
修改时间: 2026-12-13
标签:
  - COSMIC
  - Ubuntu 24.04
---

![COSMIC 桌面](./imgs/cosmic-desktop-1.jpg)

如何在 Ubuntu 24.04 LTS 上安装 COSMIC 桌面环境
---

对  Linux 玩家来说，System76 这个名字想必不会太陌生。这家专注 Linux 硬件的厂商，
开发了一款基于 Rust 的开源桌面环境——COSMIC。它凭借现代化的架构和极高的可配置性，
被业界寄予厚望，有望成为 GNOME 等老牌桌面的有力挑战者。

2025 年 12 月，COSMIC 迎来了首个稳定版本，并已成为 Pop!_OS 24.04 LTS 的默认桌
面。凭借「新和快」这 2 大特性，它迅速成为了社区关注的焦点。

### 风险提示

现在，借助由 __社区开发者 hepp3n 维护的非官方 PPA__，我们就能直接在 Ubuntu 上抢
先体验 COSMIC 桌面。

为了满足 COSMIC 底层代码库的运行需求，安装过程可能会升级以下关键系统组件：

- Mesa 图形驱动
- Wayland 和 Xwayland
- llvm-toolchain-20
- Rust 编译器

由于这是非官方 PPA，安装风险自负。建议只在虚拟机中体验，别上主力环境。

### 安装步骤

1. 打开「终端」，运行以下命令添加 PPA：

    ```bash
    sudo add-apt-repository ppa:hepp3n/cosmic-epoch
    ```

2. 添加 PPA 后，系统通常会自动刷新 __软件包缓存列表__，但还是建议手动运行一遍：

    ```bash
    sudo apt update
    ```

3. 安装 COSMIC 桌面会话：

   - 对于标准的 Ubuntu 24.04 LTS，即默认使用 GNOME 的版本，请运行：

       ```bash
       sudo apt install cosmic-session # 或者 sudo apt install cosmic-desktop --install-recommends
       ```

   - 如果你使用的是 Ubuntu Server 24.04 LTS、某个官方风味版（flavour），或者是像
      Linux Mint 这样的下游衍生版，建议运行以下命令（跳过 GNOME 相关依赖）：

       ```bash
       sudo apt install cosmic-session --no-install-recommends
       ```

    > [!TIP] 📦 先理解依赖关系：Depends 与 Recommends
    >
    > - `Depends`（强依赖）：软件运行所必需的包。无论使用哪个参数，`apt` 都一定
    >    会安装它们。
    > - `Recommends`（推荐依赖）：强烈建议安装的包。缺少它们，软件的核心功能通常
    >    不受影响，但大部分附加功能或完整体验可能会缺失。
    > - `Suggests`（建议依赖）：重要性更低的附加包，通常默认不安装。

4. 「显示管理器」建议保留 Ubuntu 自带的 GDM3 登录屏幕，以便继续登录 GNOME 桌面。

   - 选择 GDM3
   - 在安装过程中，系统会要求选择默认的显示管理器。选择“cosmic-greeter”（按Tab键
     选择确定），登录界面将变为cosmic风格。

5. 等所有 COSMIC 软件包安装完毕后，注销当前账户。点击登录界面右下角的「齿轮图
   标」，选择「COSMIC」会话，然后重新登录。

   - 登录时选择 COSMIC 会话


卸载 COSMIC 桌面
---

要彻底回滚到原生 Ubuntu，我们需要使用 `ppa-purge` 命令行工具来移除 PPA，并将系统
软件包「降级」回 Ubuntu 的 `noble` 官方仓库版本。

1. 在「终端」运行以下命令安装 PPA Purge：

    ```bash
    sudo apt install ppa-purge # 安装 PPA Purge
    sudo ppa-purge ppa:hepp3n/cosmic-epoch # 清除 COSMIC PPA
    ```

COSMIC桌面软件包依赖
---

```bash
cosmic-app-library       # 应用库：浏览和管理已安装应用
cosmic-applets           # 面板小程序：时钟、系统托盘等小工具
cosmic-bg                # 背景服务：设置桌面壁纸
cosmic-comp              # Wayland 合成器：窗口管理与图形渲染核心
cosmic-desktop           # 元包：依赖全套 COSMIC 桌面组件和应用
cosmic-edit              # 文本编辑器
cosmic-files             # 文件管理器
cosmic-greeter           # 登录界面：开机登录屏幕
cosmic-greeter-daemon    # 登录界面守护进程：为 greeter 提供后台支持
cosmic-icons             # COSMIC 图标主题
cosmic-idle              # 空闲守护进程：检测空闲以触发锁屏/休眠
cosmic-launcher          # 应用启动器：快速搜索和启动应用
cosmic-notifications     # 通知守护进程：管理系统通知
cosmic-osd               # 屏幕浮层服务：音量、亮度等 OSD 提示
cosmic-panel             # 桌面面板：类似任务栏，承载小程序和启动器
cosmic-player            # 媒体播放器
cosmic-randr             # 显示配置工具：分辨率、刷新率等
cosmic-screenshot        # 截图工具：屏幕捕获
cosmic-session           # 会话管理器：启动和协调 COSMIC 桌面
cosmic-settings          # 系统设置图形界面
cosmic-settings-daemon   # 设置守护进程：后台管理系统配置
cosmic-store             # 应用商店：浏览和安装软件
cosmic-term              # 终端模拟器
cosmic-wallpapers        # COSMIC 默认壁纸包
cosmic-workspaces        # 工作区/虚拟桌面功能
pop-icon-theme           # Pop!_OS 图标主题：为部分应用提供图标
pop-launcher             # 启动器后端：为 cosmic-launcher 提供搜索和启动逻辑
xdg-desktop-portal-cosmic # XDG 桌面门户 COSMIC 后端：沙盒应用与桌面交互
```
