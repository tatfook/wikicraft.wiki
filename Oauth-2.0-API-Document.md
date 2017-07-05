+ [开始接入](#开始接入)
  - [Keepwork Oauth2.0 接口介绍](#keepwork-oauth20-%E6%8E%A5%E5%8F%A3%E4%BB%8B%E7%BB%8D)
  - [接入流程](#接入流程)
+ [开发指南](#开发指南)
  - [接口域名说明](#接口域名说明)
  - [服务器接入](#服务器接入)
  - [网站接入](#网站接入)
  - [Paracraft客户端接入](#Paracraft客户端接入)

***



# 开始接入

## Keepwork Oauth2.0 接口介绍
相比严格审核的Keepwork普通接口，Keepwork Oauth2.0 可为第三方服务商提供一套更为**安全的账号验证机制**和更多的**接口操作频率**。
> 注：直接调用普通接口，现会受到Keepwork的严格限制，如：IP流量限制、每个IP每5分钟不能注册接口50次。如果第三方服务商使用普通接口登录，可能会出现IP被封的情况。

## 接入流程
1.【申请接入】[点击此链接](https://github.com/tatfook/wikicraft/issues/415) 在底部留言申请，我们将会尽快处理你的需求。  
2.审核通过后，申请人/申请组织将收到一份含有client_id和client_secret的机密邮件。  
3.用户通过 Keepwork Oauth2.0 验证流程图，如下：  
![](https://user-images.githubusercontent.com/3422640/27845721-33eb6126-6164-11e7-9c18-5b911e95b844.png)

* 用户通过客户端登录keepwork获取keepwork token
* 客户端使用keepwork token换取OAuthCode
* 客户端将OAuthCode发给第三方服务器
* 第三方服务器返回OAuthToken和第三方服务器Token给客户端，也可以直接将TCP长连接认证（例如游戏服务器）。

4.第三方服务器通过OAuthCode换取OAuthToken的流程，如下：
![](https://user-images.githubusercontent.com/3422640/27846227-1faa3c4c-6168-11e7-8a15-e253222cfdfa.png)
* 客户端将OAuthCode发送过第三方服务器
* 第三方服务器通过OAuthCode和AccessToken换取OAuthToken
* 第三方服务器将OAuthToken保存在数据库，并返回给客户端

***



# 开发指南

## 接口域名说明
keepwork 开放平台接口域名  
keepwork接口使用http协议，其域名为 _api.keepwork.com_



## 服务器接入
### 获取AccessToken
accessToken是Keepwork的全局唯一接口调用凭据。开发者需要进行妥善保存。accessToken的存储至少要保留512个字符空间。accessToken的有效期目前为2个小时，需定时刷新，重复获取将导致上次获取的accessToken失效。

接口调用请求说明

    http请求方式: GET
    http://api.keepwork.com/wiki/token?grant_type=client_credential&client_id=CLIENT_ID&client_secret=CLENT_SECRET

参数说明

    |参数           |是否必须|说明
    |grant_type    |是     |获取accessToken填写clientCredential
    |client_id     |是     |第三方服务商唯一凭证
    |client_secret |是     |第三方服务商唯一凭证密钥，即client_secret

返回说明  
正常情况下，Keepwork会返回下述JSON数据包给第三方服务商：

    {"accessToken":"ACCESS_TOKEN","expiresIn":7200}


### 获取OAuthToken

oauthToken是用户在第三方服务器的唯一凭据，用户通过第三方服务商调用Keepwork开放接口，需要使用此凭证。

接口调用请求说明：

    http请求方式：GET
    http://keepwork.com/api/wiki/models/oauth_app/getTokenByCode?client_id=xxx&code=xxx&client_secret=xxx

参数说明：

    |参数           |是否必须|说明
    |code          |是     |在网站或客户端获取的OAuthToken
    |client_id     |是     |第三方服务商唯一凭证
    |client_secret |是     |第三方服务商唯一凭证密钥，即client_secret



## 网站接入

### Keepwork登录流程，如下：
![](https://user-images.githubusercontent.com/3422640/27847646-76180812-6171-11e7-842c-982609da6d20.png)

### 获取OAuthCode
开发者可以在第三方网站在前端页面发起访问此接口，获取OAuthCode凭证后换取OAuthToken

接口调用请求说明：

    http请求方式：GET
    http://api.keepwork.com/wiki/oauth?response_type=code&client_id=YOURS&redirect_uri=YOURS

参数说明：

    |参数           |是否必须|说明
    |response_type |是     |填code
    |client_id     |是     |为应用程序申请的client_id
    |redirect_uri  |是     |Keepwork通过GET方式携带OAuthCode参数重定向至第三方服务商认证的页面(URL)



## Paracraft客户端接入
