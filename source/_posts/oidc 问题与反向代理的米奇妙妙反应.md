---
title: oidc 问题与反向代理的米奇妙妙反应
date: 2026-11-15 11:26:21
tags:
  - oidv
  - 反向代理
---

## oidc 问题与反向代理的米奇妙妙反应

![image\.png](https://picgocloud.com/m/8prdf4vz/c3f6060b-7c8c-4197-a9ee-55e040bc61ad.png)

朋友写了一个 OIDC， 接入校园认证系统，我寻思把我的项目也加上 OIDC。把所有的配置都填好了之后却发现用不了，跳转 ODIC 的时候显示错误

起初我以为是配置填错了，于是去文档查看，排查半天发现没问题啊

但是所幸 OIDC 客户端部署在我的服务器上的，所以我直接杀到服务器看后台日志是什么

```YAML
[oidc-op] authorization.error {
  error: 'invalid_redirect_uri',
  description: "redirect_uri did not match any of the client's registered redirect_uris",
  detail: undefined,
  status: 400,
  clientId: 'client__05H9LKI7Ounsxd_bTdg9U5c',
  grantType: undefined,
  endpoint: 'authorization'
}
[oidc-op] provider renderError {
  error: 'invalid_redirect_uri',
  error_description: "redirect_uri did not match any of the client's registered redirect_uris",
  state: 'bafAq8HZf0nomW114P3PIb3e0PyOdiE_D9br-G8ebvI=',
  iss: '***'
}
[oidc-op] Managed OIDC profile active: only controlled, allowlisted clients are supported; this deployment is not a general-purpose open ecosystem OP.
[oidc-op] authorization.error {
  error: 'invalid_redirect_uri',
  description: "redirect_uri did not match any of the client's registered redirect_uris",
  detail: undefined,
  status: 400,
  clientId: 'client__05H9LKI7Ounsxd_bTdg9U5c',
  grantType: undefined,
  endpoint: 'authorization'
}
[oidc-op] provider renderError {
  error: 'invalid_redirect_uri',
  error_description: "redirect_uri did not match any of the client's registered redirect_uris",
  state: 'i4GBVc85OP972KPeElxwIvGaER8ANISI8I3D0qzx4yg=',
  iss: '***'
}
[oidc-op] authorization.error {
  error: 'invalid_redirect_uri',
  description: "redirect_uri did not match any of the client's registered redirect_uris",
  detail: undefined,
  status: 400,
  clientId: 'client__05H9LKI7Ounsxd_bTdg9U5c',

```

可以看到clientId是没问题的，error是invalid\_redirect\_uri，但是这是什么位置出了问题呢？



这个时候ai给了我新的解答思路：后端发送的 redirect\_uri 与要求不一致，因为我的所有的项目地址都是经过了反向代理清洗请求头的。于是

```YAML
curl.exe -s -D - -o NUL "https://*.*.*/oauth2/authorization/cqut"
```

检查获取回应，发现发送的请求中的响应头果然是ip地址而不是我的域名

这个简单，我将我的 ip 地址添加到 redirect\_uri 就行了，但是

![PixPin\_2026\-12\-13\_15\-39\-16\.png](https://picgocloud.com/m/8prdf4vz/e663c7fc-4d79-406a-96a6-dc4cb49528b2.png)