Welcome to the DouBanFMApi wiki!

* 这里所列的api都是基于豆瓣FM客户端抓包而来, 这里只是拿出来作为学习研究, 不得用于商业行为...

* 豆瓣FM改版前的api整理, 我之前也是用的这里的,[传送门](https://github.com/zonyitoo/doubanfm-qt/wiki/%E8%B1%86%E7%93%A3FM-API)

## 登录接口

* URL: `https://www.douban.com/service/auth2/token`

* Method: `POST`

* Arguments: 

    * `apikey`: `02646d3fb69a52ff072d47bf23cef8fd`

    * `client_id`: `02646d3fb69a52ff072d47bf23cef8fd`

    * `client_secret`: `cde5d61429abcd7c`

    * `udid`: `b88146214e19b8a8244c9bc0e2789da68955234d`
      
    * `douban_udid`: `b635779c65b816b13b330b68921c0f8edc049590`

    * `device_id`: `b88146214e19b8a8244c9bc0e2789da68955234d`

    * `grant_type`: `password`

    * `redirect_uri`: `http://www.douban.com/mobile/fm`
    
    * `username`: `用户帐号`
    
    * `password`: `明文密码`

* Header: `Content-Type: application/x-www-form-urlencoded`

* Response ( `application/json` )

登录成功（`r`的值为`0`）

```json
{
    "access_token": "21a0867e86f16fb464e1937b94d44f1w",
    "douban_user_id": 145636941,
    "douban_user_name": "xxxx",
    "expires_in": 7775999,
    "refresh_token": "77bc1538a652d3b867343fa9f2f87b18"
}
```


在获得`access_token`和`expire`后，保存起来，`expire` 应该是默认的90天的过期时间, 在使用获取歌曲列表、红心等API时，需要在相应的请求header里面添加`Authorization`字段，对应的值是`Bearer `+ `access_token`， 注意`Bearer`后面是有空格的，例如 `Bearer 21a0867e86f16fb464e1937b94d44f1w`。
