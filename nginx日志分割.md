# 1.编写切割日志脚本
新建文件cut_log.sh
```
#!/bin/bash  
LOGS_PATH = /usr/local/nginx/logs
YESTERDAY = $(date -d "yesterday" +%Y-%m-%d)
mv ${LOGS_PATH}/access.log ${LOGS_PATH}/access_${YESTERDAY}.log
mv ${LOGS_PATH}/error.log ${LOGS_PATH}/error_${YESTERDAY}.log
#向Nginx主进程发送USR1信号，重新打开日志文件  
kill -USR1 $(cat /usr/local/nginx/logs/nginx.pid)
#gzip ${LOGS_PATH}/acces`s`_${YESTERDAY}.log
#gizp ${LOGS_PATH}/error_${YESTERDAY}.log
```
###### ps:USR1通常被用来通知应用程序重载配置文件；例如：向Nginx服务器发送一个USR1信号将导致以下步骤的发生：停止接受新的连接，等待当前连接停止，重新载入配置文件，重新打开日志文件，重启服务器，从而实现平滑的更改。
----
# 2.设置定时任务
配置crontab
```
#每晚的0点做日志切割
0 0 * * * root /usr/local/nginx/logs/cut_log.sh
```
