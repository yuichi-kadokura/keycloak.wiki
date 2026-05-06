# IdP レルム
## IdP メタデータ取得
- Realm settings > General
- SAML 2.0 Identity Provider Metadata リンクを右クリックして保存

# SP レルム
## ID プロバイダー作成
- Identity providers > Add provider > SAML v2.0
- 以下を入力
  - Alias : dummy-idp
  - Use entity descriptor : オフ
  - Import config from file : IdP メタデータを指定
  - NameID policy format : Email （Email で紐づけする場合）
  - First login flow orverride : first login auto link （別途作成した自動リンクの認証フロー）

## SP メタデータ取得
- SAML 2.0 Service Provider Metadata リンクを右クリックして保存

# IdP レルム
## クライアント作成
- Clients > Import client
- SP メタデータを指定

## ユーザー作成・テスト
- IdP, SP ともユーザー作成、メールアドレスを合わせる
- IdP 側にはパスワードを設定
- SP のログイン画面からSSOできること
