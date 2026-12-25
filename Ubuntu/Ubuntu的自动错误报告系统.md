---
标题: Ubuntu 的自动错误报告系统
创建时间: 2026-12-25
修改时间: 2026-12-25
标签:
  - Linux
  - Ubuntu 26.04
  - apport-autoreport
---

Ubuntu 的自动错误报告系统
---


```bash
$ systemctl status apport-autoreport.service

$ sudo systemctl reset-failed apport-autoreport.service # 重置服务状态
```

`apport-autoreport.service` 这个是 __Ubuntu 的自动错误报告系统__ 在处理之前积累
的崩溃文件时超时导致的

### 🔍 这个服务是做什么的？

它是 `Apport` 错误报告系统的一部分，专门负责 __自动将系统收集到的崩溃报告
（`/var/crash/*.crash` 文件）上传到 Ubuntu 的服务器__。你可以把它理解为系统后台的“错误自动提
交”工具。它的工作流程大致是：
1. __收集信息__：当程序崩溃时，Apport 会收集堆栈跟踪、核心转储、系统日志等诊断信
   息。
2. __自动上传__：`apport-autoreport.service` 被定时器或路径变化触发，调用
   `whoopsie-upload-all` 脚本，尝试将这些报告发送到 `whoopsie`（Ubuntu 的错误追
   踪服务）。

3. __📁 这些文件分别是什么__

   - `*.crash`（可移除）：崩溃报告本体，包含堆栈、内存转储等诊断信息。
   - `*.upload`（可移除）：标记“等待上传到 Ubuntu 服务器”。
   - `*.uploaded`（可移除）：标记“已经上传过”。
   - `kdump_lock`（保留）：kdump 工具用的锁文件，不是普通崩溃报告。

### 🛠️ 如何处理？

这个问题对日常使用影响不大。你可以根据自己的需求选择处理方式：

__方案一：清理崩溃文件（临时修复）__ 

最直接的方法是删除旧的崩溃报告，让服务下次能正常处理：

```bash
sudo rm -f /var/crash/*.crash /var/crash/*.upload /var/crash/*.uploaded
```
然后重启服务或等待下次触发。

__方案二：彻底禁用自动错误报告（推荐）__ 

如果你不需要将崩溃报告发送给 Ubuntu，可以彻底关闭这个服务，既能避免报错，也能减
少后台资源占用和潜在的隐私风险。

1.  __禁用 Apport 功能__：

    ```bash
    sudo sed -i 's/enabled=1/enabled=0/' /etc/default/apport
    ```

2.  __停止并屏蔽相关服务__（`mask` 可以防止服务被自动或手动启动）：

    ```bash
    sudo systemctl stop apport.service apport-autoreport.service whoopsie.service
    sudo systemctl mask apport.service apport-autoreport.service whoopsie.service
    ```

3.  __移除自动上报的触发文件__：

    ```bash
    sudo rm -f /etc/apport/autoreport
    ```

执行这些操作后，该服务将不再被触发，`systemctl status` 也就不会再显示失败了。如
果你之后需要重新开启，可以反向操作（`unmask` 并重新创建 `/etc/apport/autoreport`
文件），或者直接 `apt purge apport` 来彻底移除这个组件。