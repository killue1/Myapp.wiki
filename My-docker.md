--------------------------------使用方式----------------------------------------------
ssh输入
sudo su
#一键安装DOCKER
curl -sSL https://get.docker.com | sh

#拉取容器并运行
docker run -d --name v2ray --restart always -p 443:443 -p 80:80 -v $HOME/.caddy:/root/.caddy pengchujin/v2ray_ws:0.08 yourdomain.com testv2ray 608c5d42-fbb4-49b0-be72-53c65ba82401 && sleep 3s && sudo docker logs v2ray


上面红字改为你的域名（重要），绿字为节点标签。
蓝字为UUID，可以到https://1024tools.com/uuid  随机生成


启动好后手机v2ray客户端扫一扫即可访问Google；

-----------------------完--------------------------------


https://www.cnblogs.com/liufengchun/p/9830379.html

https://github.com/pengchujin/v2rayDocker

https://yeasy.gitbooks.io/docker_practice/install/ubuntu.html