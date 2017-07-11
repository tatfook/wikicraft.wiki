## oauth认证
为第三方服务器提供一种安全的验证keepwork账号的机制。 OAuth的核心是用户名和密码是通过用户的电脑直接发给验证服务器的， 第三方服务器没有用户名和密码，但是却需要能够验证用户。

> 注意我们对KeepWork服务器的登录和注册等接口做了IP流量限制。 因此第三方服务器不可以直接调用登录API验证用户，会很快被封IP，所以只能通过OAuth接口验证用户。

### 申请APP
目前没有提供对外的OAuth APP 创建， 请联系KeepWork.com开发者（发Issues）

## Web应用认证流程
- 申请应用程序clientId和clientSecret
- 引导用户访问授权页面进行授权,   
  http://keepwork.com/wiki/oauth?response_type=code&client_id=1000000&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom
> response_type    默认为code   必须  
> client_id        为应用程序申请的clientId  必须  
> redirect_uri     重定向url(用户授权后会重定向到此url并携带认证code)    必须  
> 其它参数可选  
- 用户授权后,获得认证码code,通过认证code获取token
  http://keepwork.com/api/wiki/models/oauth_app/getTokenByCode?client_id=xxx&code=xxx&client_secret=xxx
> client_id      同上  
> code           认证码   
> client_secret  应用程序申请的secret  


## 可信任客户端授权(不弹浏览器的用户授权页面实现方式)
因为客户端是需要模拟Chrome浏览器的行为。 所以这里实际有2个Token和一个Code。 
- 第一个是KeepWork Token（相当于是浏览器的session）,这个Token权利很大，不可以发给第三方服务器。
- Client在向KeepWork服务器申请OAuth Code时，需要KeepWork Token。
- Client通过OAuth Code，向第三方服务器认证（此时不要发KeepWork Token给第三方服务器）. 
- 我们对第三方服务器只提供OAuth接口的登录API是可以没有IP限制的。 所以至少黑客无法不断的用一个IP去试我们的用户名和密码。
- 不要随便在第三方程序中输入用户名密码是用户的常识， 但是既然我们的需求是用户可以直接客户端登录， 那么只能靠用户去信任第三方登录器（像信任Chrome浏览器一样的信任）， 就好像有些人不信任360浏览器一样，因为原则上浏览器的开发者是可以有用户所有Token以及用户密码的。

### 基本流程
1. 客户端通过用户名密码登录keepwork获取keepwork的token
2. 客户端通过keepwork的token获取Oauth的认证码authCode
3. 客户端将authcode作为自己服务器的登录凭证，发给第三方服务器，第三方服务器通过authcode向keepwork请求认证oauth_token
4. 第三方服务器获取keepwork的认证oauth_token表明用户keepwork登录成功，可返回第三方自己的token给用户，也可以直接将TCP长连接认为已经认证（例如游戏服务器）。

### api接口
```
# 登录接口
url: http://keepwork.com/api/wiki/models/user/login
param: {
    "username":"keepwork username",
    "password":"keepwork passwork",
}
result: {
    "token":"keepwork token"
}

# 获取认证码接口
url: http://keepwork.com/api/wiki/models/oauth_app/agreeOauth
param: {
    "username":"keepwork username",
    "client_id":"oauth client id",
}
result: {
    "code":"oauth code",
}

# 获取oauth token接口
url: http://keepwork.com/api/wiki/models/oauth_app/getTokenByCode
param: {
    "code":"oauth code",
    "client_id": "oauth client id",
    "client_secret": "oauth client secret",
}
result: {
    "token":"oauth token"
}

# 获取认证用户信息
url: http://keepwork.com/api/wiki/models/user/getProfile
param:{}
result:{}
# 需设置请求头Authorization:Bearer oauthtoken
```

## 示例
```
    ```@example/js/oauth
    ```
    <!--代码实现示例参考此模块实现-->
```
## 参考
http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html

