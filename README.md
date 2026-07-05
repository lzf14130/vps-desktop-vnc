# 搬瓦工搭建桌面教程：VPS 怎么装图形界面？VNC 怎么连？Ubuntu 和 CentOS 完整步骤，新手也能跟着做完

有朋友问我，搬瓦工 VPS 能不能用"桌面"那种方式操作，不想每次都敲命令行。答案是可以的——装一套图形界面 + VNC 服务，本地用 VNC Viewer 连上去，跟用远程桌面差不多。

搬瓦工搭建桌面这件事我自己做过，踩了一些小坑，这篇就把整个流程写清楚。你跟着做，从零到能用桌面大概一个小时。

---

## 搬瓦工 VPS 搭建桌面是什么意思？

简单说，搬瓦工卖的 VPS 默认只有命令行（SSH），没有图形界面。搭建桌面就是在上面装两样东西：

1. **桌面环境**（比如 GNOME 或 XFCE）——图形界面本体
2. **VNC 服务器**——把这个图形界面通过网络传到你本地

本地再装个 VNC Viewer 客户端，输入 IP+端口，就能看到一个远程的"桌面"，鼠标键盘都能用。

这个方案对搬瓦工来说是完全合规的——官方教程里就有 Ubuntu 和 CentOS 的 VNC 安装指南。

👉 [点击查看搬瓦工官网套餐，选一台适合跑桌面的 VPS](https://bit.ly/BanWaGon)

---

## 先确认一件事：内存够不够

跑图形桌面比纯命令行耗资源。GNOME 之类的完整桌面环境，开起来内存占用轻松超过 500MB，加上系统本身，1GB 内存勉强够用，最好有 2GB 以上。

XFCE 轻量一点，512MB 内存也能凑合，但用起来会明显感觉到响应慢。

**我的建议**：如果你主要是用桌面跑浏览器或者挂脚本，选 1GB 内存的套餐起步。如果要同时跑多个窗口应用，2GB 更稳。

---

## 搬瓦工在售套餐参考

| 套餐类型 | 内存 | 硬盘 | 月流量 | 带宽 | 价格 | 购买 |
|---|---|---|---|---|---|---|
| KVM 入门套餐 | 1GB | 20GB SSD | 1TB | 1Gbps | $49.99/年 | [ 选择此套餐](https://bandwagonhost.com/aff.php?aff=80238&pid=57) |
| CN2 GIA-E 套餐（小） | 2GB | 40GB SSD | 1TB | 2.5Gbps | $169.99/年 | [ 选择此套餐](https://bandwagonhost.com/aff.php?aff=80238&pid=87) |
| CN2 GIA-E 套餐（大） | 4GB | 80GB SSD | 2TB | 2.5Gbps | $299.99/年 | [ 选择此套餐](https://bandwagonhost.com/aff.php?aff=80238&pid=88) |
| 香港 CN2 GIA（500GB流量版） | 2GB | 40GB SSD | 500GB | 1Gbps | $89.99/月 | [ 选择此套餐](https://bandwagonhost.com/aff.php?aff=80238&pid=104) |
| 香港 CN2 GIA（1TB流量版） | 4GB | 80GB SSD | 1TB | 1Gbps | $155.99/月 | [ 选择此套餐](https://bandwagonhost.com/aff.php?aff=80238&pid=105) |

**搭建桌面用途：KVM 入门套餐就够了**，$49.99 年付，算下来一天一块钱不到，拿来折腾完全划算。

购买时可以填官方优惠码 **BWHCGLUKKB**，全场 6.77% 折扣，而且续费也有效，不是只有首次。

---

## Ubuntu 系统搭建桌面 + VNC 教程

这是目前最推荐的方案，搬瓦工官方文档也是以 Ubuntu 为主。

### 第一步：连上服务器

通过 SSH 登录你的搬瓦工 VPS。用户名是 `root`，密码在购买完成后发到你邮箱，也可以在 KiwiVM 控制面板查看。

Windows 用户可以用 PuTTY 或者 XShell；Mac 直接开终端，敲：

bash
ssh root@你的IP地址 -p 你的端口号


端口号在 KiwiVM 面板的 "SSH Port" 那里能找到，不是默认的 22。

### 第二步：更新系统，安装桌面环境

bash
apt-get update
apt install gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal ubuntu-desktop


这个命令会装一套 GNOME 桌面的核心组件。安装过程比较慢，内容多，耐心等。

### 第三步：安装 VNC 服务

**Ubuntu 20.04/22.04 用这个**：

bash
apt-get install tightvncserver


**Ubuntu 18.04 用这个**：

bash
apt-get install vnc4server


### 第四步：启动 VNC，设置密码

bash
vncserver


第一次运行会让你设置 VNC 密码，这个密码是本地 VNC Viewer 连接时用的，不是 SSH 的 root 密码，单独设一个。

启动成功后，终端会显示类似 `New 'X' desktop is 你的IP:1` 这样的信息，`:1` 就是桌面编号。

### 第五步：配置桌面启动文件

bash
vi ~/.vnc/xstartup


进入编辑后，按 `i` 进入编辑模式，把里面的内容**全部替换**成下面这段：

bash
#!/bin/sh
export XKL_XMODMAP_DISABLE=1
export XDG_CURRENT_DESKTOP="GNOME-Flashback:GNOME"
export XDG_MENU_PREFIX="gnome-flashback-"
gnome-session --session=gnome-flashback-metacity --disable-acceleration-check &


按 `Esc`，然后输入 `:wq` 保存退出。

### 第六步：重启 VNC 服务，指定分辨率

bash
vncserver -kill :1
vncserver -geometry 1920x1080 :1


先杀掉刚才的进程，再用指定分辨率重新启动。分辨率可以按你自己的屏幕改。

### 第七步：本地连接

去 VNC Viewer 官网下载客户端，安装好之后打开，在地址栏输入：


你的VPS IP地址:1


注意后面的 `:1` 对应的是 5901 端口。第一次连会提示不加密，点继续，输入你刚才设的 VNC 密码，就能进桌面了。

进去之后是 GNOME Flashback 的界面，可以开终端、装软件，跟正常桌面差不多用法。

---

## CentOS 系统搭建桌面 + VNC 教程

CentOS 的流程基本一致，命令不同。

### 安装图形界面

bash
yum groupinstall "GNOME Desktop" "Graphical Administration Tools" -y


装完后设置默认进图形界面：

bash
systemctl set-default graphical.target


### 安装 VNC 服务

bash
yum install tigervnc-server -y


TigerVNC 是 CentOS 上比较稳定的选择。

### 启动并设置

bash
vncserver


同样会让你设密码，设完就能用了。配置 xstartup 文件时，内容里最后一行改成：

bash
startxfce4 &


或者：

bash
gnome-session &


看你装的是哪个桌面环境。

---

## 想用更轻量的方案？试试 XFCE

GNOME 吃内存比较狠，如果你的套餐内存不多，或者不需要那么完整的桌面体验，XFCE 是个更省资源的选择。

Ubuntu 上装 XFCE：

bash
apt install xfce4 xfce4-goodies


装完后，`xstartup` 文件最后一行改成：

bash
startxfce4 &


重启 VNC 后，桌面就是 XFCE 的风格了——界面简洁，操作基本跟 Windows 有点像，挺好上手的。

用下来感觉，XFCE 在 1GB 内存的机器上比 GNOME 流畅不少，如果只是偶尔图形化管理一下文件或者看个页面，XFCE 够用。

---

## 连不上桌面？几个常见问题

**问题一：VNC Viewer 连接超时**

大概率是防火墙的问题。VNC 默认用 5901 端口（对应 `:1`），搬瓦工的 VPS 一般默认没开这个端口。SSH 连上去之后执行：

bash
ufw allow 5901


或者直接关掉防火墙确认是不是这个问题：

bash
ufw disable


**问题二：进了桌面只有灰屏**

xstartup 文件没改对，或者启动命令没写对。重新检查一遍配置文件内容，尤其是最后那行 `&` 不能少。

**问题三：每次重启 VPS 后 VNC 不会自动启动**

需要把 VNC 配置成系统服务。简单的方法是在 `/etc/rc.local` 里加一行：

bash
vncserver -geometry 1920x1080 :1


或者用 systemd 配置开机自启，网上有现成的配置模板，找一下照着写就行。

**问题四：桌面用起来卡**

VNC 本来就不是为高帧率传输设计的，分辨率太高或者带宽不够都会导致卡顿。先试试把分辨率降到 `1280x720`，卡顿问题基本都能缓解。

---

## 更快捷的方式：用 KiwiVM 自带的在线 VNC

如果你只是想临时查个状态、SSH 连不上了紧急救场，可以用 KiwiVM 面板自带的在线 VNC。

登录 KiwiVM 控制面板，左侧找 "Root shell – interactive"，点 Launch，浏览器里会打开一个字符界面，就是命令行模式的 VNC。

这个不需要你在服务器上装任何东西，直接能用。限制是没有图形界面，只有字符终端，但用来救急、查日志、改配置完全够了。

---

## 搬瓦工搭建桌面值不值得做？

说句实话——如果你的需求主要是跑 Web 服务、部署应用、搭代理，其实不太需要桌面，命令行效率更高，资源也省。

桌面环境真正有用的场景：

- 需要用图形化工具（比如浏览器挂脚本、用 GUI 程序）
- 不太熟悉命令行，图形操作更顺手
- 把 VPS 当成一台"远程电脑"用

这种情况下搬瓦工搭建桌面就挺合适的，CN2 GIA 线路延迟低，操作起来跟本地用远程桌面差不多感觉。

👉 [对比搬瓦工所有套餐，找一台适合你的 VPS](https://bit.ly/BanWaGon)

---

## FAQ

**Q：搬瓦工官方支持在 VPS 上装桌面吗？**

支持。搬瓦工官方文档里有 Ubuntu 和 CentOS 搭建 VNC 可视化界面的教程，这是允许的操作，不违反服务条款。

**Q：搬瓦工 VPS 能装 Windows 桌面吗？**

官方镜像里没有 Windows，默认只提供 Linux 系统。技术上可以通过 DD 方式强行装 Windows，但这属于绕过官方限制的操作，可能被检测到并处理，不建议这么做。Linux 桌面（GNOME/XFCE）是更稳妥的方案。

**Q：用 VNC 连接安全吗？**

VNC 默认传输是不加密的。如果对安全性有要求，建议配合 SSH 隧道使用：先建立 SSH 隧道，通过本地端口转发来连 VNC，这样流量就走加密通道了。

**Q：搬瓦工哪个套餐最适合搭建桌面？**

入门用途选 KVM 套餐就够，$49.99/年，1GB 内存装 XFCE 可以用。如果要装 GNOME 并且同时跑几个应用，CN2 GIA-E 套餐的 2GB 内存更舒服。速度要求高的话，香港 CN2 GIA 套餐延迟低，操作响应快，但价格也高不少。

**Q：购买时怎么用优惠码？**

在结算页面（Checkout）有一个 "Promotional Code" 输入框，填入 **BWHCGLUKKB**，点 Validate Code 验证，折扣会自动算进去。这个优惠码续费时也有效，不是只用一次的那种。

👉 [立即前往搬瓦工获取最新套餐](https://bit.ly/BanWaGon)
