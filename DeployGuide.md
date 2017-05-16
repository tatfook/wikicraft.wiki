## Deploy Guide
## 服务器配置
### nginx配置
```
server {
        listen 80;
        server_name dev.keepwork.com *.dev.keepwork.com;

        location / {
                proxy_pass http://127.0.0.1:8900;
                include proxy_params;
        }
}

server {
        listen 80;
        server_name test.keepwork.com *.test.keepwork.com;

        location / {
                proxy_pass http://127.0.0.1:8099;
                include proxy_params;
        }
}

server {
        listen 80;
        server_name ~.*;

        if ($host = "www.keepwork.com") {
                rewrite ^(.*) http://keepwork.com$1 permanent;
        }

        location / {
                proxy_pass http://127.0.0.1:8088;
                include proxy_params;
        }
}
```

### webserver secret配置(文件路径:/www/wiki/helpers/config.page)
```
KEEPWORK["config"] = {
    -- key is env name
    -- 默认配置 
    ["default"] = {
        -- 第三方服务配置
        ["threeService"] = {
            ["qq"] = {
                ["client_secret"] = "qq_client_secret",
            },
            ["github"] = {
                ["client_secret"] = "github_client_secret",
            },
            ["xinlangweibo"] = {
                ["client_secret"] = "xinlangweibo_client_secret",
            },
            ["gitlab"] = {
                ["host"] = "gitlab_host",
                ["token"] = "gitlab_token",
            },
        }
    },
    -- 测试环境配置
    ["test"] = {

    }
}

```
**clientID的配置在前端app.js文件配置，均采用标准的oauth2认证，详细配置参考相关代码**

## 启动服务器
目前在252上运行了3个KeepWork WebServer，分别为keepwork.com(正式环境), test.keepwork.com(测试环境), dev.keepwork.com(开发环境)
正式与测试环境基本一致且需要打包，开发环境不需要打包用于程序开发，可以建立sftp链接，上传文件到dev环境相关位置进行调试开发。 
```bash
## 进入项目根目录
cd /root/wikicraft/
## 打包前端代码
./start.sh build
## 重启开发与测试环境
./start.sh restart
## 如需更新到正式环境， 则手动重启正式环境
./start.sh restart rls
```

## 日志
- nginx日志: `/var/log/nginx`
- keepwork.com日志: `/root/wikicraft/rls_log.log`
- test.keepwork.com日志:`/root/wikicraft/test_log.log`
- dev.keepwork.com日志:`/root/wikicraft/dev_log.log`

## GitLab 数据源规则


## Server Usage
- 121.14.117.251    os.keepwork.com （测试）
- 121.14.117.252    *.keepwork.com
- 121.14.117.253    git.keepwork.com
- 121.14.117.228    centOS
- 121.14.117.229    centOS
- 121.14.117.230    centOS
