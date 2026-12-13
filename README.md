# MingHub 懒猫微服版

[使用说明](https://github.com/ca-x/minghub) · [下载安装包](https://github.com/lazycat-contrib/minghub-lzcapp/releases/latest)

在微服上安装后，用 `admin` 和安装时设置的密码登录。每位微服用户首次登录成功后，懒猫会按用户保存登录信息，下次打开自动填充。请使用独立的微服账号。MingHub 支持添加只读成员和运维成员。

安装时填写客户端能访问的 IPv4 或域名。为微服配置 TCP 22020 入站，用于设备心跳和配置下发。启用私有中继时，同步开放 TCP 和 UDP 11010 至 11013，每个网络使用一个端口号。跨公网连接还需在路由器将这些端口转发到微服的同名端口。管理页通过微服访问，无需公网映射 8080。

![网络拓扑](screenshots/desktop-topology.png)

此仓库跟踪 `ghcr.io/ca-x/minghub` 的正式版本，使用 LazyCat 镜像仓库交付。数据保存到 `/lzcapp/var`。升级前请备份。
