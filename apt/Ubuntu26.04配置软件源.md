---
标题: Ubuntu26.04配置软件源
创建时间: 2026-02-18
修改时间: 2026-12-20
标签:
  - Ubuntu 26.04
---

Ubuntu26.04配置软件源
---


```bash
$ cat /etc/apt/sources.list.d/ubuntu.sources
Types: deb
URIs: http://mirrors.aliyun.com/ubuntu/
Suites: resolute resolute-updates resolute-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: http://security.ubuntu.com/ubuntu/
Suites: resolute-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
zonglin@huawei-crem-wxx9:/etc/apt/sources.list.d$
```