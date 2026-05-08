# 概要
account-console を IdP-Initiated の検証用アプリとするために、2 つのドメインで 1 つの認証要求サーバーとなるように設定します。

## Nginx 設定
- 特定のパスをリダイレクトする
- default.conf
```
    location /xxx/hr {
        return 302 https://example.com;
    }
```

## hosts 設定
```
127.0.0.1 local.dev.example.com
```

## account-console 設定
- Settings
  - Root URL : `http://local.dev.example.com:8080/`
  - Valid redirect URIs
    - `http://localhost:8080/*`
    - `http://local.dev.example.com:8080/*`
  - Web origins
    - `http://local.dev.example.com:8080`
    - または
    - `+`
