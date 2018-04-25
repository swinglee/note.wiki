# 1.编写切割日志脚本
`#!/bin/bash`
`LOGS_PATH = /usr/local/nginx/logs`
`YESTERDAY = $(date -d "yesterday" +%Y-%m-%d)`
`mv ${LOGS_PATH}/access.log ${LOGS_PATH}/access_${YESTERDAY}.log`
`mv ${LOGS_PATH}/error.log ${LOGS_PATH}/error_${YESTERDAY}.log`
# 向Nginx主进程发送USR1信号，重新打开日志文件  
`kill -USR1 $(cat /usr/local/nginx/logs/nginx.pid)`
`#gzip ${LOGS_PATH}/access_${YESTERDAY}.log`
`#gizp ${LOGS_PATH}/error_${YESTERDAY}.log`
