---
标题: Ubuntu 26.04 上安装 LibreOffice
创建时间: 2024-12-16
修改时间: 2025-12-16
标签:
  - Ubuntu 26.04
  - LibreOffice
---

Ubuntu 26.04 上安装 LibreOffice
---

### 🚀 使用 APT 安装（推荐）

1. __更新软件包索引__：打开终端，运行以下命令以确保获取最新的软件信息。

   ```bash
   sudo apt update
   ```

2. __（可选）检查可用版本__：可以查看当前仓库提供的 LibreOffice 版本，确认来源是
   Ubuntu 的 `universe` 仓库。

   ```bash
   apt-cache policy libreoffice
   ```

3. __安装 LibreOffice 套件__：参数会自动确认安装，省去手动确认的步骤。

   ```bash
   sudo apt install libreoffice
   ```

   > 这条命令会安装完整的套件（Writer, Calc, Impress 等）以及与 GNOME 桌面环境的
   > 集成文件。

4. __（可选）安装中文语言包__：基础安装通常只包含英文界面。如果需要中文界面和拼
   写检查，请执行：

   ```bash
   sudo apt install libreoffice-l10n-zh-cn libreoffice-help-zh-cn -y
   ```

   > 你可以将 `zh-cn` 替换为其他需要的语言代码。