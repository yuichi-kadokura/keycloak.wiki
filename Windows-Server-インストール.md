# 概要
- Active Directoryを検証するためローカルの仮想環境（Hyper-V）上に Windows Server の評価版をインストールします。

# Hyper-V の有効化
1. コントロールパネルの [Windows 機能の有効化または無効化] を検索して開きます。
2. リストの中から [Hyper-V] を探し、チェックを入れます。
    - Hyper-V プラットフォーム と Hyper-V 管理ツール の両方にチェックが入っていることを確認してください。
3. [OK] をクリックし、ファイルの適用が終わるまで待ちます。
4. [今すぐ再起動] をクリックして PC を再起動します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/10b9a1d3-82f1-4886-b128-9023ad52a40d" />

</details>

# 仮想スイッチの作成
1. Hyper-V マネージャーの [仮想スイッチ マネージャー] を開きます（右側の操作ペイン）。
2. [新しい仮想ネットワーク スイッチ] を選択します。
3. タイプ（外部）を選択して [仮想スイッチの作成] をクリック。
4. 名前を付けます（例：AD-Testing-Switch）。
5. 使用する物理 LAN カード（イーサネットや Wi-Fi）を指定します。
6. [OK] を押して適用します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/3c95f909-492a-446f-98fb-a9d77d539e62" />

<img alt="image" src="https://github.com/user-attachments/assets/d45575e9-0199-40e4-ae65-5e20f7de15ba" />

<img alt="image" src="https://github.com/user-attachments/assets/5103dcd0-4306-41ea-9f04-73173eefbbc3" />

<img alt="image" src="https://github.com/user-attachments/assets/5ea80be1-dc57-41df-9fad-a0a5bf1f0589" />

</details>

# VM の作成

## 1. 仮想マシン新規作成ウィザードの開始
1. Hyper-V マネージャー を開きます。
2. 右側の「操作」ペインで、[新規] ＞ [仮想マシン] をクリックします。
3.「開始する前に」という画面が出たら、そのまま [次へ] を押します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/38796f99-1f22-4b39-8769-dfb058040ed0" />

<img alt="image" src="https://github.com/user-attachments/assets/69e3c9fb-772b-4190-ae76-2cc38c61bebb" />

<img alt="image" src="https://github.com/user-attachments/assets/1e17c5eb-57dd-41cf-b327-d11b96e1b4d1" />

</details>

## 


# VM 側の IP アドレスを確認・設定する
VM を起動し、サインインします。外部スイッチの場合、通常はルーターから自動的に IP が割り振られます。
1. VM 内で PowerShell を開き、ipconfig を実行します。
2. IPv4 アドレス をメモします（例: 192.168.1.50）。
3.注意: AD 連携を検証する場合、後でこのアドレスを「固定 IP」にする必要がありますが、まずは疎通確認のために自動取得のままで進めます。



# 評価版 ISO の入手
Microsoft が提供している Windows Server Evaluation を使用します。180 日間フル機能が使えます。
- 対象: Windows Server 2022 または 2025
- 入手先: [Microsoft Evaluation Center](https://www.microsoft.com/ja-jp/evalcenter/download-windows-server-2022)
- 選択: ISO ダウンロード を選択して、インストールメディアを落とします。