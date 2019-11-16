*  V2ray  wiki
* https://toutyrater.github.io/ 

*  V2ray  配置自动生成页面
* https://intmainreturn0.com/v2ray-config-gen/
* https://www.aioscn.com/internet/v2raytbcb.html
* http://www.xuxiaobo.com/?p=5509
http://csuncle.com/2019/06/05/v2ray%E5%9F%BA%E4%BA%8Ecaddy%E7%9A%84VMESS-WS-TLS-Website-CDN%E8%B1%AA%E5%8D%8E%E9%85%8D%E7%BD%AE/

GCP环境（谷歌VPS）
http://www.alaya.moe/472  
blog
* https://233v2.com/post/5/

* 安装LNMP脚本
* oneinstack.com

* nginx 配置自动生成页面
* https://nginxconfig.io/    

---
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/tracyone/v2ray.fun/master/install.sh)"
这个有点坑，因为V2Ray需要root权限来执行，但是sudo没有v2ray安装目录的执行路径，因此要添加一下。
输入：
sudo vi /etc/sudoers
找到
Defaults secure_path = /sbin:/bin:/usr/sbin:/usr/bin这一行，按i进入编辑模式，把这行修改为：
Defaults secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin，按esc推出编辑模式，然后输入:wq!保存退出。

---
curl -O https://raw.githubusercontent.com/atrandys/v2ray-ws-tls/master/v2ray_ws_tls.sh && chmod +x v2ray_ws_tls.sh && ./v2ray_ws_tls.sh

安装BBR加速，指向下面命令

cd /usr/src && wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
注意在弹出的安装界面首先选择1，安装BBR内核,安装过程可能时间较长,耐心等待。

安装完成后会提示重启VPS,输入Y，然后回车，确认重启。然后等待几分钟，再使用xshell连接vps（连接方法是点软件上打开，找到之前保存的连接，然后点连接）登陆后执行下列命

cd /usr/src && ./tcp.sh
在弹出安装界面,输入5,然后回车，使用BBR魔改版加速，等待安装完成提示bbr启动成功即可。

自动生成证书
https://github.com/Neilpang/acme.sh/wiki/%E8%AF%B4%E6%98%8E

BBR
https://github.com/cx9208/bbrplus