SSR搭建

 

一、准备好你的服务器，确认账号（一般是root）和密码，系统建议Centos7 ×64

二、手机用juicessh连接服务器，教程如下

#juicessh使用教程

           (1）进入juicessh

           (2）点上侧连接

           (3）点右下角+

           (4）昵称随意，类型SSH，地址你的服务器ip，端口默认22不变（映射端口和自设端口除外）

           (5）认证选新建

           (6）昵称随意，用户名一般为root，密码填你的服务器密码

           (7）√

           (8）√

           (9）点你设置的配置，如无昵称就是以服务器ip命名

           (10）如无意外，这时就自动登陆服务器了，如果提示你输入密码，再输一遍就行了，输入后记得点保存

           (11）进入服务器后，就可以运行代码了，本机键盘手打或者复制粘帖均可

 

三、电脑用xshell连接服务器，教程如下

#xshell使用教程

           (1）进入xshell

           (2）点左上角文件

           (3）点新建

           (4）名称随意，协议SSH，主机你的服务器IP，端口默认22不变（映射端口和自设端口除外）

           (5）确定

           (6）选中设置的配置双击打开

           (7）提示输入账号和密码，输入后记得点保存

   (8）进入服务器后，就可以运行代码了，本机键盘手打或者复制粘帖均可

四、进入服务器后，就可以运行SSR代码了

1.     执行以下命令:
wget --no-check-certificate https://freed.ga/github/shadowsocksR.sh;bash shadowsocksR.sh
如提示:
wget :com.m.and not found
请执行:
yum install wget -y
然后按提示操作即可!

2. 到这里一个能科学上网的服务器就搭建完成了，大家下载SSR客户端连接就能科学上网,可是网速虽然可以，但是youtube只能流畅的看720P, 如果你的目标是1080P，请继续往下看!



 

五、SSR常用命令

#SSR常用命令

   启动：/etc/init.d/shadowsocks start
   停止：/etc/init.d/shadowsocksstop
   重启：/etc/init.d/shadowsocksrestart
   状态：/etc/init.d/shadowsocksstatus

六、 SSR修改密码、配置多端口

#SSR修改密码、配置多端口教程

    (1）输入vi /etc/shadowsocks.json
   (2）按“i”进入编辑模式，编辑如下

 

{

   "server": "0.0.0.0",

   "server_ipv6": "::",

   "local_address": "127.0.0.1",

   "local_port": 1081,

   "port_password":{

        "端口1":"密码1",

        "端口2":"密码2",

        "端口3":"密码3",

        "端口4":"密码4"

   },

   "timeout": 120,

   "udp_timeout": 60,

   "method": "chacha20",

   "protocol": "auth_sha1_compatible",

   "protocol_param": "",

   "obfs": "http_simple_compatible",

   "obfs_param": "",

   "dns_ipv6": false,

   "connect_verbose_info": 0,

   "redirect": "",

   "fast_open": false,

   "workers": 1

 

} 

(3）按esc返回，输入:wq回车保存

(4）输入/etc/init.d/shadowsocks restart重启ssr

(5）如不能联网，则关闭防火墙（逐条输入）

      service iptables restart

      service iptables stop

      chkconfig iptables off


七、SSR提速, 锐速（仅支持KVM,Xen,vmare架构）

1)由于锐速对内核要求严格，所以要先更换内核, 一键更换内核脚本（Vultr需先执行此脚本）

wget-N --no-check-certificate https://freed.ga/kernel/ruisu.sh && bashruisu.sh
脚本执行过程中，请勿进行任何操作。待服务器重启后，重新连接安装锐速即可。
2).锐速安装脚本
wget -N --no-check-certificatehttps://github.com/91yun/serverspeeder/raw/master/serverspeeder.sh &&bash serverspeeder.sh

备用脚本:
wget -N --no-check-certificate https://raw.githubusercontent.com/91yun/serverspeeder/master/serverspeeder-all.sh&& bash serverspeeder-all.sh

锐速成功截图

 

八、锐速常用命令

启动：/serverspeeder/bin/serverSpeeder.shstart

停止：/serverspeeder/bin/serverSpeeder.shstop

状态：serviceserverSpeeder status

检查是否有appex0模块：lsmod