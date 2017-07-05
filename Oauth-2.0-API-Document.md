+ 开始接入
  - Keepwork接口介绍
  - 接入流程
+ 开发指南
  - Paracraft客户端接入
  - Web端接入

***

# 开始接入
## Keepwork Oauth2.0 接口介绍
相比严格审核的Keepwork普通接口，Keepwork Oauth2.0 可为第三方服务商提供一套更为**安全的账号验证机制**和更多的**接口操作频率**。
> 注：直接调用普通接口，现会受到Keepwork的严格限制，如：IP流量限制、每个IP每5分钟不能注册接口50次。如果第三方服务商使用普通接口登录，可能会出现IP被封的情况。

## 接入流程
1.【申请接入】[点击此链接](https://github.com/tatfook/wikicraft/issues/415) 在底部留言申请，我们将会尽快处理你的需求。  
2.用户通过 Keepwork Oauth2.0 验证流程图，如下：  
![](https://user-images.githubusercontent.com/3422640/27845721-33eb6126-6164-11e7-9c18-5b911e95b844.png)

* 用户通过客户端登录keepwork获取keepwork token
* 客户端使用keepwork token换取OAuthCode
* 客户端将OAuthCode发给第三方服务器
* 第三方服务器返回OAuthCode和第三方服务器token给用户，也可以直接将TCP长连接认为已经认证（例如游戏服务器）。

3.第三方服务器通过OAuthCode换取OAuthToken的流程，如下：


***

# 开发指南
## Paracraft客户端接入

## Web端接入
