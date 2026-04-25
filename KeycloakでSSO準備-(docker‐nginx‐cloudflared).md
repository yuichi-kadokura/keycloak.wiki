# Microsoft Entra ID Free（無料）を契約

https://learn.microsoft.com/ja-jp/azure/cost-management-billing/manage/microsoft-entra-id-free

クレジットカード登録が必要

# ローカルKeycloak構築

## Docker Desktop インストール

- ディレクトリ構成
```
├─docker-compose.yml
├─nginx
  └─default.conf
├─postgres
  ├─pg_hba.conf
  └─postgresql.conf
```

- docker-compose.yml
```yml
services:
  postgres:
    image: postgres:17
    container_name: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./postgres/postgresql.conf:/etc/postgresql/postgresql.conf
      - ./postgres/pg_hba.conf:/etc/postgresql/pg_hba.conf
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: password
    command: ["postgres", "-c", "config_file=/etc/postgresql/postgresql.conf"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5

  keycloak:
    image: quay.io/keycloak/keycloak:26.3.2
    container_name: keycloak
    command: start-dev
    environment:
      DEBUG: "true"
      DEBUG_PORT: "*:8787" # すべてのインターフェースで待受（重要）
      # データベース接続設定
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: password
      # 初期管理者アカウント (Keycloak 24+ の新仕様)
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
      # その他の便利な設定
      KC_LOG_LEVEL: info
      KC_METRICS_ENABLED: "true"
      KC_HEALTH_ENABLED: "true"
      # 一時的URLは起動のたびに変わるため、厳格なホストチェックをオフにする
      KC_HOSTNAME_STRICT: "false"
      # プロキシの設定
      KC_PROXY: "edge"
      KC_PROXY_HEADERS: "xforwarded"  # これを明示的に追加してください
      KC_HTTP_ENABLED : "true"
      # 開発時はテーマのキャッシュを無効化するのが鉄則
      KC_THEME_CACHE_THEMES: "false"
      KC_THEME_CACHE_TEMPLATES: "false"
    ports:
      - "8080:8080"
      - "8787:8787" # デバッグポートを公開
    volumes:
      - ./themes:/opt/keycloak/themes
    depends_on:
      postgres:
        condition: service_healthy

  nginx:
    image: nginx:latest
    container_name: nginx
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - keycloak

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    # ここで localhost ではなく nginx (サービス名) を指定します
    command: tunnel --no-autoupdate --url http://nginx:80
    depends_on:
      - nginx

volumes:
  postgres_data:
```

- nginx/default.conf

```conf
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://keycloak:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        # 【重要】これを必ず入れる
        proxy_set_header X-Forwarded-Proto https;
        
        # セッション維持のためにこれも推奨
        proxy_buffer_size 128k;
        proxy_buffers 4 256k;
        proxy_busy_buffers_size 256k;
    }
}
```

- postgres/pg_hba.conf
```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust
# IPv4 local connections:
host    all             all             127.0.0.1/32            trust
# IPv6 local connections:
host    all             all             ::1/128                 trust
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     trust
host    replication     all             127.0.0.1/32            trust
host    replication     all             ::1/128                 trust

host all all 0.0.0.0/0 md5
```

- postgres/postgresql.conf

```conf
listen_addresses = '*'
```

- 実行（-d は付けない）
```
docker compose up --build
```

- 以下のようなログを確認
```
+--------------------------------------------------------------------------------------------+
|  Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):  |
|  https://tray-kennedy-action-tba.trycloudflare.com                                         |
+--------------------------------------------------------------------------------------------+
```

## Keycloak にアクセスできること
https://tray-kennedy-action-tba.trycloudflare.com

