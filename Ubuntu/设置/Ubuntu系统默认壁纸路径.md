---
标题: Ubuntu 系统默认壁纸路径
创建时间: 2026-12-02
修改时间: 2026-12-02
标签:
  - Ubuntu
  - backgrounds
---

Ubuntu 系统默认壁纸路径
---

系统自带的壁纸通常存放在 __`/usr/share/backgrounds`__ 目录下。

### ⚙️ 相关配置文件路径

如果你希望自定义壁纸出现在系统的“背景”设置列表中供选择，而不仅仅是通过文件管理器
设置，需要关注以下路径：

- __`/usr/share/gnome-background-properties/`__：此目录下的 `.xml` 文件定义了哪
  些壁纸会显示在设置界面中。若想将自定义壁纸加入列表，可能需要编辑或创建这里的
  XML 文件，并将壁纸文件本身放到 `/usr/share/backgrounds/` 目录下。

### 💡 如何查看当前壁纸的确切路径

如果你想知道当前正在使用的壁纸具体存放在哪里，可以在终端中运行以下命令：

```bash
gsettings get org.gnome.desktop.background picture-uri
```

返回的结果会是一个 `file://` 开头的 URI，直接表明了当前壁纸文件的绝对路径。