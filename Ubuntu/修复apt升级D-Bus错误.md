---
标题: apt upgrade 报 D-Bus 连接错误 + systemd degraded + logrotate 失败 处理记录
创建时间: 2026-12-12
修改时间: 2026-12-12
标签:
  - Linux
---

apt upgrade 报 D-Bus 连接错误 + systemd degraded + logrotate 失败 处理记录
---

### 问题现象

__执行 `apt upgrade` 更新时出现日志报错：__

```text
Failed to get properties: 传输端点尚未连接
Failed to connect to system scope bus via local transport: 连接被拒绝
```
```text
【检查 1】系统整体状态
目的：确认 systemd 是否 degraded
命令：systemctl is-system-running
输出：degraded
判读：系统存在失败单元，继续查 failed units
------------------------------------------------------------
【检查 2】失败服务单元
目的：定位 failed unit
命令：systemctl list-units --state=failed
输出：● logrotate.service loaded failed failed Rotate log files
判读：logrotate.service 失败，是重点排查对象
------------------------------------------------------------
【检查 3】D-Bus 进程
目的：确认系统 D-Bus 守护进程是否存在
命令：ps aux | grep @dbus
输出：message+  957 ... @dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
判读：D-Bus 系统进程存在；grep 自身进程忽略
------------------------------------------------------------
```

### 🛠️ 分步解决方案

请按顺序尝试以下方法，通常 __第一步或第二步__ 就能解决问题。

#### 方案一：启动 D-Bus 服务并完成未完成的配置

这是最直接的对症处理方法。

1.  __启动 D-Bus 服务__：
    ```bash
    sudo systemctl start dbus
    ```

2.  __修复未完成的 `apt` 操作__：
    ```bash
    sudo dpkg --configure -a
    sudo apt-get -f install
    ```
    - `--configure -a` 会尝试配置所有已解包但未配置的软件包，
    - `-f install` (fix-broken) 会修复损坏的依赖关系。

#### 方案二：检查 `systemd` 状态并考虑重启

1.  __检查 systemd 是否“运行中”__：
    ```bash
    systemctl is-system-running
    ```
    - 如果输出 `running`，说明 systemd 本身工作正常，可以继续尝试方案一的命令。
    - 如果输出 `degraded`、`maintenance` 或其他错误，或命令本身也报 D-Bus 错
      误。
      
2.  __重启系统__：是最有效的选择。`systemd` 会在启动时重新初始化所有服务和通
      信总线。

命令速查清单
---

```bash
# 1. 查看 D-Bus 进程
ps aux | grep @dbus

# 2. 验证 D-Bus 系统总线
ls -l /run/dbus/system_bus_socket
busctl --system list | head

# 3. 查看 systemd 整体状态和失败单元
systemctl is-system-running
systemctl --failed
systemctl list-units --state=failed

# 4. 如 D-Bus 未就绪，尝试启动和重载
sudo systemctl start dbus
sudo systemctl daemon-reexec

# 5. 修复 apt 中断事务
sudo dpkg --configure -a
sudo apt-get -f install
sudo apt upgrade

# 6. 查看 logrotate 失败原因
systemctl status logrotate.service -l --no-pager
journalctl -u logrotate.service -b --no-pager
sudo logrotate -d /etc/logrotate.conf 2>&1 | grep -iE "error|skipping"

# 7. 修复 logrotate 后重置并启动
sudo systemctl reset-failed logrotate.service
sudo systemctl start logrotate.service
systemctl status logrotate.service --no-pager

# 8. 最终验证
systemctl is-system-running
systemctl --failed
busctl --system list | head
```