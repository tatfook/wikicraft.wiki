## Deploy Guide

## 启动服务器
目前在252上运行了3个KeepWork WebServer. 
```bash
cd /root/wikicraft/
## restart test | dev
./start restart
## restart release version
./start restart rls
```

## 日志
- nginx: `/var/log/nginx`
- keepwork release: `/root/wikicraft/rls_log.log`

## GitLab 数据源规则


## Server Usage
- 121.14.117.251    os.keepwork.com （测试）
- 121.14.117.252    *.keepwork.com
- 121.14.117.253    git.keepwork.com
- 121.14.117.228    centOS
- 121.14.117.229    centOS
- 121.14.117.230    centOS
