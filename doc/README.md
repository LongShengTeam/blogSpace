#1网站地址
##线上地址
http://hanf666666.top:9999/
http://hanf666666.top:9999/admin
##本地启动
http://localhost:9999/
http://localhost:9999/admin
#2项目部署
##启动
ps -ef|grep myblog_1.0.jar|awk '{print $2}'|xargs kill -9
rm -rf /export/projects/my-blog/*
 nohup java -Xms128m -Xmx128m -Xmn64m -jar /export/projects/my-blog/myblog_1.0.jar --spring.profiles.active=yun > /dev/null 2>&1 &
 nohup java -jar /export/projects/my-blog/myblog_1.0.jar --spring.profiles.active=yun > /dev/null 2>&1 &



```
http://123.56.13.226/chat
./nginx -s reload
 /export/servers/lego run \ --path /etc/lego \ --email "hanjing_xl@163.com" \ --accept-tos \ --http \ --http.webroot /var/www/html \ --domains "123.56.13.226" \ --profile shortlived


```
##项目停止
ps -ef|grep "my-blog*"|awk '{print $2}'|xargs kill -9
#3.git地址
git@github.com:LongShengTeam/blogSpace.git
ps aux --sort=-%mem | head -20


