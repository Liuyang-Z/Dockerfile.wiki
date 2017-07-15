Welcome to the Dockerfile wiki!

## WebServer 如何排错

通过命令 `docker run -ti -v /data/website:/data -p 80:80 -p 443:443 --name webserver yangzl/webserver:latest` 创建并运行容器后可能由于您使用的配置文件的错误导致程序不能正常运行。

这是您可以进入webserver容器内运行下面命令：
```bash
# /usr/local/nginx/sbin/nginx -t
```
看是否显示配置文件错误的提示，如果没问题则返回如下：
```bash
root@46ca268caba4:/# /usr/local/nginx/sbin/nginx -t
nginx: the configuration file /usr/local/nginx/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx/conf/nginx.conf test is successful
```
如果提示错误，则可以根据错误信息查找相关资料，将配置文件修改正确即可。若您发现容器程序有些许问题，可以通过工单（issues)进行反馈。