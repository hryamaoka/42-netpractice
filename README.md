*This project has been created as part of the 42 curriculum by hyamaoka.*

# 42-netpractice

**Grade: 100/100**

## Description

NetPractice is a set of 10 networking exercises. Each level shows a small network that does not work, and the goal is to fix it by choosing IP addresses, subnet masks and routes so that the required hosts can communicate. This repository contains my exported solution for each level.

## Instructions

**Running the training interface**

1. Download the archive attached to the project page on the 42 intra and extract it.
2. Run `./run.sh` in the extracted folder. It starts a local web server and opens the interface in your browser.
3. If `run.sh` does not work, start the server manually and open the page:
   ```sh
   python3 -m http.server 49242
   # then open http://localhost:49242
   ```
4. Enter your login in the field to get your personal configuration, or use the "evaluation" tab for a random one.

**Exporting configurations**

When a level is solved, click **Get my config** to download its configuration file.

**Submission**

The 10 exported configuration files, one per level (`level1.json` ... `level10.json`), must be placed at the root of the repository, as they are here. During the defense, three random levels have to be solved within a time limit, without external tools.

## Resources

**Networking concepts studied**

- TCP/IP addressing: IPv4 addresses and the network / host parts
- Subnet masks and CIDR notation (`/24`, `255.255.255.0`), and computing network and broadcast addresses
- Private and reserved address ranges (RFC 1918, loopback `127.0.0.0/8`)
- Default gateways and routing tables, including the default route `0.0.0.0/0`
- Routers and switches, and how they connect separate networks
- The OSI model, focusing on layer 2 (switch) and layer 3 (router, IP)

**References**

- [RFC 1918 - Address Allocation for Private Internets](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 - Classless Inter-domain Routing (CIDR)](https://datatracker.ietf.org/doc/html/rfc4632)
- [Subnetwork (Wikipedia)](https://en.wikipedia.org/wiki/Subnet)
- [OSI model (Wikipedia)](https://en.wikipedia.org/wiki/OSI_model)

---

<details>
<summary>Japanese Translation (Click to expand)</summary>

*このプロジェクトは、42 のカリキュラムの一環として hyamaoka が作成しました。*

# 42-netpractice

**評価：100/100**

## 説明

NetPractice は10問のネットワーク課題です。各レベルには動かない小さなネットワークが示され、IP アドレス、サブネットマスク、ルートを設定して、指定されたホスト同士が通信できるように直します。このリポジトリには、各レベルの解答をエクスポートしたファイルが入っています。

## 使い方

**練習用インターフェースの起動**

1. 42 の intra の課題ページに添付されたアーカイブをダウンロードして展開します。
2. 展開したフォルダで `./run.sh` を実行します。ローカルの Web サーバーが起動し、ブラウザでインターフェースが開きます。
3. `run.sh` が動かない場合は、手動でサーバーを起動してページを開きます。
   ```sh
   python3 -m http.server 49242
   # http://localhost:49242 を開く
   ```
4. 欄にログイン名を入れると自分用の問題が、「evaluation」タブではランダムな問題が出ます。

**設定のエクスポート**

レベルを解いたら、**Get my config** を押して設定ファイルをダウンロードします。

**提出**

レベルごとに1つ、計10個の設定ファイル（`level1.json`〜`level10.json`）を、このリポジトリのようにルートに置きます。評価では、ランダムな3レベルを制限時間内に、外部ツールなしで解きます。

## 参考資料

**学んだネットワークの概念**

- TCP/IP のアドレス：IPv4 アドレスと、ネットワーク部・ホスト部
- サブネットマスクと CIDR 表記（`/24`、`255.255.255.0`）、ネットワークアドレスとブロードキャストアドレスの計算
- プライベート・予約済みアドレス（RFC 1918、ループバック `127.0.0.0/8`）
- デフォルトゲートウェイとルーティングテーブル、デフォルトルート `0.0.0.0/0`
- ルーターとスイッチ、別々のネットワークのつなぎ方
- OSI 参照モデル、特にレイヤー2（スイッチ）とレイヤー3（ルーター、IP）

**参考文献**

- [RFC 1918 - プライベートアドレスの割り当て](https://datatracker.ietf.org/doc/html/rfc1918)
- [RFC 4632 - CIDR](https://datatracker.ietf.org/doc/html/rfc4632)
- [サブネット（Wikipedia）](https://en.wikipedia.org/wiki/Subnet)
- [OSI 参照モデル（Wikipedia）](https://en.wikipedia.org/wiki/OSI_model)

</details>
