# 常用系统配置及命令

## 文件排重命令

```bash
    find -not -empty -type f -printf "%s\n" | sort -rn | uniq -d | xargs -I{} -n1 find -type f -size {}c -print0 | xargs -0 md5sum | sort | uniq -w32 --all-repeated=separate
```

## 文件排重工具

`fdupes`:

```bash
    $sudo apt install fdupes
    $fdupes -r + directory #递归搜索重复文件
    #使用-S选项来查看某个文件夹内找到的重复文件的大小
    $fdupes -Sr /to_directory/
    #删除重复文件, 同时保留一个副本, 你可以使用-d选项
    $fdupes -d /to_directory/
    #使用-f选项来忽略每个匹配集中的首个文件
    $fdupes -f /to_directory/
```

## Linux下制作ext4文件系统镜像

```bash
    #生成一个空的2GiB文件
    dd if=/dev/zero of=rootfs.ext4 bs=1024 count=20480000

    #对生成的文件进行格式化
    mkfs.ext4 rootfs.ext4

    #挂载此空镜像
    sudo mount -o loop rootfs.ext4 /mnt

```

## 给每个语句加上前缀, 后缀

```bash
sed '/./{s/^/"&/;s/$/&"/}' 698-645-map.sql > char.c
```

## Linux系统备份与还原

### 备份系统

- 首先成为root用户：

```bash
    $sudo su
```

- 然后进入文件系统的根目录

```bash
    # cd /
```

- 备份系统

```bash
    # tar cvPjf backup.tar.bz2 --exclude=/proc --exclude=/lost+found --exclude=/backup.tar.bz2 --exclude=/mnt --exclude=/media --exclude=/boot --exclude=/etc/fstab --exclude=/var --exclude=/dev --exclude=/tmp --exclude=/sys /
```

### 恢复系统

- 将backup.tar.bz2放到根目录, 使用下面的命令来恢复系统

```bash
    #tar xvPjf backup.tar.bz2 -C /
```

- 恢复命令结束时, 别忘了重新创建那些在备份时被排除在外的目录:

```bash
    # mkdir proc
    # mkdir lost+found
    # mkdir mnt
    # mkdir sys
```

## `sqlite3` 导出数据到 `csv`

```bash
#每次导出50行, limit后是行偏移量
sqlite3 -header -csv linyi.db "select * from ly order by '序号' limit 50 offset 4300;">4301.csv
```

## `Qt` 静态编译

```bash
    ./configure -static -prefix ../qt.5.14.1.static

    qt.qpa.plugin: Could not find the Qt platform plugin "xcb" in ""
```

## `debian` 安装 `nodejs`

参考[Debian9安装最新版Nodejs和NPM](https://www.5yun.org/15395.html)

- 添加Node.js PPA

最新版安装命令:

```bash
    curl -sL https://deb.nodesource.com/setup_9.x | sudo bash -
```

  安装LTS长期维护版:

```bash
    curl -sL https://deb.nodesource.com/setup_8.x |  sudo bash -
```

- 安装Node.js和NPM

```bash
    apt install nodejs
```

- To install the Yarn package manager, run:

``` bash
     curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
     echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
     sudo apt update && sudo apt install yarn
```

### `Linux`一次性复制同一目录下的多个文件

```bash
cp /home/usr/dir/{file1,file2,file3,file4}       /home/usr/destination/#注意文件之间的‘,’不要有空格
#具有共同前缀
cp /home/usr/dir/file{1..4} ./ # 其实同一目录也可以看做是文件名的同一前缀
```

## `debian/Ubuntu`系统安装后要做的事情

### 配置软件源为中科大软件源

用root账号在/etc/apt/sources.list中把软件源修改为：

- `debian 12`:

```bash
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm main contrib non-free non-free-firmware

deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-updates main contrib non-free non-free-firmware

deb https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware
# deb-src https://mirrors.tuna.tsinghua.edu.cn/debian/ bookworm-backports main contrib non-free non-free-firmware

# deb https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/debian-security bookworm-security main contrib non-free non-free-firmware

deb https://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
# deb-src https://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
```

- `ubuntu 24.04`

```bash
# 默认注释了源码镜像以提高 apt update 速度，如有需要可自行取消注释
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-backports main restricted universe multiverse
# deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-backports main restricted universe multiverse

# 以下安全更新软件源包含了官方源与镜像站配置，如有需要可自行修改注释切换
deb http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse
# deb-src http://security.ubuntu.com/ubuntu/ noble-security main restricted universe multiverse

# 预发布软件源，不建议启用
# deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-proposed main restricted universe multiverse
# # deb-src https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-proposed main restricted universe multiverse
```

### 让`apt`支持`https`开头的软件源

```bash
sudo apt install -y apt-transport-https
```

### 普通用户使用`sudo`命令, 不再需要输入密码

把下面的配置写入到 `/etc/sudoers`, yourname替换为自己的用户名, 下同

```bash
    floyd    ALL=(ALL) NOPASSWD: NOPASSWD: ALL
```

### 查看`debian`的版本号

cat /etc/debian_version

### 安装常用软件

```bash
    sudo apt install -y linux-headers-$(uname -r) dkms caja-open-terminal git vim cscope universal-ctags build-essential rpcbind nfs-kernel-server nfs-common libgmp-dev libmpfr-dev libmpc-dev binutils pkg-config autoconf automake libtool zlib1g-dev libsdl1.2-dev libtool-bin libglib2.0-dev libz-dev libpixman-1-dev libbsd-dev dirmngr tftpd-hpa graphviz emacs slime curl htop pppoe pppoeconf  vim-addon-mw-utils flex bison default-jdk openssh-server net-tools qbittorrent vlc aria2 libssl-dev libelf-dev man-db manpages-dev gdb-multiarch qemu-system-misc gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu libfreetype6 libfreetype6-dev freetype2-demos locales libcgal-dev libcgal-demo convmv samba samba-common smbclient cifs-utils synaptic libtirpc-dev clang clangd llvm git-lfs libncurses5-dev libgdbm-dev libnss3-dev libreadline-dev libffi-dev wget
    sudo apt autoremove --purge snapd #卸载ubuntu自带的包管理软件, 否则它总是在后台运行, 不断读取磁盘
```

### Install VMware tools on Ubuntu 22.04 Jammy Jellyfish Linux

```bash
    sudo apt install open-vm-tools-desktop open-vm-tools
```

### `Ubuntu`/`Debian`系统时间相差8小时解决方法

```bash
    sudo timedatectl set-local-rtc 1
```

### `Ubuntu`安装`Mate desktop`

```bash
    sudo apt install -y ubuntu-mate-core
    sudo apt install -y ubuntu-mate-desktop
    sudo apt install -y ubuntu-mate*
```

### `git` 常用设置

```bash
    git config --global user.name "s_baoshan"
    git config --global user.email "s_baoshan@163.com"
    git config --global alias.co checkout
    git config --global alias.br branch
    git config --global alias.ci commit
    git config --global alias.st status
    git config --global core.filemode false
    git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
    #git clone 时显示Filename too long的解决办法
    git config --global core.longpaths true
    git lfs install
```

### `NFS`服务器设置

```bash
    echo "/nfsroot    *(rw,sync,no_root_squash)" >> /etc/exports
    mkdir -p /nfsroot
    chmod 777 -R /nfsroot
    /etc/init.d/rpcbind restart
    /etc/init.d/nfs-kernel-server restart
    mount -t nfs -o nolock localhost:/nfsroot /mnt
```

### `ssh`服务器设置

```bash
sudo apt install -y openssh-server
ps -e |grep ssh
sudo /etc/init.d/ssh restart
sudo /etc/init.d/ssh start
netstat -tlp
sudo service ssh status
sudo service ssh stop
sudo service ssh restart

#ssh免密码登录
sudo vi /etc/ssh/sshd_config : #把加入或修改成下面的设置
RSAAuthentication yes
PubkeyAuthentication yes
AuthorizedKeysFile      %h/.ssh/authorized_keys
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 8888 sysadm@192.168.1.101(端口不是22的情况)
#测试复制文件
scp -P 8888  1376.2App sysadm@192.168.1.101:/home/sysadm/bin/

#挂载sshfs
sudo apt install -y sshfs
mkdir -p ~/sshfs
sshfs -p 8888 sysadm@192.168.1.101:/home/sysadm /home/floyd/sshfs
sshfs -p 8888 sysadm@192.168.1.101:/data/app /home/floyd/sshdata

#卸载sshfs文件系统
umount /home/floyd/sshfs
#或者
fusermount -u /home/floyd/sshfs

#在 /etc/ssh/sshd_config 文件的末尾添加如下2个参数
ClientAliveInterval 60
ClientAliveCountMax 5

#设置超时时间, 防止shell无操作自动断开
echo $TMOUT #查看当前设置的超时时间, 单位秒(s)
sudo vi /etc/profile
export TMOUT=60000 #修改为60000秒, 约为16.67小时
```

### `add i386 support`

```bash
sudo apt install -y firmware-realtek
sudo dpkg --print-architecture
sudo dpkg --add-architecture i386
sudo apt install  -y lib32z1 lib32ncurses6 gcc-multilib libncurses5:i386 libncurses5-dev libncurses5 libncursesw5
```

### 安装6.828开发环境

```bash
    sudo apt install -y git build-essential gdb-multiarch qemu-system-misc gcc-riscv64-linux-gnu binutils-riscv64-linux-gnu
    git clone https://github.com/mit-pdos/xv6-riscv.git
    ./configure --disable-kvm --prefix=/opt/qemu --target-list="i386-softmmu x86_64-softmmu"
    make
    sudo make install
	git clone https://github.com/mit-pdos/xv6-riscv-book.git
    退出qemu: Ctrl - A X 按下Ctrl 键和A键, 然后释放这两个键,再按X
```

### `Windows+Ubuntu`双系统如何设置`Windows`为第一启动项

1.打开终端，输入 cd /etc/default/
1.接着输入sudo sudo nano grub，会提示输入密码，输入密码按回车即可
1.现在进入了grub文件，找到GRUB_DEFAULT = 0，因为Ubuntu的顺序是从0开始的，并且windows对应第5个选项，所以将0改为4，
1.按Ctrl+X，会有一个询问是否保存，输入Y保存修改后的grub文件，会有再次询问时，按回车确认退出
1.输入 sudo update-grub更新grub文件

### `Linux`字体渲染

```bash
    sudo apt install -y dirmngr gnome-tweaks
    echo "deb http://ppa.launchpad.net/no1wantdthisname/ppa/ubuntu bionic main" | sudo tee /etc/apt/sources.list.d/infinality.list
    echo "deb-src http://ppa.launchpad.net/no1wantdthisname/ppa/ubuntu bionic main" | sudo tee -a /etc/apt/sources.list.d/infinality.list
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E985B27B

    # 或者直接在Ubuntu系统中运行
    sudo add-apt-repository ppa:no1wantdthisname/ppa
```

执行以下命令来升级你的系统并安装 Infinality 包：

```bash
    sudo apt update
    sudo apt upgrade
    sudo apt install -y fontconfig-infinality
    sudo apt install -y libfreetype6 libfreetype6-dev freetype2-demos
	
	#刷新字体缓存
	fc-cache -fv
```

### `debian`设置默认语言

```bash
sudo apt install -y locales
sudo dpkg-reconfigure locales #根据提示, 安装相应的语言包, 最后设置默认语言集
```

### ubuntu主目录下的文件夹改回英文

编辑配置文件`~/.config/user-dirs.dirs`, 把文件夹指向改掉，例如：

```Shell
mkdir -p $HOME/Desktop
mkdir -p $HOME/Download
mkdir -p $HOME/Templates
mkdir -p $HOME/Public
mkdir -p $HOME/Documents
mkdir -p $HOME/Music
mkdir -p $HOME/Pictures
mkdir -p $HOME/Videos

XDG_DESKTOP_DIR="$HOME/Desktop"
XDG_DOWNLOAD_DIR="$HOME/Download"
XDG_TEMPLATES_DIR="$HOME/Templates"
XDG_PUBLICSHARE_DIR="$HOME/Public"
XDG_DOCUMENTS_DIR="$HOME/Documents"
XDG_MUSIC_DIR="$HOME/Music"
XDG_PICTURES_DIR="$HOME/Pictures"
XDG_VIDEOS_DIR="$HOME/Videos"

```

使用`xdg-user-dirs-gtk-update`点击了`不再问我`这个问题后，再次执行这个命令就会没有反应, 解决方法:

执行一下命令`echo zh_CN > ~/.config/user-dirs.locale`，然后就可以再次执行`xdg-user-dirs-gtk-update`或者`xdg-user-dirs-update`了。

### 以太网和`wifi`同时上网

```bash
    echo "#!/bin/bash">/etc/NetworkManager/dispatcher.d/02myroutes
    echo "sudo route del -net default netmask 0.0.0.0 dev enp7s0">>/etc/NetworkManager/dispatcher.d/02myroutes
    echo "sudo route add -net 192.168.0.0 netmask 255.255.0.0 gw 192.168.0.1 dev enp7s0">>/etc/NetworkManager/dispatcher.d/02myroutes
```

### `ttyUSB0 permission or Unable to open serial port /dev/ttyUSB0`

```bash
    sudo chmod 666 /dev/ttyUSB0
    sudo gpasswd --add floyd dialout
    sudo echo "KERNEL==\"ttyUSB[0-9]*\", GROUP=\"dialout\", MODE=\"0666\"">/etc/udev/rules.d/50-usb-serial.rules
    sudo echo "KERNEL==\"ttyACM[0-9]*\", GROUP=\"dialout\", MODE=\"0666\"">/etc/udev/rules.d/40-atmel-samba.rules
    sudo /etc/init.d/udev restart # or reboot system
```

### `delete by inode`

```bash
    ls -il
    find ./ -inum
    find ./ -inum 277191 -exec rm -i {} \;
```

### `tftp Sever`

```bash
    just use Sample configuration
    service tftpd-hpa status
    service tftpd-hpa stop
    service tftpd-hpa start
    service tftpd-hpa restart
    service tftpd-hpa force-reload
    mkdir -p /srv/tftp
    sudo chmod 777 /srv/tftp -R
```

### `get tftp files in arm board`

```bash
    tftp tftp-server-ip -g -r remotefile
```

### `install LaTex`

```bash
    sudo apt -y install texlive-full texmaker texstudio
```

### `install Typora`

```bash
    wget -qO - https://typora.io/linux/public-key.asc | sudo apt-key add -
    # add Typora's repository
    sudo add-apt-repository 'deb https://typora.io/linux ./'
    sudo apt update
    # install typora
    sudo apt install typora
```

### `install cloudflare warp`

to install warp, go to https://1.1.1.1/, hit Linux, then follow the script below:

```bash
# Ubuntu
# The supported releases are:
# Jammy (22.04)
# Focal (20.04)
# Bionic (18.04)
# Xenial (16.04)
# Add cloudflare gpg key
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg


# Add this repo to your apt repositories
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list


# Install
sudo apt-get update && sudo apt-get install cloudflare-warp

# Debian
# The supported releases are:
# Bookworm (12)
# Bullseye (11)
# Buster (10)
# Stretch (9)
# Add cloudflare gpg key
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | sudo gpg --yes --dearmor --output /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg


# Add this repo to your apt repositories
echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/cloudflare-client.list


# Install
sudo apt-get update && sudo apt-get install cloudflare-warp


warp-cli registration license q4LA8O73-6G15AX0V-J6v1m4j9
warp-cli tunnel endpoint set 188.114.99.123:955
```


### `install notepadqq`

```bash
    # trusty 14.04
    # xenial 16.04
    # bionic 18.04
    sudo echo "deb http://ppa.launchpad.net/notepadqq-team/notepadqq/ubuntu trusty main">>/etc/apt/sources.list
    sudo echo "deb-src http://ppa.launchpad.net/notepadqq-team/notepadqq/ubuntu trusty main">>/etc/apt/sources.list
    sudo apt-key adv --recv-key --keyserver keyserver.ubuntu.com 63DE9CD4
    sudo apt update
    sudo apt install notepadqq

    sudo add-apt-repository ppa:notepadqq-team/notepadqq
    sudo apt update
    sudo apt install -y notepadqq
```

### `test tex`

```LaTeX
    \documentclass{article}
    \begin{document}
        Hello, world!
    \end{document}
```

### `graphviz command`

```bash
    dot -version  #查看graphviz版本
    dot -Tpng sample.dot -o sample.png  #编译成png图
    dot -Tsvg sample.dot -o sample.png  #编译成png图
```

### `install CGAL for Debian or Linux Mint`

```bash
    sudo apt install  -y libcgal-dev  -y# install the CGAL library
    sudo apt install  -y libcgal-demo  -y# install the CGAL demos
```

### `install chrome`

```bash
    wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

### `install postgresql`

```shell
	# Create the file repository configuration:
	sudo sh -c 'echo "deb https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

	# Import the repository signing key:
	wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

	# Update the package lists:
	sudo apt-get update

	# Install the latest version of PostgreSQL.
	# If you want a specific version, use 'postgresql-12' or similar instead of 'postgresql':
	sudo apt-get -y install postgresql
	

	#
	# Setup the repository
	#

	# Install the public key for the repository (if not done previously):
	curl -fsS https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg

	# Create the repository configuration file:
	sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'

	#
	# Install pgAdmin
	#

	# Install for both desktop and web modes:
	sudo apt install pgadmin4

	# Install for desktop mode only:
	sudo apt install pgadmin4-desktop

	# Install for web mode only: 
	sudo apt install pgadmin4-web 

	# Configure the webserver, if you installed pgadmin4-web:
	sudo /usr/pgadmin4/bin/setup-web.sh
```

### `Linux` 下转换文件编码

```bash
    # convert file name encoding
    sudo apt install convmv
    convmv -f GBK -t UTF-8 -r --nosmart --notest <target directory>

    -f from
    -t to
    --nosmart ignore utf-8 encoded name
    -r recursive
    --notest force converting

    # convert file encoding
    iconv -f gbk -t utf-8 source-file -o target-file
```

### `Ubuntu` 下配置 `Common Lisp` 开发环境

```bash
#修改 Emacs 配置文件, 以支持 Common Lisp
    emacs -nw ~/.emacs.d/user.el

    (setq inferior-lisp-program "/usr/bin/sbcl")
        (add-to-list 'load-path "/usr/local/bin/slime/")
        (require 'slime)
        (slime-setup)
    (slime-setup '(slime-fancy))'
```

### `mount ftpfs`

```bash
    mkdir -p ~/ftpfs
    curlftpfs ftp://root:1@192.168.0.4 /home/floyd/ftpfs/
```

### `pppoe server`

```bash
    sudo echo "\"user\" * \"123\" *">/etc/pap-secrets
    sudo echo "\"user\" * \"123\" *">/etc/chap-secrets
    sudo echo "login">/etc/ppp/pppoe-server-options
    sudo echo "lcp-echo-interval 30">>/etc/ppp/pppoe-server-options
    sudo echo "lcp-echo-failure 4">>/etc/ppp/pppoe-server-options
    sudo echo "ms-dns  202.118.224.101">>/etc/ppp/pppoe-server-options
    modprobe pppoe
    sudo pppoe-server -I enp9s0 -L 192.168.13.1 -R 192.168.13.100 -N 333
    sudo pppoe-server -I eno1 -L 192.168.13.1 -R 192.168.13.100 -N 333

```

### `Linux` 中 `error while loading shared libraries` 错误解决办法

默认情况下, 编译器只会使用/lib和/usr/lib这两个目录下的库文件, 通常通过源码包进行安装时, 如果不指定--prefix, 会将库安装在/usr/local/lib目录下; 当运行程序需要链接动态库时, 提示找不到相关的.so库, 会报错. 也就是说, /usr/local/lib目录不在系统默认的库搜索目录中, 需要将目录加进去.

1. 首先打开/etc/ld.so.conf文件
2. 加入动态库文件所在的目录：执行vi /etc/ld.so.conf, 在"include ld.so.conf.d/*.conf"下方增加"/usr/local/lib".
3. 保存后, 在命令行终端执行：/sbin/ldconfig -v; 其作用是将文件/etc/ld.so.conf列出的路径下的库文件缓存到/etc/ld.so.cache以供使用, 因此当安装完一些库文件, 或者修改/etc/ld.so.conf增加了库的新搜索路径, 需要运行一下ldconfig, 使所有的库文件都被缓存到文件/etc/ld.so.cache中, 如果没做, 可能会找不到刚安装的库.

### `Linux` 中安装虚拟机, 并在虚拟机中识别USB设备的方法

- 如果安装的是Virtual Box, 需要到vbox的[官网](https://www.virtualbox.org/wiki/Linux_Downloads)下载vbox的扩展包, [VirtualBox 6.0.4 Oracle VM VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads), 下载后, 在`管理`->`全局设定`->`扩展`->`+`浏览到刚才下载的扩展包, 等待自动安装好. 然后运行命令`sudo usermod -a -G vboxusers $(whoami)`, `cat /etc/group | grep vbox`, 看一下已经把当前用户添加进vboxusers了, 然后重启. 重启后, 在对应的虚拟机设置里找到USB设置, 点击`启用USB控制器`, 然后再打开这个虚拟机即可在`设备`->`USB`中找到你想运行在虚拟机中的USB设备了.

### `understand` 5 修改快捷键

`Tools->Options->Key Bindings` 打开快捷键设置窗口

- 查看符号的定义及声明: `Edit Source`, 改成 `F3`
- 定位到下一个编辑器视图: `Edit History Next`, 改成 `Alt+Right`
- 定位到上一个编辑器视图: `Edit History Previous`, 改成 `Alt+Left`

### `vmplayer`

vmplayer默认的安装位置是`/usr/lib/vmware`, 下载的`vmware tools`位置是`/usr/lib/vmware/isoimages`

### 修改 `fstab` 自动挂载 `windows` 分区

```bash
    # /etc/fstab: static file system information.
    #
    # Use 'blkid' to print the universally unique identifier for a
    # device; this may be used with UUID= as a more robust way to name devices
    # that works even if disks are added and removed. See fstab(5).
    #
    # <file system> <mount point>   <type>  <options>       <dump>  <pass>
    # / was on /dev/sda2 during installation
    UUID=080c3642-0f86-461b-95bc-4686b79e5629 /               ext4    errors=remount-ro 0    1
    # /home was on /dev/sda3 during installation
    UUID=0cb479d2-87eb-4619-8079-e3aee1e93f60 /home           ext4    defaults        0    2
    /dev/sda1    /win/c    ntfs    defaults,user,rw 0 0
    /swapfile    none    swap    sw    0 0
```

### 创建 `swapfile` 作为交换分区

```bash
    # count=1024*1024*4, 4G, 可根据需要调整大小
    sudo dd if=/dev/zero of=/opt/swapfile bs=1024 count=4121440
    mkswap /opt/swapfile
    swapon /opt/swapfile #挂载swap分区
    free -m #验证是否正确挂载
    swapon -s #查看交换分区的使用情况
    swapoff /opt/swapfile #停用swap分区
```

### `github` 速度慢

经常要clone github中的一些项目，无奈如果不爬梯子的话速度实在是龟速，经常1k/s，于是搜了下解决方法，改HOSTS大法。
Windows下在C:/Windows/system32/drivers/etc/hosts
Ubuntu等linux系一般在/etc/hosts
在hosts中添加如下内容：

``` Hosts
    151.101.44.249 github.global.ssl.fastly.net
    192.30.253.113 github.com
    103.245.222.133 assets-cdn.github.com
    23.235.47.133 assets-cdn.github.com
    203.208.39.104 assets-cdn.github.com
    204.232.175.78 documentcloud.github.com
    204.232.175.94 gist.github.com
    107.21.116.220 help.github.com
    207.97.227.252 nodeload.github.com
    199.27.76.130 raw.github.com
    107.22.3.110 status.github.com
    204.232.175.78 training.github.com
    207.97.227.243 www.github.com
    185.31.16.184 github.global.ssl.fastly.net
    185.31.18.133 avatars0.githubusercontent.com
    185.31.19.133 avatars1.githubusercontent.com

    140.82.113.3 github.com
    199.232.69.194 github.global.ssl.fastly.net
```

改完之后立刻刷新，
Windows：`ipconfig /flushdns`
Ubuntu：`sudo systemctl restart nscd`, 或者 `sudo /etc/init.d/networking restart`

### 虚拟`Linux`挂载`VMware`共享文件夹

1. 可以用命令 `vmhgfs-fuse -h` 查看挂载方法
2. 也可以用命令 `sudo mount  -t  vmhgfs  .host:/     /mnt/hgfs`挂载
3. 在 `/etc/fstab` 文件中添加 `./host:/　　/mnt/hgfs　　vmhgfs　　default　　0　　0` 即可自动挂载

### `vbox` 的共享文件夹没有权限

```bash
    sudo usermod -aG vboxsf $(whoami)
    sudo reboot
```

### 在 `ubuntu` 中搭建 `samba` 文件共享服务

```bash
# 1. 安装 samba
sudo apt update
sudo apt install -y samba samba-common smbclient cifs cifs-utils
# 2. 创建需要共享的目录
sudo mkdir /home/share
sudo chmod 777 /home/share
# 3. 修改基础配置
sudo gedit /etc/samba/smb.conf
# 在 'max log size = 1000' 下面增加
security = user
# 在文末增加
[testshare]
    path = /home/floyd/samba
    browseable = yes
    writable = yes
# 4. 新建访问共享资源的用户和设置密码
 sudo useradd smbuser # 新建用户
 sudo smbpasswd -a smbuser # 设置密码
 sudo service smbd restart # 重启 samba 服务
# 5. 访问windows共享
sudo apt install -y smbclient cifs
# 安装完成后，执行一下命令:
sudo mount -t cifs //192.168.1.121/dpan ~/wind -o username=floyd,password=a,gid=1000,uid=1000
```

至此 `samba` 服务搭建完毕,  可以在 `Windows` 中测试

> 参考 [Android ubuntu-samba 文件共享](https://blog.csdn.net/chenxiaoping1993/article/details/82422990)

### `Ubuntu` 安装 `Nvidia` 驱动

```bash
    # 禁用nouveau
    sudo vim /etc/modprobe.d/blacklist-nouveau.conf
        blacklist nouveau
        options nouveau modeset=0

    # 执行以下命令使禁用生效并且重启
    sudo update-initramfs -u
    sudo reboot

    # 重启后可以验证是否生效：
    lsmod | grep nouveau # 若没有输出，则禁用生效。
    # 禁用X-Window服务
    sudo service lightdm stop # 这会关闭图形界面
    sudo service lightdm start # 然后按Ctrl-Alt+F7即可恢复到图形界面

    # 如果以前是通过ppa源安装的，可以通过下面命令卸载：
    sudo apt remove --purge nvidia*
    # 如果以前是通过runfile安装的，可以通过下面命令卸载：
    sudo ./NVIDIA-Linux-x86_64-384.59.run --uninstall

    # 安装Nvidia驱动
    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt update
    sudo apt install nvidia-driver-430 # 根据具体情况而定, 安装最新版
    sudo apt install mesa-common-dev
    sudo reboot
    # 终端验证是否安装成功：
     nvidia-smi
    # 最好安装 apt-fast 加速下载速度, 不然下载时间很长
    sudo add-apt-repository ppa:apt-fast/stable
    sudo apt install apt-fast
    #安装后就跟apt用法一样了
    sudo apt-fast update
    sudo apt-fast upgrade -y
```

### `Ubuntu` 安装 `rclone` 并挂载为本地硬盘

```bash
# 安装rclone
curl https://rclone.org/install.sh | sudo bash

# 初始化配置
rclone config # 根据提示进行相应的配置

# 手动挂载网络硬盘
rclone mount repo:/ /mnt/onedrive/repo --copy-links --no-gzip-encoding --no-check-certificate --allow-other --allow-non-empty --umask 000
fusermount -qzu /mnt/onedrive/repo

# 将启动脚本注册为系统服务, 每次重启系统即自动挂载网络硬盘
wget https://www.moerats.com/usr/shell/rcloned && nano rcloned
    # 修改内容：
        NAME=""  #rclone name名，及配置时输入的Name
        REMOTE=''  #远程文件夹，OneDrive网盘里的挂载的一个文件夹
        LOCAL=''  #挂载地址，VPS本地挂载目录

cp rcloned /etc/init.d/rcloned
chmod +x /etc/init.d/rcloned
update-rc.d -f rcloned defaults
bash /etc/init.d/rcloned start
```

### `Ubuntu`息屏后无法唤醒

- 检查是否安装了grep laptop-mode-tools 工具包

    ```shell
     dpkg -l | grep laptop-mode-tools
    ```

- 安装laptop-mode

    ```shell
    sudo apt-get install laptop-mode-tools
    ```

- 判断Laptop是否启用了laptop_mode模式

    ```shell
    cat /proc/sys/vm/laptop_mode
    ```

    如果结果为0, 则表示未启动, 如果为非0, 则表示启动了

- 启动`laptop_mode`, 修改配置文件`/etc/default/acpi-support`, 更改 `ENABLE_LAPTOP_MODE=true`, 直接在终端中输入 `sudo laptop_mode start` 启动了`laptop_mode`之后，在`ubuntu`挂起后, 基本上就不会遇到无法唤醒的情况了. 如果在`acpi-support`中并未找到 `ENABLE_LAPTOP_MODE=true` 被注释的项. 在/etc/laptop-mode/laptop-mode.conf 中进行配置,查找 ENABLE_LAPTOP_MODE_ON_BATTERY, ENABLE_LAPTOP_MODE_ON_AC, ENABLE_LAPTOP_MODE_WHEN_LID_CLOSED, 全部设置为1即可.

- 启动`laptop_mode`

    ```shell
    sudo laptop_mode start
    ```

### `Debian`禁用休眠

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

### 为`Bash shell`定义`Home, Del, Insert`热键

```bash
# vi /etc/profile

增加一行：
export INPUTRC=/usr/local/etc/inputrc

# vi /usr/local/etc/inputrc
set meta-flag on
set input-meta on
set convert-meta off
set output-meta on

"\e[1~": beginning-of-line
"\e[4~": end-of-line
"\e[5~": beginning-of-history
"\e[6~": end-of-history
"\e[3~": delete-char
"\e[2~": quoted-insert
"\e[5C": forward-word
"\e[5D": backward-word

logout、login一下再试试
```

### SecureCRT 不让标签页显示当前目录名

用 SecureCRT 连接 Linux主机后, 标签页标题会随着当前目录的变更而改变, 当进入目录层级较深时, 看着非常头大. 下面的方法禁用这个功能:

'Options -> Edit default session -> Terminal -> Emulation -> Advanced -> Other -> Ignore window title change request' 把这一项勾选即可.

### `VirtualBox` 中 `debian` 使用物理硬盘(`windows`)

1. 运行`cmd`, `cd`进入你的`VirtualBox`目录

2. 运行`VBoxManage.exe`, 如：`VBoxManage internalcommands createrawvmdk -filename  d:\localdisk.vmdk -rawdisk \\.\PhysicalDrive1`

   **\\.\PhysicalDrive1**  表示第二块硬盘，\\.\PhysicalDrive0 是第一块，\\.\PhysicalDrive2 是第三块, 以此类推。

### `virtualbox`回收磁盘空间

```bash
cat /dev/zero > zero.fill; sync; sleep 1; sync; rm -f zero.fill

.\VBoxManage.exe modifyhd "C:\Users\floyd\VirtualBox VMs\debian\debian.vdi" --compact
```


3. 在`virtualbox`中找到`d:\localdisk.vmdk`, 添加到虚拟机中即可

### `Windows` 10 自动登录

运行 `netplwiz` , 去掉"要使用本计算机, 用户必须输入用户名和密码"的对号, 接下来会让你输入登录密码, 输入完成即可.

### `Windows` 将 `cmder` 添加到右键

1. 将 `cmder` 的运行目录添加到 `path` 环境变量
2. 在任意命令行终端运行 `cmder.exe /REGISTER ALL` 即可在右键添加`cmder`的启动菜单

也可以参考[Adding Cmder to the Windows Explorer Context Menu](https://www.awmoore.com/2015/10/02/adding-cmder-to-the-windows-explorer-context-menu/)

### `Windows` 挂载 `NFS`

1. 打开 `Windows 10` 的 "程序和功能", 打开 "启用或关闭 `Windows` 功能", 找到 `NFS`, 打开 `NFS` 客户端, 等待安装完毕并重启.
2. 假设 `Linux` 端, `NFS` 的共享目录是 `192.168.0.2:/nfs/share`, 且打开了读写权限, 那么在 `Windows` 端打开 `cmd`, 运行命令 `mount -o anon nolock \\192.168.0.2\nfs\share Z:`, 这句命令以匿名身份挂载 `NFS` 到 `Y` 盘下, 但是没有读写权限, 中文也乱码
3. 解决中文乱码. 大多数 `Linux` 端的中文都以 `UTF-8` 编码, 而 `Windows` 则以 `GB-2312` 编码, 两套编码系统不兼容, 所以中文会出现乱码. 在 `Windows 10` 中, 打开 `Windows 设置`, 选择 "时间和语言", 再打开"语言", 在右上角找到"管理语言设置", 再选择第2个页签中的"更改系统区域设置", 勾选"Beta版: 使用 `Unicode UTF-8` 提供全区语言支持", 然后重启 `Windows`, 再次挂载 `NFS` 后, 中文就可以正常显示了.
4. 添加可写权限给匿名用户. 打开注册表编辑器 `regedit`, 定位到 `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default`, 在右侧窗口中新建 `DWORD (32位)` 项 `AnonymousUid`, 把它的值设置为 `Linux` 中有对 `NFS` 目录有读写权限的用户的用户 `id` 值, 再新建 `DWORD (32位)` 项  `AnonymousGid`, 把它的值设置为 `Linux` 中有对 `NFS` 目录有读写权限的用户的组 `id` 值, 重启 `Windows`, 就可以读写所挂载的目录了.
   >注: 也可以在 `Windows Power Shell` 中运行命令 `New-ItemProperty HKLM:\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default -Name AnonymousUID -Value 1000 -PropertyType "DWord"
   New-ItemProperty HKLM:\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default -Name AnonymousGID -Value 1000  -PropertyType "DWord"` 来添加注册表项.
   运行命令 `mount` 后, 显示如下:

   ```bash
    Local    Remote                                 Properties
    -------------------------------------------------------------------------------
    Y:       \\192.168.0.2\home\floyd               UID=1000, GID=1000
    rsize=1048576, wsize=1048576
    mount=soft, timeout=0.8
    retry=1, locking=no
    fileaccess=755, lang=GB2312-80
    casesensitive=no
    sec=sys
   ```

5. 自动挂载 `NFS`. 每次输入挂载命令很麻烦, 在 `Windows` 资源管理器中点击"此电脑"->"计算机"->"映射网络驱动器", 输入 `NFS` 共享的网络和主机路径, 并分配一个盘符, 则下次开机后, `Windows` 就自动挂载 `NFS` 共享目录了.

## `FreeBSD` 安装后设置

### 设置域名解析服务器

``` bash
    ee  /etc/rc.conf   #编辑
    ifconfig_em0="inet 192.168.21.173  netmask 255.255.255.0"  #设置IP地址，子网掩码
    defaultrouter="192.168.21.2"   #设置网关
    hostname="FreeBSD"   #设置主机名字

    ee /etc/resolv.conf  #编辑
    nameserver 192.168.31.1
    reboot #重启系统使之生效

```

### `sysinstall`

`sysinstall`换成了`bsdinstall`

### 关机命令

```Shell
	#立即关机,但是不关闭电源:
	shutdown -h now

	#立即关机,并且关闭电源:
	shutdown -p now

	#重启命令
	shutdown -r now
```

## ARM 64位系统下编译32位程序

```bash
dpkg --add-architecture armhf
apt update
apt install -y libc6:armhf libstdc++6:armhf libc6-dev:armhf gcc-multilib-arm-linux-gnueabihf binutils-arm-linux-gnueabihf g++-multilib-arm-linux-gnueabihf doxygen:armhf transfig:armhf transfig imagemagick:armhf gdb:armhf

```

### TWRP线刷rom

重启手机到TWRP, 点击`adb sideload`, 然后连接数据线到手机上, 运行命令`adb sideload 刷机包.zip`, 等待完成即可. 注意adb版本要在1.0.32及以上

### Termux更新清华源

```bash

deb http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial main multiverse restricted universe
deb http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-backports main multiverse restricted universe
deb http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-proposed main multiverse restricted universe
deb http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-security main multiverse restricted universe
deb http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-updates main multiverse restricted universe
deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial main multiverse restricted universe
deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-backports main multiverse restricted universe
deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-proposed main multiverse restricted universe
deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-security main multiverse restricted universe
deb-src http://mirrors.ustc.edu.cn/ubuntu-ports/ xenial-updates main multiverse restricted universe
```

## CSDN 保存网页自动跳转到首页

```html
<--右键用文本编辑器打开离线保存的网页，搜索关键词onerror，找到下面这段：-->
<img src=""
onerror='setTimeout(function(){if(!/(csdn.net|iteye.com|baiducontent.com|googleusercontent.com|360webcache.com|sogoucdn.com|bingj.com|baidu.com)$/.test(window.location.hostname)){window.location.href="\x68\x74\x74\x70\x73\x3a\x2f\x2f\x77\x77\x77\x2e\x63\x73\x64\x6e\x2e\x6e\x65\x74"}},3000);'>
<--不要心慈手软，直接删除后保存即可。-->
```

## 新建`eclipse`启动图标

在目录`~/.local/share/applications`中新建文件`eclipse.desktop`, 文件内容如下:

```
[Desktop Entry]
Name=eclipse
Comment=Run eclipse embedded C/C++
Exec=/home/floyd/soft/eclipse/eclipse
Terminal=false
Type=Application
Icon=/home/floyd/soft/eclipse/icon.xpm
StartupNotify=true
MimeType=application/x-ipynb+json;
Categories=Development;Education;
Keywords=eclipse;
```

## `sudo update-grub`找不到`windows`

在/etc/default/grub文件中添加
```bash
GRUB_DISABLE_OS_PROBER=false
#之后更新grub的配置：
sudo os-prober
sudo update-grub
```

## `debian`运行`arm-none-linux-gnueabihf-gdb`的错误

1. 找不到`libncursesw.so.5`

```shell
    sudo apt install libncursesw5 libncursesw5-dev
```

2. 安装对应的`python`环境

```shell
    curl https://pyenv.run | bash
    pyenv install 3.8.18
    sudo mkdir -p /usr/local/bld-tools
    sudo ln -s $PYENV_ROOT/versions/3.8.18 /usr/local/bld-tools/bld-tools-virtual-env

    #再次检查版本号即可
    /home/floyd/soft/arm-gnu-toolchain-13.2.Rel1-x86_64-arm-none-linux-gnueabihf/bin/arm-none-linux-gnueabihf-gdb --version
    GNU gdb (Arm GNU Toolchain 13.2.rel1 (Build arm-13.7)) 13.2.90.20231008-git
    Copyright (C) 2023 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.
```

## `debian 12`运行`VNC-Server`

```shell
    sudo apt install -y tightvncserver
	vncpasswd
	tightvncserver :1 -geometry 1280x720 -depth 24
```

然后远程连接此`debian`, 注意端口号是`5901`

## `debian 12`运行远程桌面`xrdp`

```shell
    #安装桌面环境和依赖包
	sudo apt -y install xfce4 xfce4-goodies xorg dbus-x11 x11-xserver-utils
	
	#安装xrdp
	sudo apt -y install xrdp 

	#查看xrdp状态
	sudo systemctl status xrdp
	
	#如何服务输出以下信息，说明xrdp安装并成功启动
	● xrdp.service - xrdp daemon
     Loaded: loaded (/lib/systemd/system/xrdp.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-03-05 01:13:35 CST; 6s ago
       Docs: man:xrdp(8)
             man:xrdp.ini(5)
    Process: 7709 ExecStartPre=/bin/sh /usr/share/xrdp/socksetup (code=exited, status=0/SUCCESS)
    Process: 7717 ExecStart=/usr/sbin/xrdp $XRDP_OPTIONS (code=exited, status=0/SUCCESS)
   Main PID: 7718 (xrdp)
      Tasks: 1 (limit: 4581)
     Memory: 888.0K
        CPU: 11ms
     CGroup: /system.slice/xrdp.service
             └─7718 /usr/sbin/xrdp

	#默认情况下，Xrdp使用的/etc/ssl/private/ssl-cert-snakeoil.key文件只有属于“ ssl-cert”组的用户才能读取。执行以下命令将xrdp(或者自己常用的用户)用户添加到组中：
	sudo adduser xrdp ssl-cert
	sudo adduser floyd ssl-cert
	
	#重启xrdp服务
	sudo systemctl restart xrdp
	
	#配置防火墙, 放行192.168.108.0/24:3389
	sudo ufw allow from 192.168.108.0/24 to any port 3389

	#放行tcp 3389
	sudo ufw allow 3389/tcp

	#重载防火墙
	sudo ufw reload

	#查看防火墙规则是否已经添加成功
	sudo ufw status numbered

	#连接服务器的xrdp, 可以通过Windows自带的 mstsc 或者 mobaXterm中的 rdp 远程桌面连接

    # 运行下面的命令修改登录后的桌面环境，然后从列表里选择相应的桌面环境编号
    sudo update-alternatives --config x-session-manager

```

##`debian` 12 设置启动界面（文本或图形）

```shell
#1.查看启动界面现状:
systemctl get-default

#2.设置启动界面为文本模式:
systemctl set-default multi-user.target

#3.设置启动界面为图形模式:
systemctl set-default graphical.target

#4.重启系统:
reboot

#设置fcitx5的主题
apt install fcitx5-material-color
```

## `debian` install docker

```shell
	# Add Docker's official GPG key:
	sudo apt-get update
	sudo apt-get install ca-certificates curl
	sudo install -m 0755 -d /etc/apt/keyrings
	sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
	sudo chmod a+r /etc/apt/keyrings/docker.asc

	# Add the repository to Apt sources:
	echo \
	"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
	$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
	sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
	sudo apt-get update
	sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

	sudo groupadd docker     		# 添加docker用户组
	sudo gpasswd -a $USER docker    # 将登陆用户加入到docker用户组中
	newgrp docker     				# 更新用户组
	docker images    				# 测试docker命令在不加sudo时是否可以使用

```

## `debian` install `open-webui` for `ollama`

```shell
    docker run -d -p 3000:8080 --network=host -v ollama-webui:/app/backend/data -e OLLAMA_API_BASE_URL=http://127.0.0.1:11434/api --name ollama-webui --restart always ghcr.io/ollama-webui/ollama-webui:main
```
## cross-compile `openssl-1.1.1i` and `libssh2-1.11.0`

```shell
	#openssl-1.1.1i
	./Configure linux-armv4 --prefix=/home/floyd/soft/install_openssl no-asm --cross-compile-prefix=arm-linux-gnueabihf- no-shared no-dso
	
	#libssh2-1.11.0
	./configure --host=arm-linux-gnueabihf --prefix=/home/floyd/soft/install_libssh --with-libssl-prefix=/home/floyd/soft/install_openssl --enable-static --disable-shared
	
	./Configure linux-armv4 --prefix=/home/floyd/soft/ssh/install_openssl no-asm --cross-compile-prefix=arm-poky-linux-gnueabi-


	#openssl
	export CC=arm-linux-gnueabihf-gcc
	export LD=arm-linux-gnueabihf-ld
	export AR=arm-linux-gnueabihf-ar
	export RANLIB=arm-linux-gnueabihf-ranlib
	./Configure linux-armv4 --prefix=/home/floyd/soft/ssh/install_openssl --no-strip

	#zlib
	./configure --prefix=/home/floyd/soft/ssh/install_zlib

	#openssh
	export CFLAGS="-I/home/floyd/soft/ssh/install_openssl/include"
	export LDFLAGS="-L/home/floyd/soft/ssh/install_openssl/lib"
	./configure --host=arm-linux-gnueabihf --prefix=/usr/local/bin --host=arm-linux-gnueabihf --with-ssl-dir=/home/floyd/soft/ssh/install_openssl --with-zlib=/home/floyd/soft/ssh/install_zlib --disable-strip


	#libssh2
	./configure --host=arm-linux-gnueabihf --prefix=/home/floyd/soft/ssh/install_libssh --with-libssl-prefix=/home/floyd/soft/ssh/install_openssl
	
	#放到 /lib 下 然后 
	cd /lib
	ln -s /libssh2.so.1.0.1 /libssh2.so        
	ln -s /libssh2.so.1.0.1 /libssh2.so.1


	#融合终端添加自定义库文件，并在编译程序时指定其依赖库的位置
	root@SCT230A:/home/sysadm# ls /etc/ld.so.conf.d/
	00-pvr.conf  01-mali.conf  arm-linux-gnueabihf.conf  dfe.conf  libc.conf
	root@SCT230A:/home/sysadm# cat /etc/ld.so.conf.d/dfe.conf 
	/root/lib
	root@SCT230A:/home/sysadm# ls /root/lib/
	libcrypto.a  libcrypto.so  libcrypto.so.1.1  libssl.a  libssl.so  libssl.so.1.1
	root@SCT230A:/home/sysadm# 
	
	#指定rpath
	gcc -o myprogram myprogram.c -L/usr/local/lib -Wl,-rpath,/usr/local/lib -lexample

```

## `The Linux Programming Interface` 编译问题

```bash
    sudo apt-get install -y libcap-dev libacl1-dev
```

## `debian`命令行链接`WiFi`

```bash
    #列出可用WiFi
    sudo nmcli dev wifi list
    #把12345678替换成实际的WiFi密码
    sudo nmcli dev wifi connect SSID password 12345678
```

## `debian`密码最小长度修改

1. 打开 /etc/pam.d/common-password
1. `password        [success=2 default=ignore]      pam_unix.so minlen=4 sha512`, 把`minlen=4`改成`minlen=1`,  然后保存重启即可

## `Ubuntu`自动登录

```bash
#打开gdm3的配置文件
sudo vim /etc/gdm3/custom.conf

#修改配置
AutomaticLoginEnable = true
AutomaticLogin = floyd

```

## install zerotier
```bash
	curl -s https://install.zerotier.com | sudo bash
```

## windterm fcitx5

cat windterm.desktop:

```bash
#!/usr/bin/env xdg-open
[Desktop Entry]
Name=windterm
Comment=Run windterm
Exec=env GTK_IM_MODULE=fcitx QT_IM_MODULE=fcitx XMODIFIERS=@im=fcitx /home/floyd/soft/WindTerm_2.7.0/WindTerm
Terminal=false
Type=Application
Icon=/home/floyd/soft/WindTerm_2.7.0/windterm.png
StartupNotify=true
MimeType=application/x-ipynb+json;
Categories=Development;Education;
Keywords=windterm;
Name[zh_CN]=windterm

```

## restart hostname resolv

```bash
    # If using NetworkManager, restart it too
    sudo systemctl restart NetworkManager
```

## debian 13 运行`arm-none-linux-gnueabihf-gdb`的错误

```
# 报错找不到动态链接库 libncursesw.so.5
sudo ln -s /usr/lib/x86_64-linux-gnu/libncursesw.so.6 /usr/lib/x86_64-linux-gnu/libncursesw.so.5

# 报错找不到动态链接库 libtinfo.so.5
sudo ln -s /usr/lib/x86_64-linux-gnu/libtinfo.so.6 /usr/lib/x86_64-linux-gnu/libtinfo.so.5

# 报错找不到动态链接库
# error while loading shared libraries: libpython3.6m.so.1.0: cannot open shared object file: No such file or directory
# 则需要下载python3.6的源代码，编译安装：

#!/bin/bash
# 设置脚本的严格模式：遇到错误立即退出(e)、使用未定义变量报错(u)、管道中任一命令失败则整体失败(pipefail)
set -euo pipefail

# 定义需要安装的 Python 版本号
PYTHON_VERSION="3.6.15"
# 定义安装路径：优先使用脚本的第一个参数($1)，如果未提供则默认安装到 /opt/python3.6
PREFIX="${1:-/opt/python3.6}"
# 获取当前脚本所在目录的绝对路径，用于存放源码包和源码目录
TARBALL_DIR="$(cd "$(dirname "$0")" && pwd)"
# 拼接源码解压后的目录路径
SRC_DIR="$TARBALL_DIR/Python-$PYTHON_VERSION"
# 拼接源码压缩包的文件路径
TARBALL="$TARBALL_DIR/Python-$PYTHON_VERSION.tar.xz"

# 检查当前目录下是否已经存在源码压缩包
if [ -f "$TARBALL" ]; then
    echo "[*] Extracting $TARBALL ..."
    # 如果存在，则直接解压压缩包到当前脚本所在目录
    tar -xf "$TARBALL" -C "$TARBALL_DIR"
fi

# 检查源码目录是否不存在（即既没有解压过，也没有下载过）
if [ ! -d "$SRC_DIR" ]; then
    echo "[*] Downloading Python $PYTHON_VERSION ..."
    # 从 Python 官方 FTP 站点静默下载指定版本的源码包，并保存为 $TARBALL
    wget -q "https://www.python.org/ftp/python/$PYTHON_VERSION/Python-$PYTHON_VERSION.tar.xz" -O "$TARBALL"
    # 下载完成后，解压源码包
    tar -xf "$TARBALL" -C "$TARBALL_DIR"
fi

# 切换到源码目录，后续的配置和编译都需要在此目录下进行
cd "$SRC_DIR"

echo "[*] Configuring with --enable-shared (prefix=$PREFIX) ..."
# 运行配置脚本：--prefix 指定安装目录，--enable-shared 强制生成共享库（某些打包工具如 PyInstaller 必需）
./configure --prefix="$PREFIX" --enable-shared

echo "[*] Building ..."
# 编译源码：-j$(nproc) 表示使用系统所有的 CPU 核心进行并行编译，大幅缩短编译时间
make -j"$(nproc)"

echo "[*] Installing ..."
# 将编译好的文件安装到前面配置的 PREFIX 目录中
make install

echo "[*] Configuring dynamic linker ..."
# 将新安装的 Python 库路径写入系统的动态链接库配置文件
echo "$PREFIX/lib" > /etc/ld.so.conf.d/python3.6.conf
# 更新系统的动态链接库缓存，使系统能够找到新安装的 libpython3.6m.so
ldconfig

echo "[+] Done. Python $PYTHON_VERSION installed to $PREFIX"
# 验证安装是否成功：调用新安装的 Python 解释器打印版本号
"$PREFIX/bin/python3.6" --version
# 由于脚本中包含了 ldconfig 和写入 /etc/ld.so.conf.d/ 的操作，这两步需要 root 权限。在实际运行时，建议使用 sudo bash script.sh 来执行该脚本

```

# 6. Windows 多网卡路由优先级

## 分析

Windows 会先按目标地址选择最长前缀的路由；只有匹配长度相同的候选路由之间，才会比较路由度量值与网卡接口度量值之和。接口度量值越大，通常表示该接口的优先级越低。度量值不会按应用程序区分流量，也不能替代公司内网所需的具体路由。

检查时的网络状态与接口度量值如下：

| 网卡 | 当前状态 | IPv4 接口度量值 |
| --- | --- | ---: |
| Remote NDIS based Internet Sharing Device（以太网 3） | 已连接 | 50 |
| ASIX USB to Gigabit Ethernet Family Adapter（以太网 4） | 已断开 | 10 |
| Intel(R) Wi-Fi 6 AX203（WLAN） | 已断开 | 20 |

本次执行环境不是管理员权限，因此未直接更改网卡配置；需在管理员 PowerShell 中运行下方脚本。

当时观察到 RNDIS 默认路由度量值为 0、ASIX 默认路由度量值为 1；加上接口度量值后，RNDIS 的总值为 50，ASIX 为 11。ASIX 和 Wi-Fi 当前均未连接，因而尚未验证三条链路同时可用时的实际流量路径。下方脚本只提高 RNDIS 的度量值，不更改 ASIX、Wi-Fi、路由表或 VPN 配置；将 RNDIS 接口度量值设为 600，使其在其他匹配路由可用时更不容易被选中。

如果 ASIX 与 Wi-Fi 同时连接且都提供同一目标的默认路由，当前接口度量值会使 ASIX（10）优先于 Wi-Fi（20）。公司内网更具体的路由仍可优先走 ASIX；若要让向日葵等公网连接固定走手机 Wi-Fi，单靠网卡度量值不能保证按应用分流，还需确认服务目标地址，并设置适当的目标路由或使用应用自身的网络绑定能力。

## 执行脚本

在“以管理员身份运行”的 PowerShell 中执行以下脚本。脚本按网卡描述查找目标设备，不依赖易变化的接口名称或索引；同时设置 IPv4、IPv6 的持久配置和当前生效配置，并核对当前度量值。

```powershell
#requires -RunAsAdministrator
$ErrorActionPreference = 'Stop'

$description = 'Remote NDIS based Internet Sharing Device'
$targetMetric = 600
$adapters = @(Get-NetAdapter -IncludeHidden | Where-Object {
    $_.InterfaceDescription -eq $description
})

if ($adapters.Count -ne 1) {
    throw "预期找到 1 个 '$description' 网卡，实际找到 $($adapters.Count) 个；未修改配置。"
}

$adapter = $adapters[0]
foreach ($family in @('IPv4', 'IPv6')) {
    foreach ($store in @('PersistentStore', 'ActiveStore')) {
        Set-NetIPInterface -InterfaceIndex $adapter.InterfaceIndex `
            -AddressFamily $family -AutomaticMetric Disabled `
            -InterfaceMetric $targetMetric -PolicyStore $store
    }

    $current = Get-NetIPInterface -InterfaceIndex $adapter.InterfaceIndex `
        -AddressFamily $family -PolicyStore ActiveStore
    if ($current.InterfaceMetric -ne $targetMetric -or $current.AutomaticMetric -ne 'Disabled') {
        throw "$family 当前配置核验失败；期望度量值 $targetMetric 且禁用自动度量值。"
    }
}

Get-NetIPInterface -InterfaceIndex $adapter.InterfaceIndex |
    Select-Object InterfaceAlias, InterfaceIndex, AddressFamily,
        ConnectionState, AutomaticMetric, InterfaceMetric |
    Format-Table -AutoSize
```

## 验证与回滚

运行脚本后，预期 RNDIS 的 IPv4、IPv6 `InterfaceMetric` 均为 `600`，且 `AutomaticMetric` 为 `Disabled`。检查当前默认路由和接口状态：

```powershell
Get-NetIPInterface -AddressFamily IPv4 |
    Where-Object { $_.InterfaceAlias -in '以太网 3', '以太网 4', 'WLAN' } |
    Format-Table InterfaceAlias, ConnectionState, AutomaticMetric, InterfaceMetric

Get-NetRoute -AddressFamily IPv4 -DestinationPrefix '0.0.0.0/0' |
    Format-Table InterfaceAlias, NextHop, RouteMetric, State
```

如需恢复 RNDIS 原先的固定度量值（50），在管理员 PowerShell 中执行：

```powershell
$adapter = Get-NetAdapter -IncludeHidden |
    Where-Object { $_.InterfaceDescription -eq 'Remote NDIS based Internet Sharing Device' }
foreach ($family in @('IPv4', 'IPv6')) {
    foreach ($store in @('PersistentStore', 'ActiveStore')) {
        Set-NetIPInterface -InterfaceIndex $adapter.InterfaceIndex `
            -AddressFamily $family -AutomaticMetric Disabled `
            -InterfaceMetric 50 -PolicyStore $store
    }
}
```

## `Windows`开始菜单备份文件

```powershell
%LOCALAPPDATA%\Packages\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy\LocalState\start2.bin
```