## oauth认证
提供一种安全的keepwork账号登录登录第三方程序机制

## 认证流程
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

## 示例
```
    ```@example/js/oauth
    ```
    <!--代码实现示例参考此模块实现-->
```
## 参考
http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html

