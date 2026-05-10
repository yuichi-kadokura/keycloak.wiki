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
