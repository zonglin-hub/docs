---
标题: AMD Cezanne APU Overdrive 导致系统死机排查与修复全记录
创建时间: 2026-12-02
修改时间: 2026-12-02
标签:
  - Ubuntu
  - AMD Cezanne APU Overdrive
---

# AMD Cezanne APU Overdrive 导致系统死机排查与修复全记录

> **设备**：华为笔记本 / AMD Cezanne APU（Radeon Vega 核显）/ Ubuntu 26.04 LTS  
> **现象**：系统死机、GNOME Shell 多次崩溃、终端报 `Input/output error`  
> **根因**：`/etc/modprobe.d/99-amdgpu-overdrive.conf` 强制开启 AMD GPU Overdrive（超频）  
> **结论**：已关闭 Overdrive，`ppfeaturemask` 从 `0xfff7ffff` 变为默认 `0xfff7bfff`，系统恢复默认 GPU 状态。  
> **文档日期**：2026-12-02

---

## 目录

1. 问题现象
2. 关键日志与时间线
3. 硬盘 SMART 检查
4. 根本原因：Overdrive 被强制开启
5. LACT 服务损坏
6. 环境变量为什么不能替代关闭 Overdrive
7. 修复步骤
8. 验证结果
9. 关闭 Overdrive 的影响
10. 后续观察与备选排查
11. 一页速查命令清单
12. 关键结论

---

## 1. 问题现象

- 电脑死机，强制重启后终端操作报 `Input/output error`。
- 系统日志中反复出现：
  - `amdgpu: Overdrive is enabled, please disable it before reporting any bugs unrelated to overdrive.`
  - `lactd.service` 启动失败，Flatpak 路径不存在。
  - `gkr-pam: unable to locate daemon control file`
  - `gnome-software.service` 启动失败。
  - `ACPI Error`、`i2c i2c-1: Failed! (01)`。
- `smartctl` 显示硬盘健康状态 `PASSED`，但 `Unsafe Shutdowns: 543` 偏高。

---

## 2. 关键日志与时间线

### 2.1 时间线还原

| 时间 | 事件 | 说明 |
|---|---|---|
| 20:20:37 | `whoopsie` 发现 `/var/crash/_usr_bin_gnome-shell.1000.crash` | GNOME Shell 已崩溃过一次 |
| 20:36:25 | 内核重新初始化，完整重启 | 死机后强制重启 |
| 20:36:25 | `x86/amd: Previous system reset reason [0x00200800]: ACPI power state transition occurred` | 上次为非正常重启 |
| 20:36:25 | `i2c i2c-1: SMBus Timeout!` / `Failed reset at end of transaction (01)` | 硬件/EC 通信层报错 |
| 20:36:28 | `amdgpu: Overdrive is enabled...` | 重启后 Overdrive 仍开启 |
| 20:36:29 | `gnome-shell[3619]` 启动 | 第一次重启后正常 |
| 20:45:45 | `gnome-shell[11157]` 再次启动 | 20:36–20:45 之间 GNOME Shell 又崩溃/重启 |
| 20:45:46 | `gnome-software.service` 启动失败 | 第二次崩溃后的连带失败 |

**结论：系统在短时间内发生两次异常，GNOME Shell 两次崩溃，Overdrive 在两次启动中均处于开启状态。**

### 2.2 关键日志片段

```text
12月 02 20:20:37 huawei-crem-wxx9 whoopsie-upload-all[270519]: INFO:root:/var/crash/_usr_bin_gnome-shell.1000.crash already marked for upload, skipping
12月 02 20:20:37 huawei-crem-wxx9 systemd[1]: Started whoopsie.service - Service uploading crash reports to the Ubuntu Error Tracker.
```

```text
12月 02 20:36:25 huawei-crem-wxx9 kernel: x86/amd: Previous system reset reason [0x00200800]: ACPI power state transition occurred
12月 02 20:36:25 huawei-crem-wxx9 kernel: i2c i2c-1: SMBus Timeout!
12月 02 20:36:25 huawei-crem-wxx9 kernel: i2c i2c-1: Failed reset at end of transaction (01)
12月 02 20:36:25 huawei-crem-wxx9 kernel: EXT4-fs (nvme0n1p2): mounted filesystem a7939b01-6795-4eb7-bd74-4992cb47c165 ro with ordered data mode.
12月 02 20:36:25 huawei-crem-wxx9 kernel: EXT4-fs (nvme0n1p2): re-mounted a7939b01-6795-4eb7-bd74-4992cb47c165 r/w.
```

```text
12月 02 20:36:28 huawei-crem-wxx9 kernel: amdgpu: Overdrive is enabled, please disable it before reporting any bugs unrelated to overdrive.
12月 02 20:36:28 huawei-crem-wxx9 kernel: amdgpu 0000:03:00.0: initializing kernel modesetting (RENOIR 0x1002:0x1638 0x1EC9:0x3E2E 0xC6).
12月 02 20:36:28 huawei-crem-wxx9 kernel: amdgpu 0000:03:00.0: [drm] ATOM BIOS: 113-CEZANNE-018
12月 02 20:36:28 huawei-crem-wxx9 kernel: amdgpu 0000:03:00.0: VRAM: 512M 0x000000F400000000 - 0x000000F41FFFFFFF (512M used)
12月 02 20:36:28 huawei-crem-wxx9 kernel: amdgpu 0000:03:00.0: 7410M of GTT memory ready.
```

```text
12月 02 20:36:28 huawei-crem-wxx9 smartd[998]: Device: /dev/nvme0, NVMe error count increased from 192439 to 192440 (0 new, 1 ignored, 0 unknown)
```

```text
12月 02 20:36:29 huawei-crem-wxx9 gnome-shell[3619]: Added device '/dev/dri/card1' (amdgpu) using atomic mode setting.
12月 02 20:45:45 huawei-crem-wxx9 gnome-shell[11157]: Added device '/dev/dri/card1' (amdgpu) using atomic mode setting.
```

### 2.3 早期 LACT 与 GNOME Software 失败日志

```text
20:36:34 systemd: Failed to start lactd.service - GPU Control Daemon (via Flatpak).
20:36:34 (daemon.sh): lactd.service: Failed at step EXEC spawning
/var/lib/flatpak/app/io.github.ilya_zlobintsev.LACT/x86_64/stable/active/files/bin/daemon.sh:
No such file or directory
20:45:46 systemd: Failed to start gnome-software.service - GNOME Software.
20:45:44 gdm-session-wor: gkr-pam: unable to locate daemon control file
```

---

## 3. 硬盘 SMART 检查

硬盘型号：`SAMSUNG MZVLB512HBJQ-00000`（PM981a，512GB NVMe）

| 指标 | 值 | 解读 |
|---|---|---|
| `SMART overall-health` | `PASSED` | 硬盘自检通过 |
| `Percentage Used` | `3%` | 寿命消耗很低 |
| `Available Spare` | `100%` | 备用空间充足 |
| `Media and Data Integrity Errors` | `0` | **无介质级数据错误，基本排除闪存物理损坏** |
| `Unsafe Shutdowns` | `543` | 非正常断电次数偏高，与死机强制重启吻合 |
| `Error Information Log Entries` | `192,440` | 数量吓人，但错误类型为 `Invalid Field in Command`，**极大概率是三星固件与查询工具的统计噪音，不代表真实硬件故障** |
| `Temperature` | `35 Celsius` | 温度正常 |

关键日志：

```text
SMART overall-health self-assessment test result: PASSED
Critical Warning:                   0x00
Available Spare:                    100%
Percentage Used:                    3%
Media and Data Integrity Errors:    0
Unsafe Shutdowns:                   543
Error Information Log Entries:      192,440
Error Information (NVMe Log 0x01, 16 of 64 entries)
Num   ErrCount  SQId   CmdId  Status  PELoc          LBA  NSID    VS  Message
  0     192440     0  0x0008  0x4004      -            0     0     -  Invalid Field in Command
```

**结论：硬盘硬件健康，`Input/output error` 更可能来自频繁非正常关机导致的文件系统不一致。**  
根分区文件系统：`EXT4-fs (nvme0n1p2)`。

---

## 4. 根本原因：Overdrive 被强制开启

### 4.1 检查过程

```bash
cat /proc/cmdline | tr ' ' '\n' | grep amdgpu
# 无输出，说明不是通过 GRUB cmdline 开启

cat /sys/module/amdgpu/parameters/ppfeaturemask
# 输出：0xfff7ffff

grep -r "ppfeaturemask" /etc/modprobe.d/ /lib/modprobe.d/ 2>/dev/null
# 输出：
# /etc/modprobe.d/99-amdgpu-overdrive.conf:options amdgpu ppfeaturemask=0xFFF7FFFF
```

### 4.2 `0xFFF7FFFF` 的含义

- 关键位 `0x4000` 对应 `PP_OVERDRIVE_MASK`。
- 该位被置 `1`，表示**解锁 GPU 核心频率和电压调整权限**。
- AMD 驱动默认值通常为 `0xfff7bfff`，而 `0xFFF7FFFF` 显式启用了 Overdrive。

二进制对比：

```text
0xfff7ffff  = ... 1111 1111 1111 1111   # Overdrive 开启
0xfff7bfff  = ... 1011 1111 1111 1111   # Overdrive 关闭（默认）
                    ↑
              第 14 位 0x4000 从 1 变为 0
```

在 AMD Cezanne APU 平台上，不稳定的超频/降压参数是导致 GPU 挂起、GNOME Shell 崩
溃、系统死机的典型原因。此外，LACT 服务已损坏，可能使 GPU 处于“失控”的超频配置
下，进一步放大风险。

---

## 5. LACT 服务损坏

日志：

```text
lactd.service: Failed at step EXEC spawning
/var/lib/flatpak/app/io.github.ilya_zlobintsev.LACT/x86_64/stable/active/files/bin/daemon.sh:
No such file or directory
```

说明 Flatpak 版 LACT 守护进程路径失效，LACT 无法正常管理 GPU 参数。建议彻底卸载
损坏的 Flatpak 版 LACT，并清理残留配置。

---

## 6. 环境变量为什么不能替代关闭 Overdrive

曾使用的环境变量：

```bash
export AMD_DEBUG=noft,nodcc,nowc
export RADV_PERFTEST=aco,rt
export vblank_mode=0
export __GL_SYNC_TO_VBLANK=0
```

| 环境变量                                      | 作用层面                             | 能否解决死机 |
| ----------------------------------------- | -------------------------------- | ------ |
| `AMD_DEBUG=nodcc,nowc`                    | Mesa 用户空间调试选项，关闭颜色压缩/写入合并，可能降低性能 | **不能** |
| `RADV_PERFTEST=aco,rt`                    | Vulkan 着色器编译器/光追实验选项             | **不能** |
| `vblank_mode=0` / `__GL_SYNC_TO_VBLANK=0` | 禁用垂直同步                           | **不能** |

**核心区别：**
- **Overdrive** 是驱动底层硬件超频权限，是“病根”。
- **环境变量** 是用户空间渲染微调，只是“症状修饰”。
- 禁用这些环境变量**无法**达到关闭 Overdrive 的效果。

---

## 7. 修复步骤

### 第一步：关闭 Overdrive（最高优先级）

备份配置文件：

```bash
sudo mv /etc/modprobe.d/99-amdgpu-overdrive.conf /etc/modprobe.d/99-amdgpu-overdrive.conf.bak
```

更新 initramfs 并重启：

```bash
sudo update-initramfs -u
sudo reboot
```

> **说明：**
> - `mv` 把配置文件改名为 `.bak`，Linux 只读取 `/etc/modprobe.d/` 下以 `.conf` 结尾的文件，因此该配置不再生效。
> - `update-initramfs -u` 把新的 modprobe 配置重新打包进启动镜像，确保开机早期加载 `amdgpu` 时读到新配置。
> - `reboot` 让新配置在启动阶段生效。

### 第二步：清理损坏的 LACT

```bash
flatpak uninstall io.github.ilya_zlobintsev.LACT
```

检查残留配置：

```bash
ls -la /etc/lact/ 2>/dev/null
cat /etc/lact/config.yaml 2>/dev/null
```

如有配置文件，建议重命名备份而非直接删除：

```bash
sudo mv /etc/lact/config.yaml /etc/lact/config.yaml.bak
```

如果曾通过系统包安装过 LACT：

```bash
sudo systemctl disable --now lactd 2>/dev/null
sudo apt remove lact 2>/dev/null
```

未来如需重装，优先使用系统仓库版本（`sudo apt install lact`），重装后先不要加载任何自定义超频/降压配置。

### 第三步：修复文件系统（应对 `Input/output error`）

在**救援模式或 Live USB** 环境下，对根分区运行：

```bash
sudo fsck.ext4 -f /dev/nvme0n1p2
```

**不要在已挂载的根分区上直接运行 `fsck`。**

### 第四步：查看 GNOME Shell 崩溃报告（可选）

```bash
ls -lh /var/crash/
sudo apport-unpack /var/crash/_usr_bin_gnome-shell.1000.crash /tmp/gs-crash
ls /tmp/gs-crash
```

重点查看 `Stacktrace` 或 `CoreDump` 相关文件。如果栈回溯中出现 `amdgpu`、`drm`、`gpu` 相关函数，可进一步佐证 GPU 是元凶。

---

## 8. 验证结果

重启后执行：

```bash
cat /sys/module/amdgpu/parameters/ppfeaturemask
```

输出：

```text
0xfff7bfff
```

**结果解读：**

- 之前为 `0xfff7ffff`，Overdrive 开启。
- 现在为 `0xfff7bfff`，`PP_OVERDRIVE_MASK` 位已清零，**Overdrive 已成功关闭**。
- `0xfff7bfff` 是 AMD 驱动的标准默认值，GPU 回到官方设定的保守、稳定状态。

可进一步确认内核日志：

```bash
sudo dmesg | grep -i overdrive
```

如果不再出现 `Overdrive is enabled`，说明彻底生效。

---

## 9. 关闭 Overdrive 的影响

| 方面 | 影响 |
|---|---|
| **游戏性能** | 失去超频带来的额外帧率，部分游戏中可能下降约 30%；日常办公、网页、视频几乎无感知 |
| **温度与功耗** | 显著改善。电压回落，高负载下风扇噪音减小、机身发热降低，过热降频/死机风险下降 |
| **功能完整性** | 没有功能损失。Overdrive 只是超频权限开关，关闭只是回到 AMD 官方默认状态 |
| **稳定性** | 大幅提升，消除不稳定的 GPU 频率/电压配置 |

**总结：用一点峰值性能，换回日常稳定、凉爽和安静，对已经频繁死机的笔记本非常划算。**

---

## 10. 后续观察与备选排查

1. 关闭 Overdrive 后正常使用电脑，特别是播放视频、浏览网页等之前容易触发死机的场景。
2. 如果系统稳定，基本可确认问题根源是超频。
3. 如果仍有偶发死机，下一个排查重点是 **Cezanne APU + 较新内核的 amdgpu/ttm 潜在 Bug**，可关注内核更新或尝试较稳定内核版本。
4. 使用 `radeontop` 监控 GPU 状态时，注意 APU 的 GTT 内存使用率；GTT 耗尽也可能导致卡顿。

```bash
sudo apt install radeontop
sudo radeontop
```

常用日志排查命令：

```bash
journalctl --list-boots
journalctl -k --since "20:20" --until "20:50"
journalctl -b -1 -p err
grep -iE "amdgpu|GPU reset|ring.*timeout|timeout|MCE|EDAC|Out of memory|oom|thermal|I/O error|EXT4-fs error|nvme|panic|BUG:|Oops|Call Trace|drm" ~/crash-kernel.log
```

---

## 11. 一页速查命令清单

```bash
# 1. 关闭 Overdrive
sudo mv /etc/modprobe.d/99-amdgpu-overdrive.conf /etc/modprobe.d/99-amdgpu-overdrive.conf.bak
sudo update-initramfs -u
sudo reboot

# 2. 重启后验证
cat /sys/module/amdgpu/parameters/ppfeaturemask
# 确认输出为 0xfff7bfff，而不是 0xfff7ffff
sudo dmesg | grep -i overdrive

# 3. 卸载损坏的 LACT
flatpak uninstall io.github.ilya_zlobintsev.LACT
ls -la /etc/lact/ 2>/dev/null

# 4. 救援模式/Live USB 下修复文件系统
sudo fsck.ext4 -f /dev/nvme0n1p2

# 5. 可选：查看 GNOME Shell 崩溃栈
ls -lh /var/crash/
sudo apport-unpack /var/crash/_usr_bin_gnome-shell.1000.crash /tmp/gs-crash
ls /tmp/gs-crash
```

---

## 12. 关键结论

- **硬盘硬件健康**，SMART `PASSED`，介质错误为 0；`Input/output error` 更可能来自非正常关机后的文件系统不一致。
- **系统死机的首要嫌疑是 AMD Overdrive 超频**，由 `/etc/modprobe.d/99-amdgpu-overdrive.conf` 强制开启。
- **LACT 服务已损坏**，可能使超频状态失控，应彻底清理。
- **环境变量调整不能替代关闭 Overdrive**。
- **已成功关闭 Overdrive**：`ppfeaturemask` 从 `0xfff7ffff` 变为默认 `0xfff7bfff`。
- **修复顺序：关闭 Overdrive → 清理 LACT → fsck 根分区 → 观察稳定性 → 必要时排查内核/APU Bug。**

---

*建议收藏本页。后续如更换内核或重装系统，可优先检查 `ppfeaturemask` 与 `/etc/modprobe.d/` 下是否再次出现 Overdrive 配置。*