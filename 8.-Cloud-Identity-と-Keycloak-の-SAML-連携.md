# Google Cloud Console

https://console.cloud.google.com/

# Cloud Identity の SAML 連携

## 1. 事前準備：エンドポイントの確定

SAML 連携では「お互いの URL」を正確に登録し合う必要があります。

- Keycloak SP Entity ID: https://<DOMAIN>/realms/<REALM_NAME>
- Keycloak ACS URL: https://<DOMAIN>/realms/<REALM_NAME>/broker/google/endpoint
- Google IdP Entity ID: https://accounts.google.com/o/saml2?idpid=xxxxxxx（Google 側で発行されます）

Tip: ローカル環境で検証する場合、Google 側から Keycloak への POST 送信を受け取るため、ngrok 等で取得したパブリックな HTTPS URL を <DOMAIN> に使用してください。

## 2. Google Cloud Identity (IdP) 側の設定

Google 管理コンソールで Keycloak を「SAML アプリ」として登録します。

- https://admin.google.com/

1. アプリの作成:
    - 管理コンソール ＞ アプリ ＞ ウェブアプリとモバイルアプリ ＞ アプリを追加 ＞ カスタム SAML アプリの追加。
2. IdP メタデータの取得:
    - 「メタデータをダウンロード」 をクリックして XML ファイルを保存します。これが Keycloak 設定のすべてになります。
3. SP 詳細の入力:
    - ACS の URL: 上記の Keycloak ACS URL を入力。
    - エンティティ ID: 上記の Keycloak SP Entity ID を入力。
    - 名前 ID の形式: EMAIL に設定。
4. 属性マッピング:
    - Primary Email → email
    - First Name → firstName
    - Last Name → lastName

    （これらをマップしておくと、Keycloak 側でユーザー名が自動保管されます）
5. 有効化:
   - アプリのステータスを 「オン（全員）」 に設定します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/3e9a6be1-d3f4-44fe-8c34-65f0b0149d72" />

<img alt="image" src="https://github.com/user-attachments/assets/f04ca727-6ed7-4581-b1df-ee509e799864" />

<img alt="image" src="https://github.com/user-attachments/assets/00c208aa-05e1-4b3c-b7d4-48201803dadb" />

<img alt="image" src="https://github.com/user-attachments/assets/f876def9-3db7-4920-85a8-aa34213e6bcb" />

- ダウンロードした XML をもとに Keycloak の ID プロバイダーを設定する
- 以下を入力
  - ACS の URL
    - ID プロバイダーの Redirect URI
  - エンティティ ID
    - ID プロバイダーの Service provider entity ID
- ※ NameID policy format は Email になっているはず（Email で紐づけするので変更しないこと）

<img alt="image" src="https://github.com/user-attachments/assets/c7b6eafe-e90d-4072-904f-7e8ee4fb4162" />

<img alt="image" src="https://github.com/user-attachments/assets/2dd87ccb-e684-4440-b250-8360c69cf1d2" />

<img alt="image" src="https://github.com/user-attachments/assets/e5329491-083a-4d23-94b0-8cb7d1b58ed9" />

<img alt="image" src="https://github.com/user-attachments/assets/e550d248-dc2d-4d60-8ece-120ccb3d04eb" />

<img alt="image" src="https://github.com/user-attachments/assets/a0ce327b-9933-416b-8176-981a71b90716" />

</details>


## 4. 検証の実施とトラブルシューティング

設定が完了したら、Keycloak のログイン画面で「google」ボタンをクリックします。

よくあるエラーとチェックポイント

| 現象 | 原因と対策 |
|-|-|
|Google 側でエラー 403 (app_not_configured) | Google 側で SAML アプリのステータスが「オン」になっていないか、エンティティ ID が不一致。|
| Keycloak で "Invalid Request" | Keycloak の Alias と、Google 側に設定した ACS URL のパスが一致しているか確認。|
| 署名検証エラー (Signature validation failed) | Google のメタデータに含まれる証明書が、Keycloak の Identity Provider 設定に正しく反映されているか確認。|
| 無限ループ / ログイン後に戻らない | RelayState が正しく処理されているか確認。Keycloak 側で HTTP-POST バインディングが優先されているかチェック。|

# SAML アサーションのサンプル

<details>

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<saml2p:Response xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol"
    Destination="https://ahoworld.com/realms/test/broker/cloud-identity-sp/endpoint"
    ID="_13511a5d913cb62c53efc52f19e1e813" InResponseTo="ID_13ecfbbf-cfd3-440b-b45f-85a6a5cc711a"
    IssueInstant="2026-04-26T00:11:18.888Z" Version="2.0">
    <saml2:Issuer xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
        https://accounts.google.com/o/saml2?idpid=C023yh3uo</saml2:Issuer>
    <saml2p:Status>
        <saml2p:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success" />
    </saml2p:Status>
    <saml2:Assertion xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion"
        ID="_0bcc2da59198190d2a8c0a893f7b8ba6" IssueInstant="2026-04-26T00:11:18.888Z" Version="2.0">
        <saml2:Issuer>https://accounts.google.com/o/saml2?idpid=C023yh3uo</saml2:Issuer>
        <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
            <ds:SignedInfo>
                <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" />
                <ds:Reference URI="#_0bcc2da59198190d2a8c0a893f7b8ba6">
                    <ds:Transforms>
                        <ds:Transform
                            Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature" />
                        <ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                    </ds:Transforms>
                    <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256" />
                    <ds:DigestValue>ZNh65FGACmLZwV2EFdgrqxmpiryYbGbr+cklhakLZL0=</ds:DigestValue>
                </ds:Reference>
            </ds:SignedInfo>
            <ds:SignatureValue>D6zH+LzQ5iF+YiaHw...</ds:SignatureValue>
            <ds:KeyInfo>
                <ds:X509Data>
                    <ds:X509SubjectName>ST=California,C=US,OU=Google For Work,CN=Google,L=Mountain
                        View,O=Google Inc.</ds:X509SubjectName>
                    <ds:X509Certificate>MIIDdDCCAlygAwI...</ds:X509Certificate>
                </ds:X509Data>
            </ds:KeyInfo>
        </ds:Signature>
        <saml2:Subject>
            <saml2:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
                yuichi.kadokura@ahoworld.com</saml2:NameID>
            <saml2:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
                <saml2:SubjectConfirmationData
                    InResponseTo="ID_13ecfbbf-cfd3-440b-b45f-85a6a5cc711a"
                    NotOnOrAfter="2026-04-26T00:16:18.888Z"
                    Recipient="https://ahoworld.com/realms/test/broker/cloud-identity-sp/endpoint" />
            </saml2:SubjectConfirmation>
        </saml2:Subject>
        <saml2:Conditions NotBefore="2026-04-26T00:06:18.888Z"
            NotOnOrAfter="2026-04-26T00:16:18.888Z">
            <saml2:AudienceRestriction>
                <saml2:Audience>https://ahoworld.com/realms/test</saml2:Audience>
            </saml2:AudienceRestriction>
        </saml2:Conditions>
        <saml2:AuthnStatement AuthnInstant="2026-04-25T12:28:45.000Z"
            SessionIndex="_0bcc2da59198190d2a8c0a893f7b8ba6">
            <saml2:AuthnContext>
                <saml2:AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:unspecified</saml2:AuthnContextClassRef>
            </saml2:AuthnContext>
        </saml2:AuthnStatement>
    </saml2:Assertion>
</saml2p:Response>
```

</details>
