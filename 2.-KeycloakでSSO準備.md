# Microsoft Entra ID Free（無料）を契約

https://learn.microsoft.com/ja-jp/azure/cost-management-billing/manage/microsoft-entra-id-free

クレジットカード登録が必要

# ローカルKeycloak構築

## Docker Desktop インストール

- docker-compose.yml

```yml
services:
  postgres:
    image: postgres:17
    container_name: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: password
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
      # ホスト名
      # KC_HOSTNAME: "https://tray-kennedy-action-tba.trycloudflare.com"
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
volumes:
  postgres_data:
```

- 実行
```
docker compose up -d --build
```

# cloudflared インストール
- トンネリングツール
cloudflared をダウンロードしてインストール
mac も可能
（ユーザー登録不要）

## cloudflared の実行
管理者で以下を実行
```
cloudflared tunnel --url http://localhost:8080

+--------------------------------------------------------------------------------------------+
|  Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):  |
|  https://tray-kennedy-action-tba.trycloudflare.com                                         |
+--------------------------------------------------------------------------------------------+
```

## docker-compose.yml 修正

```yml
  keycloak:
    environment:
      # ホスト名
      KC_HOSTNAME: "https://tray-kennedy-action-tba.trycloudflare.com"
```

## Keycloakビルド・再起動
```
docker compose up -d --build
```

## Keycloak にアクセスできること
https://tray-kennedy-action-tba.trycloudflare.com

