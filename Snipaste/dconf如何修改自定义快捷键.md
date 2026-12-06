---
标题: dconf 如何修改自定义快捷键
创建时间: 2026-12-06
修改时间: 2026-12-06
标签:
  - Ubuntu26.04
  - Snipaste
  - GNOME
---

dconf 如何修改自定义快捷键
---

你添加的快捷键，配置并没有保存在一个可以直接用文本编辑器修改的传统配置文件
里。Ubuntu 的 GNOME 桌面使用 **`dconf`** 这套系统来管理这类设置，数据是存储在二
进制数据库中的。

### 🎯 你的快捷键“藏”在哪儿？

你添加的自定义快捷键，核心配置路径是固定的：
**`/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/`**

在这个路径下，系统会为你添加的每个快捷键创建一个子目录（如 `custom0/`,
`custom1/`），每个子目录里都包含三个关键项：

- **`name`**：快捷键的名称。
- **`command`**：要执行的命令（也就是你的 Snipaste 路径）。
- **`binding`**：按键组合（如 `'<Ctrl><Alt>S'`）。

此外，这些快捷键的路径还必须被登记在**父级的一个激活列表**里，系统才会加载它们。
这个列表的查看和修改路径是：`/org/gnome/settings-daemon/plugins/media-keys/` 下
的 `custom-keybindings` 键。

### 🛠️ 如何“直接改”？

虽然不能直接编辑文件，但 GNOME 提供了两种官方的“直接修改”途径，非常适合备份或快
速调整。

#### 方法一：使用 `gsettings` 命令（适合终端操作）

`gsettings` 是命令行工具，可以直接读写 dconf 数据库。

**1. 查看当前所有自定义快捷键**

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

这会列出已激活的快捷键路径，例如
`['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']`。

**2. 修改某个快捷键的具体设置**假设你的 Snipaste 快捷键在 `custom0` 下，可以用以
下命令修改它的命令或按键：

```bash
# 修改命令（例如更新 Snipaste 的路径）
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command '/opt/Snipaste/Snipaste.AppImage snip'

# 修改按键绑定（格式要求严格，不能有空格）
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding '<Control><Shift>S'
```

**按键格式提醒**：修饰键必须用 `<Control>`、`<Alt>`、`<Shift>`、`<Super>` 的标准
写法，普通键用大写字母，且中间**不能有空格**，例如 `<Ctrl><Alt>T` 是无效的，必须
写成 `<Control><Alt>T`。

#### 方法二：使用 `dconf-editor` 图形化工具（适合可视化操作）

`dconf-editor` 能让你像编辑文件一样，在图形界面里浏览和修改整个 dconf 数据库。

1. **安装**：`sudo apt install dconf-editor`
2. **打开**：在终端输入 `dconf-editor` 启动。
3. **导航**：在搜索框或左侧树形菜单中，直接定位到路径：`org > gnome >
   settings-daemon > plugins > media-keys > custom-keybindings`。
4. **编辑**：点击进去就能看到 `custom0`、`custom1` 等条目，双击对应的
   `name`、`command`、`binding` 即可修改值。

### 💎 总结与建议

所以你没法像编辑 `~/.bashrc` 那样去编辑一个快捷键文件。这些设置是动态存储在dconf
数据库（用户级的数据库文件在 `~/.config/dconf/user`，但为二进制格式，**切勿手动
编辑**）中的。

如果你希望保留一份可读的备份，或者想批量管理，最推荐的方式是使用 `gsettings` 命
令。你可以用以下命令将所有自定义快捷键配置导出到一个文本文件里，方便未来查看或恢
复：

```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.media-keys custom-keybindings > my_shortcuts_backup.txt
```
