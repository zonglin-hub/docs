---
标题: Snipaste 创建一个专用的 AppArmor 配置文件
创建时间: 2026-12-06
修改时间: 2026-12-06
标签:
  - Ubuntu26.04
  - Snipaste
  - AppArmor
---

为 Snipaste 创建一个专用的 AppArmor 配置文件
---

为 Snipaste 创建一个专用的 AppArmor 配置文件，确实比直接使用 `--no-sandbox` 要繁
琐一些，但这是在不牺牲安全性的前提下让它正常运行的推荐做法。下面是具体的操作步
骤。

### 📝 第一步：创建 AppArmor 配置文件

你需要为 Snipaste 的 AppImage 文件创建一个配置文件，核心是授予它使用
`userns`（用户命名空间）的权限。

1.  **确定 Snipaste.AppImage 的精确路径**首先，确认你存放 Snipaste AppImage 的完
    整路径。根据你的笔记，路径是：
    ```
    /home/zonglin/AppImage/Snipaste-2.11-x86_64.AppImage
    ```

2.  **创建并编辑配置文件**使用 `sudo` 权限创建一个新的配置文件。文件名可以自定
    义，但建议使用清晰的命名，例如 `snipaste`。
    ```bash
    sudo nano /etc/apparmor.d/snipaste
    ```

3.  **粘贴配置内容**将以下内容粘贴到文件中。这个配置的核心是 `userns,` 规则，它
    专门允许该程序使用用户命名空间，从而启用 Chromium 的沙箱功能。

    ```bash
    # AppArmor profile for Snipaste AppImage
    # 允许使用用户命名空间，以启用 Chromium 沙箱
    abi <abi/4.0>,
    include <tunables/global>

    profile snipaste /home/zonglin/AppImage/Snipaste-2.11-x86_64.AppImage {
      userns,
      # 允许读取和执行自身，这是AppImage正常工作的基础
      /home/zonglin/AppImage/Snipaste-2.11-x86_64.AppImage mr,

      # 包含本地自定义配置（可选）
      include if exists <local/snipaste>
    }
    ```

    **配置解析：**
    *   `profile snipaste /path/to/AppImage`：定义了一个名为 `snipaste` 的配置文
        件，并将其绑定到你的 AppImage 文件路径上。
    *   `userns,`：**这是最关键的一行**，它授予了使用用户命名空间的权限，直接解
        决了 AppArmor 阻止 Electron 沙箱的问题。
    *   `... mr,`：授予对 AppImage 文件本身的**读取（r）** 和**内存映射执行
        （m）** 权限，这是程序运行所必需的。
    *   `include if exists <local/snipaste>`：一个可选项，方便未来进行本地覆盖，
        而不需要直接修改主配置文件。

### 🔄 第二步：加载并应用配置文件

保存文件后，需要让 AppArmor 重新加载策略，使新配置生效。

```bash
sudo apparmor_parser -r /etc/apparmor.d/snipaste
```
这条命令会解析并加载你刚刚创建的配置文件。如果没有错误输出，就表示加载成功。

### ✅ 第三步：验证与测试

现在，你可以**移除**启动命令中的 `--no-sandbox` 参数，然后尝试启动 Snipaste。

*   **修改桌面快捷方式**：编辑你之前创建的 `Snipaste.desktop` 文件，将 `Exec` 行
    里的 `--no-sandbox` 删除。
    ```ini
    Exec=/home/zonglin/AppImage/Snipaste-2.11-x86_64.AppImage
    ```
*   **直接运行测试**：
    ```bash
    /home/zonglin/AppImage/Snipaste-2.11-x86_64.AppImage
    ```
    如果 Snipaste 能正常启动，说明 AppArmor 配置文件已成功生效。

### 💡 补充说明与注意事项

*   **路径通配符**：如果你的 AppImage 文件名可能会变（例如版本号更新），可以在配
    置文件中使用通配符 `*`，例如：
    ```
    profile snipaste /home/zonglin/AppImage/Snipaste-*.AppImage {
    ```
    这样就不用每次更新版本后都去修改配置文件了。
*   **安全性**：这种方法**仅对**你指定的这个 AppImage 文件授予了额外的 `userns`
    权限，相比全局使用 `--no-sandbox`，它将安全风险控制在最小范围。它遵循了最小
    权限原则，远比直接禁用沙箱安全。
*   **查看拒绝日志**：如果启动仍然失败，可以使用 `sudo dmesg | grep DENIED` 命令
    查看 AppArmor 的拒绝日志，这有助于你进一步调试配置文件。