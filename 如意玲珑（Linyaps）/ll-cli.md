```bash
$ ll-cli -h
如意玲珑 CLI

一个用于运行应用程序和管理应用程序和运行时的命令行工具


用法: ll-cli [选项] [子命令]


OPTIONS:
  -h,     --help              打印帮助信息并退出
          --help-all          展开所有帮助
          --version           显示版本
          --json              使用json格式输出结果
  -v,     --verbose [0]       显示调试信息；重复该参数可启用调用栈回溯
          --no-progress       不输出进度信息

管理正在运行的应用程序:
  run                         运行应用程序
  ps                          列出正在运行的应用程序
  enter                       进入应用程序正在运行的命名空间
  kill                        停止运行的应用程序
  prune                       移除未使用的最小系统或运行时

管理已安装的应用程序和运行时:
  install                     安装应用程序或运行时
  uninstall                   卸载应用程序或运行时
  upgrade                     升级应用程序或运行时
  list                        列出已安装的 应用, base或runtime
  analyze                     分析已安装的应用程序
  info                        显示已安装的应用程序或运行时的信息
  content                     显示已安装应用导出的文件

查找应用程序和运行时:
  search
                              从远程仓库中搜索包含指定关键词的应用程序/运行时

管理仓库:
  repo                        显示或修改当前使用的仓库信息

如果在使用过程中遇到任何问题，

您可以通过此项目向如意玲珑项目团队报告错误：https://github.com/OpenAtom-Linyaps/linyaps/issues
```

### 🔍 第一步：查找运行中的容器实例

首先，确保目标应用（如 DeepSeek）正在运行。然后打开终端，执行：

```bash
ll-cli ps
```

这个命令会列出所有正在运行的玲珑应用，输出类似：

```bash
App                                            ContainerID      Pid
main:com.deepseek.uos/版本/x86_64              c3b5ce363172     539537
```

你需要记下 **`App` 列**的完整名称（例如 `main:com.deepseek.uos/版本/x86_64`），
这就是进入容器所需的**实例 ID**。

### 🚪 第二步：进入容器

获取实例 ID 后，使用 `ll-cli enter` 命令进入。根据你的玲珑版本，命令略有不同：

**新版（推荐，适用于 1.14.x 及以上）**：

```bash
ll-cli enter <实例ID> /bin/bash
```

将 `<实例ID>` 替换为第一步中查到的名称，例如：

```bash
ll-cli enter main:com.deepseek.uos/版本/x86_64 /bin/bash
```

- **退出容器**：在容器内输入 `exit` 即可返回宿主机终端。

### 示例

```bash
ll-cli kill com.deepseek.uos # 停止运行的deepseek程序
```