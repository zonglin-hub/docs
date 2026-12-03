

参考

- <https://blog.csdn.net/MJOY791270505/article/details/126400205>
- <https://blog.csdn.net/m0_64697285/article/details/127318141>

## nvm 是什么?

*<u>node.js version management</u>*，顾名思义是一个 nodejs 的版本管理工具。为了
解决 node 各种版本存在不兼容现象，nvm 是让你在同一台机器上安装和切换不同版本的
node 的工具，通过它可以安装和切换不同版本的 nodejs。

## Windows 下载安装 nvm

可在点此在github上下载最新版本,本次下载安装的是windows版本。

nvm-github下载地址：<https://github.com/coreybutler/nvm-windows/releases>

__1. 选择下载__

- __nvm-setup.zip：__ 安装版，__推荐使用。__
- __nvm-noinstall.zip：__ 绿色免安装版，但使用时需进行配置环境变量。

双击nvm-setup.exe文件安装

__2. 安装注意事项__

安装路径最好不要出现__中文和空格__
配置淘宝源 ...\nvm\settings.txt 无法修改下面的权限问题统一解决方式

```text
root: D:\program\nvm
path: D:\program\nodejs
node_mirror: https://npm.taobao.org/mirrors/node/
npm_mirror: https://npm.taobao.org/mirrors/npm/
```

安装后无法正常下载使用 nodejs 软件安装后没有操作权限，赋予NVM可执行权限

---

