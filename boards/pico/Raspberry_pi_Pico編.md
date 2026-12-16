<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:～)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# Raspberry pi Pico 開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | Raspberry Pi Pico W / Raspberry Pi Pico 2 W |
| 開発言語 | C / C++（発展：MicroPython） |
| IDE・ツール | Visual Studio Code（v1.x.x）<br>Raspberry Pi Pico 拡張機能（v0.x.x）<br>Tera Term（v5.7.1）<br>Zadig（v2.x ※Pico W のみ） |
| SDK・ライブラリ | Raspberry Pi Pico SDK（v2.x.x）<br>FreeRTOS（v11.x.x） |
| 開発 PC の OS | Windows 11 24H2 |
| 最終検証日 | 2026/11/27 |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | 2026/11/27 | 安田 創 | 新規作成 |
| 0.2 | 2026/11/27 | 安田 創 | 第 0 章を追加 |
| 0.3 | 2026/11/27 | 安田 創 | 第 1 章を追加 |
| 0.4 | 2026/11/30 | 清水 玖也 | 第 2 章を追加 |
| 0.5 | 2026/12/1 | 安田 創 | 第 3 章を追加 |
| 0.6 | 2026/12/1 | 飯笹 良太 | 第 4 章を追加 |
| 0.7 | 2026/12/9 | 清水 玖也 | 第 6 章を追加 |
| 0.8 | 2026/12/9 | 安田 創 | 第 9 章 9.1 ~ 9.2 節を追加 |
| 0.9 | 2026/12/9 | 清水 玖也 | 第 9 章 9.3 ~ 9.6 節を追加 |
| 0.10 | 2026/12/10 | 安田 創 | 第 5 章を追加 |
| 0.11 | 2026/12/11 | 安田 創 | 全体の体裁修正 |
| 0.12 | 2026/12/11 | 安田 創 | 第 0 章を修正 |
| 0.13 | 2026/12/14 | 安田 創 | 第 3 章を修正 |
| 0.14 | 2026/12/14 | 安田 創 | 第 1 章を修正 |
| 0.15 | 2026/12/14 | 安田 創 | 第 2 章を修正 |
| 0.16 | 2026/12/15 | 清水 玖也 | 第 9 章 9.7 ~ 9.10 節を追加 |
| 0.17 | 2026/12/15 | 清水 玖也 | 第 7 章を修正 |
| 0.18 | 2026/12/15 | 清水 玖也 | 第 8 章を修正 |

---

## 0. 概要

### 0.1 この手順書でできること

本手順書は、**Raspberry Pi Pico W** および **Raspberry Pi Pico 2 W** を対象とした、C/C++ 言語による組込み開発の環境構築から実機での動作確認・デバッグまでの一連の手順をまとめたものです。なお、本手順書に記載しているコードはすべて C 言語で記述されています。

本手順書では、以下の開発作業を体験できます。

- **開発環境の構築**: Visual Studio Code（VS Code）と公式拡張機能を用いた C/C++ ビルド環境のセットアップ
- **プロジェクトの作成とビルド**: 対象ボード（Pico W / Pico 2 W）に合わせた新規プロジェクトの作成とビルド
- **基本機能の実装（RTOS なし）**: LED 点滅（題材 1）、ボタン入力（題材 2）、UART 出力（題材 3）、タイマ割込み（題材 4）の実装と実機での動作確認
- **マルチタスクの実装（FreeRTOS）**: FreeRTOS の導入・設定、および複数タスク（題材 5）、タスク間通信（題材 6）の実装
- **実機デバッグとログ確認**: Raspberry Pi デバッグプローブを用いた書込み、ブレークポイント・ステップ実行、変数・レジスタ確認、およびシリアルターミナルでの UART ログ確認
- **MicroPython による開発（発展）**: MicroPython 環境の構築と基本題材（題材 1 ～ 4）の実装・デバッグ

> 注意: 作業中にエラーや想定と異なる動作が発生した場合は、[7. トラブルシューティング](#7-トラブルシューティング) を参照して切り分けを行うこと。

---

### 0.2 必要な機材

開発および実機検証を進めるにあたり、以下の機材を準備してください。

| 品名 | 数量 | 備考 |
|---|---|---|
| Raspberry Pi Pico W / Pico 2 W | 1 台 | プログラムを実行・検証する対象ボード |
| Raspberry Pi デバッグプローブ | 1 台 | プログラム書込み、デバッグ、UART ログ確認に使用 |
| USB ケーブル（データ通信対応） | 2 本 | ボード側は USB Micro-B（PC 側は Type-A / Type-C など環境に合わせて用意）<br>対象ボード用とデバッグプローブ用に各 1 本ずつ使用 |
| ブレッドボード・ジャンパ線 | 1 式 | 外部部品の接続や回路配線に使用 |
| タクトスイッチ | 1 個 | ボタン押下に使用 |

---

### 0.3 前提知識・事前準備

本手順書を進めるにあたり、押さえておきたい基礎知識と事前に用意しておく環境、および主な専門用語を以下にまとめます。  
未完了の項目がある場合は、先に該当する手順書を参照して準備を整えてください。

#### 0.3.1 前提とする基礎知識

- **Windows の基本操作**: ファイルの作成・移動やフォルダ構成の確認はエクスプローラーで行い、シリアルポート（COM ポート）の確認はデバイスマネージャー、コマンド実行はコマンドプロンプトで行う。
- **C/C++ 言語の基礎文法**: 変数や関数の定義、条件分岐・繰り返し、およびヘッダファイル（`.h` / `.hpp`）とソースファイル（`.c` / `.cpp`）の役割分担をもとにコードを読み書きする。
- **Pico W / Pico 2 W の基本仕様**: 対象ボードには RP2040 搭載の **Pico W** と RP2350 搭載の **Pico 2 W** がある。書込みモード切替に使う BOOTSEL ボタン、デバッグ接続に使う SWD 端子、入出力に使う GPIO ピンを備えている。

#### 0.3.2 主な用語の解説

手順書内に出てくる主な用語・略語の意味は以下の通りです。

| 用語 | 概要 |
|---|---|
| **Pico W** | Raspberry Pi Pico W 単体を指す表記（RP2040 搭載ボード） |
| **Pico 2 W** | Raspberry Pi Pico 2 W 単体を指す表記（RP2350 搭載ボード） |
| **対象ボード** | Pico W と Pico 2 W の両方をまとめて指す用語 |
| **シリアルターミナル** | PC とマイコンをシリアル通信でつなぎ、文字データの送受信やログの表示を行う画面・ツール |
| **UART** | マイコンと外部機器・PC 間で文字やデータを逐次送受信するシリアル通信方式 |
| **.uf2** | マイコンへ書き込むためのファームウェア・プログラム用ファイル形式。対象ドライブへコピーして書き込める |
| **RTOS** | リアルタイム OS。決められた時間条件やタスクの優先度に従って処理を管理・実行する OS |

#### 0.3.3 事前準備（環境・ツール）

- **Visual Studio Code（VS Code）のインストール**: 最新版の VS Code が開発用 PC にインストール済みであること

---

## 1. 開発環境構築

本章では、対象ボード開発に必要なソフトウェア（シリアルターミナル・VS Code 拡張機能）およびドライバのインストールを行います。

---

### 1.1 ツールのインストール

#### 1.1.1 Tera Term のインストール

本節では、PC と対象ボードをシリアル通信で接続し、データの送受信や確認をするために使用する Tera Term のインストール手順を記載する。  
なお、Tera Term が PC にインストールされていない場合のみ、本節の手順を実施すること。

1. 下記のリンクより、Tera Term 公式 GitHub にアクセスする。<br>
   [Tera Term 公式 GitHub](https://github.com/TeraTermProject/teraterm/releases)<br>
2. <b>On this page</b> の最新版（例として本手順書作成時の最新版である <b>5.7.2</b> ）をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermPage.png" width="600"><br>
3. <b>Assets</b> タブから最新版のインストーラ（例として本手順書作成時の最新版である <b>teraterm-5.7.2-x64.exe</b> ）をダウンロードする。<br>
   <img src="images/p1/p1_1_TeraTermDownLoad.png" width="600"><br>
4. ダウンロードしたインストーラを開く。<br>
   <img src="images/p1/p1_1_TeraTermDownLoadSelect.png" width="600"><br>
5. 「インストールモードの選択」画面が開いたら、<b>現在のユーザー用にインストール(M)(推奨)</b> を選択する。<br>
   <img src="images/p1/p1_1_TeraTermInstallMode.png" width="300"><br>
6. 「セットアップに使用する言語の選択」画面が開いたら、インストール中に利用する言語として <b>日本語</b> を選択し、「OK」をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermSetupLanguageSelect.png" width="300"><br>
7. 「使用許諾契約書の同意」画面が開いたら、<b>同意する(A)</b> を選択する。<br>
   <img src="images/p1/p1_1_TeraTermLicense.png" width="300"><br>
8. <b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermLicenseNext.png" width="300"><br>
9. 「インストール先の指定」画面が開いたら、<b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermInstallLocate.png" width="300"><br>
10. 「コンポーネントの選択」画面が開いたら、<b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermComponent.png" width="300"><br>
11. 「言語の選択」画面が開いたら、<b>日本語(J)</b> を選択する。<br>
   <img src="images/p1/p1_1_TeraTermLangugae.png" width="300"><br>
12. <b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermComponentNext.png" width="300"><br>
13. 「スタートメニューフォルダーの指定」画面が開いたら、<b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermStartMenu.png" width="300"><br>
14. 「追加タスクの選択」画面が開いたら、<b>次へ(N)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermAddTask.png" width="300"><br>
15. 「インストールの準備完了」画面が開いたら、<b>インストール(I)</b> をクリックする。<br>
   <img src="images/p1/p1_1_TeraTermSetupOK.png" width="300"><br>



> 確認: 「Tera Term セットアップウィザードの完了」が表示されれば成功。  
> <img src="images/p1/p1_1_TeraTermInstallOK.png" width="300">  

#### 1.1.2 VS Code 拡張機能のインストール

本節では、VS Code 上で対象ボードのプロジェクト作成やビルド、デバッグを行うために使用する公式拡張機能 **Raspberry Pi Pico** のインストール手順を記載する。

1. VS Code を起動する。
2. 左側のアクティビティバーにある「拡張機能」アイコンをクリックする。  
   ![拡張機能アイコン押下](images/p1/p1_1_VSCode_Extensions.png)
3. 検索ボックスに `Raspberry Pi Pico` と入力する。  
   ![検索ボックス](images/p1/p1_1_VSCode_Search.png)  
4. 発行元が **raspberry-pi** となっている **Raspberry Pi Pico** を選択する。  
   ![拡張機能選択](images/p1/p1_1_VSCode_Choose.png)  
5. 「インストール」ボタンをクリックする。  
   ![インストールボタン押下](images/p1/p1_1_VSCode_Marketplace.png)

> 確認: インストール完了後、左側のアクティビティバーに Raspberry Pi のアイコンが表示されれば成功。  
> ![Raspberry Pi アイコン表示](images/p1/p1_1_VSCode_InstallCheck.png)

> 注意: 拡張機能のインストール後、必要なツールや SDK の自動ダウンロードがバックグラウンドで実行される場合がある。画面右下の通知が消えるまで待つこと。また、同名の非公式拡張機能と間違えないよう、発行元が **raspberry-pi** であることを必ず確認すること。

---

### 1.2 ドライバのインストール

使用する対象ボードによって、ドライバインストールの要否が異なります。

- **Pico W を使用する場合**: Windows 環境で USB 通信・書込みを行うため、**Zadig** を用いてドライバをインストールする（以下の手順を実施する）。
- **Pico 2 W を使用する場合**: Windows 標準ドライバで動作するため、本節の作業は**不要**。「1.3 インストールできたことの確認」へ進むこと。

1. 下記のリンクより、Zadig 公式サイトにアクセスする。  
   [Zadig 公式サイト](https://zadig.akeo.ie/)  
   ![Zadig 公式サイト](images/p1/p1_2_zadig_site.png)
2. ページ内の **Download** 欄から最新版の **Zadig x.x** をダウンロードする（例として本手順書作成時の最新版である **Zadig 2.9** を使用する）。  
   ![Zadig ダウンロードリンク](images/p1/p1_2_zadig_download.png)
3. Pico W 本体の **BOOTSEL ボタン** を押下したまま、USB ケーブルで PC と接続する。
4. PC に接続したら、**BOOTSEL ボタン** から指を離す。
5. ダウンロードした **Zadig x.x** をダブルクリックする。  
   ![Zadig 実行ファイル選択](images/p1/p1_2_zadig_DownlaodSelect.png)
6. 「ユーザーアカウント制御」画面が表示されたら、管理者権限で実行する。
7. Zadig が起動したら、メニューバーの **Options** をクリックする。  
   ![Options メニュー選択](images/p1/p1_2_zadig_options.png)
8. **List All Devices** をクリックしてチェックを入れる。  
   ![List All Devices 選択](images/p1/p1_2_zadig_list_all.png)
9. 上部のプルダウンメニューをクリックし、**RP2 Boot（Interface 1）** を選択する。  
   ![RP2 Boot (Interface 1) 選択](images/p1/p1_2_zadig_device.png)
10. 赤枠の右側にある上下矢印をクリックし、最新のドライバ（例として本手順書作成時の最新版である `WinUSB（v6.1.7600.16385）` ）を選択する。  
    ![WinUSB ドライバ選択](images/p1/p1_2_zadig_winusb.png)
11. 赤枠内の **Install Driver**（すでにドライバが入っている場合は **Reinstall Driver**）をクリックする。  
    ![Install Driver ボタン押下](images/p1/p1_2_zadig_install.png)  

> 確認: 「The driver was installed successfully.」のダイアログが表示されれば成功。  
> ![ドライバインストール完了画面](images/p1/p1_2_zadig_ok.png)

---

### 1.3 インストールできたことの確認

ここまでの手順で必要なツールと環境が正しくセットアップできているかを確認します。

1. Windows のスタートメニューから **Tera Term** を起動する。  
2. 起動ダイアログが表示されたら、「キャンセル」をクリックして閉じる。  
   ![Tera Term 起動確認](images/p1/p1_3_TeraTermCheck.png)
3. VS Code を開き、左側のアクティビティバーにある **Raspberry Pi のアイコン** をクリックする。  
   <img src="images/p1/p1_3_VSCode_RaspberryPiOpen.png" width="250">

> 確認:
> - 手順 2 にて、Tera Term が正常に起動し、ダイアログを閉じられること。
> - 手順 3 にて、VS Code のサイドバーに Raspberry Pi 拡張機能メニューが表示されること。  
>    <img src="images/p1/p1_3_VSCode_RaspberryPiCheck.png" width="250">
---

## 2. シリアルターミナルの使い方
本章ではシリアルターミナルの使い方を説明する。
<br>本手順書においては、シリアルターミナルとして「Tera Term」を使用する。

### 2.1 使用するツールと接続方法
本節では、Tera Term とマイコンその接続方法を説明する。
<br>接続方法は二種類あり、任意の接続方法で接続する。

#### 2.1.1 USB 経由の接続

| 必要な機材 | 概要 |
|:-|:-|
| USB ケーブル（黒） | 対象ボードと PC を接続する。 |

1. マイコンと PC を USB ケーブルで接続する。
2. Tera Term を起動する。
3. シリアル欄をクリックする。
	<br><img src="./images/p1/p1_2.3_TeraTerm_Serial_Check.png">
4. 該当するポートを選択する。
	<br><img src="./images/p1/p1_2_TeraTerm_init.png">
	- **COM ポート番号の確認方法**
	<br>COMポート番号は、デバイスマネージャーを開きながら対象機器の USB ケーブルを抜き差しすることで確認できる。
	<br><img src="./images/p1/p1_2_DeviceManager_SerialPort.png">

>確認：選択したポート番号が画像の位置に表示されていたら成功
>	<br><img src="./images/p1/p1_2.3_TeraTerm_Connect_Check.png">

#### 2.1.2 デバッグプローブ経由の接続

| 必要な機材 | 概要 |
|:-|:-|
| デバッグプローブ | 対象ボードから UART 通信を行うため使用する。 |
| USB ケーブル（白） | デバッグプローブと PC を接続する。 |
| USB ケーブル（黒） | 通信には不要だが、通電のため PC と接続する。 |

1. 対象ボードとデバッグプローブを画像のように接続する。
	<br><img src="./images/p1/p1_2_DebugProbe_UART_Connection.png" width="300">
2. マイコンと PC を、USB (黒) で接続する。
3. デバッグプローブと PC を、USB (白) で接続する。
4. Tera Term を起動する。
5. シリアル欄をクリックする。
	<br><img src="./images/p1/p1_2.3_TeraTerm_Serial_Check.png">
6. 該当するポートを選択する。
	<br><img src="./images/p1/p1_2_TeraTerm_init.png">
	- **COM ポート番号の確認方法**
	<br>COM ポート番号は、デバイスマネージャーを開きながら対象機器の USB ケーブルを抜き差しすることで確認できる。
	<br><img src="./images/p1/p1_2_DeviceManager_SerialPort.png">

>確認：選択したポート番号が画像の位置に表示されていたら成功
>	<br><img src="./images/p1/p1_2.3_TeraTerm_Connect_Check.png">

### 2.2 通信設定
本節では、Tera Term でシリアル通信を行う際の設定方法を示す。

1. Tera Term の設定タブより「シリアルポート」を選択する。
	<br><img src="./images/p1/p1_2_TeraTerm_SerialPort_Config1.png" width="300">

2. 設定画面で画像のように設定値を入力する。
	<br><img src="./images/p1/p1_2_TeraTerm_SerialPort_Config2.png"> 

>確認：[2.3 動作確認](#23-動作確認)が実施できれば成功

### 2.3 動作確認
[4.3 題材3:UART出力](#43-題材3uart出力)の実施を、シリアルターミナル接続の動作確認とする。  

## 3. プロジェクト作成

本章では、VS Code の公式拡張機能（Raspberry Pi Pico）を用いて、対象ボード用の新規 C/C++ プロジェクトを作成する手順と、生成されるフォルダ・ファイルの構成について説明します。

---

### 3.1 新規プロジェクトの作成

本節では、VS Code 上で新規 C/C++ プロジェクトを作成する手順を記載する。

1. VS Code を起動する。  
2. 左側のアクティビティバーにある **Raspberry Pi** のアイコンをクリックする。  
   <img src="images/p3/p3_1_pico_icon.png" alt="Raspberry Pi アイコン選択" width="600">  
3. サイドバーの **Project** メニューから **New C/C++ Project** をクリックする。  
   <img src="images/p3/p3_1_new_project.png" alt="New C/C++ Project 選択" width="600">  
4. プロジェクト作成画面が開いたら、**Name** に任意のプロジェクト名（半角英数字）を入力する。  
   <img src="images/p3/p3_1_project_name.png" alt="プロジェクト名入力" width="600">  
5. **Board type** のプルダウンから、使用する対象ボードを選択する。  
   - **Pico W を使用する場合**: **Pico W** を選択する。  
   - **Pico 2 W を使用する場合**: **Pico 2 W** を選択する。  
   <img src="images/p3/p3_1_board_select.png" alt="ボード選択画面" width="600">  
6. **Location** の「Change」をクリックし、プロジェクトを保存するフォルダを選択する。  
   <img src="images/p3/p3_1_location.png" alt="保存先フォルダ選択" width="600">  
7. **Features** 欄で、各題材で指定されたオプションにチェックを入れる。  
   <img src="images/p3/p3_1_features.png" alt="オプション選択欄" width="600">  
8. **Create** ボタンをクリックする。  
   <img src="images/p3/p3_1_create_btn.png" alt="Create ボタン押下" width="600">  

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `CMakeLists.txt` やソースファイル（`.c` / `.cpp`）が生成されていれば成功  
> ![プロジェクト生成完了画面](images/p3/p3_1_project_created.png)

> 注意:
> * **ボード間の互換性について**: Pico W（RP2040）と Pico 2 W（RP2350）は搭載されている対象ボードのアーキテクチャが異なるため、プロジェクトの互換性はない。**Pico W では Pico 2 W 用のプロジェクトは動作せず、Pico 2 W でも Pico W 用のプロジェクトは動作しない**ため、必ず手元のボードと一致する **Board type** を選択すること。
> * **文字種・パスについて**: プロジェクト名（**Name**）や保存先パス（**Location**）には、全角文字（日本語）や半角スペースを含めないこと。ビルドエラーの原因となる。
> * **初回作成時の待ち時間**: 初回作成時は SDK やビルドツールの初期化に数分かかる場合があるため、画面右下の通知が消えるまで待つこと。

---

### 3.2 設定項目一覧
プロジェクト作成画面で設定する全項目の役割は以下の通りです。  

<details>
<summary>New C/C++ Project の設定項目一覧（クリックして詳細を表示）</summary>

#### Basic Settings（基本設定）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Name** | プロジェクト名（半角英数字のみ。全角や半角スペースは不可） | 題材ごとに指定する名称 |
| **Example（ボタン）** | 公式のサンプルプロジェクトからベースを選択するボタン | クリック不要（空のプロジェクトから作成） |
| **Board type** | 開発対象の対象ボードを選択するプルダウン | 手元のボード（**Pico W** または **Pico 2 W**）を選択 |
| **Architecture（Pico 2）** | **Pico 2 W** 選択時に有効となる CPU アーキテクチャ（ARM / RISC-V）の選択 | デフォルト（**ARM**）のまま |
| **Location（Change ボタン）** | プロジェクトフォルダの保存先パスを指定するボタン | 任意の作業フォルダ（全角・半角スペース不可） |
| **Select Pico SDK version** | 使用する Raspberry Pi Pico SDK のバージョン選択 | デフォルト（インストール済みの最新版）のまま |

#### Features（ハードウェア機能・周辺機器）

※ チェックを入れた機能のライブラリが `CMakeLists.txt` に自動で追加されます（本手順書では未チェックのまま作成します）。

| 項目名 | 内容 |
|---|---|
| **SPI** | SPI（Serial Peripheral Interface）通信ライブラリを有効化 |
| **I2C interface** | I2C（Inter-Integrated Circuit）通信ライブラリを有効化 |
| **UART** | ハードウェア UART 通信の制御ライブラリを有効化 |
| **PIO interface** | プログラマブル I/O（PIO）制御ライブラリを有効化 |
| **DMA support** | ダイレクトメモリアクセス（DMA）転送ライブラリを有効化 |
| **HW interpolation** | ハードウェア補間器（Interpolator）ライブラリを有効化 |
| **HW watchdog** | ハードウェアウォッチドッグタイマ（WDT）ライブラリを有効化 |
| **HW timer** | ハードウェアタイマ・アラーム制御ライブラリを有効化 |
| **HW clocks** | システムクロック制御ライブラリを有効化 |

#### Stdio support（標準入出力設定）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Console over UART** | `printf` などの標準出力を UART ピン経由で出力する設定 | 題材 3（UART 出力）などで使用 |
| **Console over USB（disables other USB use）** | `printf` などの標準出力を USB ケーブル経由で PC に出力する設定 | 題材 1 などで使用 |

#### Code generation options（コード生成オプション）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Run the program from RAM rather than flash** | プログラムをフラッシュメモリではなく RAM 上に配置して実行する設定 | 未チェック（フラッシュ実行） |
| **Use project name as entry point file name** | メインのソースファイル名を `main.c` ではなく `<プロジェクト名>.c` にする設定 | チェックあり（デフォルト） |
| **Generate C++ code** | メインのソースファイルを C（`.c`）ではなく C++（`.cpp`）として生成する設定 | C++ で記述する場合にチェックを入れる |
| **Enable C++ RTTI（Uses more memory）** | C++ の実行時型情報（`dynamic_cast` や `typeid`）を有効化（メモリ消費増） | 未チェック（必要時のみ有効化） |
| **Enable C++ exceptions（Uses more memory）** | C++ の例外処理（`try` / `catch`）を有効化（メモリ消費増） | 未チェック（必要時のみ有効化） |

#### Pico wireless options（無線チップ・オンボード LED 設定）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **None** | 無線機能およびオンボード LED 制御ライブラリを使用しない設定 | オンボード LED や無線を使わない題材で選択 |
| **Pico W onboard LED** | オンボード LED（無線チップ経由）を制御するためのライブラリを有効化 | 題材 1（LED 点滅）などで選択 |
| **Polled lwIP** | ポーリング方式の TCP/IP ネットワークスタック（lwIP）を有効化 | 本手順書では使用しない |
| **Background lwIP** | バックグラウンド（割込み）方式の TCP/IP ネットワークスタック（lwIP）を有効化 | 本手順書では使用しない |

#### Debugger（デバッガ設定）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **DebugProbe（CMSIS-DAP）[Default]** | Raspberry Pi デバッグプローブ（USB 接続）を使用する設定 | **こちらを選択（デフォルト）** |
| **SWD（Pi host, on Pi 5 it requires Linux Kernel >= 6.6.47）** | Raspberry Pi 本体の GPIO ピンから直接 SWD デバッグを行う設定 | 選択しない |

#### CMake Tools（拡張機能連携）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Enable CMake-Tools extension integration** | VS Code の CMake Tools 拡張機能との連携を有効化する設定 | 未チェック（デフォルト） |

#### 画面下部の操作ボタン

| ボタン名 | 役割 |
|---|---|
| **Show（Hide） Advanced Options** | 高度なビルドオプション（コンパイラ設定など）の追加表示・非表示を切り替え |
| **Cancel** | プロジェクト作成を中止して画面を閉じる |
| **Create** | 入力・選択した設定内容で新規プロジェクトを生成する |

</details>

---

## 4. コーディング・ビルド・書込み（RTOS なし）

<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->
プロジェクト作成後、以下の題材 1 ～ 4 を元に、プロジェクトの作成から対象ボードへの書込みを実際に実施する。  
  
各題材のプログラムについては Raspberry Pi 公式の [Hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html) を参照。

### 4.1 題材 1: LED 点滅
#### 4.1.1 題材 1 で作成するもの
題材 1 では対象ボード上にあるオンボード LED を点滅させるプログラムを作成する。

#### 4.1.2 配線 
対象ボードと機材は以下の表に対応した接続を行う。  
配線をする場合、下図の配線図を参照して行うこと。

| 用途 | 対象ボード側 | つなぎ先 |
|---|---|---|
| LED | オンボード LED（無線チップ側） | 配線なし |
| ボタン | GP14 | タクトスイッチを通して GND へ接続 |
| UART 送信 | GP0（TX） | デバッグプローブ「U」の RX |
| UART 受信 | GP1（RX） | デバッグプローブ「U」の TX |
| GND | GND ピン | デバッグプローブ「U」の GND |
| デバッグ | DEBUG 端子（SWCLK・GND・SWDIO） | デバッグプローブの「D」 |  

  <details>
  <summary>配線図（クリックして詳細を表示）</summary> 

  <br><img src="./images/p2/p2_4_design.png"  style="border: 1px solid black;" alt="p2_4_design.png"> 

  </details>

#### 4.1.3 題材 1 のプロジェクト作成
題材 1 を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  

- Console over USB  
  <details>
  <summary>参照画像（クリックして詳細を表示）</summary> 
  下図赤枠の箇所にチェックを入れる。  

  ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

  </details> 
- Pico W onboard LED  
  <details>
  <summary>参照画像（クリックして詳細を表示）</summary> 
  下図赤枠の箇所にチェックを入れる。  
  
  ![p2_4_pro_d1_2.png](./images/p2/p2_4_pro_d1_2.png) 

  </details> 

#### 4.1.4 コーディング
題材 1 の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更する。

<details>
<summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

`[プロジェクト名].c` ファイル内のコードを以下の内容に変更する。

```c
#include <stdio.h>
#include "pico/stdlib.h"       // Pico SDKの基本機能を使用するためのヘッダ
#include "pico/cyw43_arch.h"   // CYW43チップ（オンボードLED）の制御用ヘッダ

int main(void)
{
    // CYW43チップを初期化する
    // 初期化に失敗した場合はプログラムを終了する
    if (cyw43_arch_init()) {
        return -1;
    }

    // LEDの点滅処理を繰り返す
    while (true) {

        // オンボードLEDを点灯させる（1：点灯）
        cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, 1);

        // 500ミリ秒（0.5秒）待機する
        sleep_ms(500);

        // オンボードLEDを消灯させる（0：消灯）
        cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, 0);

        // 500ミリ秒（0.5秒）待機する
        sleep_ms(500);
    }

    return 0;
}
```

</details>

#### 4.1.5 ビルド  
コーディング後、以下の手順でビルドを行う。

1. VS Code の画面下部にある **compile ボタン** をクリックする。
2. ターミナルに「**ターミナルはタスクで再利用されます、閉じるには任意のキーを押してください。**」と表示されることを確認する。
3. ターミナルの右枠にある **Compile Project** にチェックマークがついていることを確認する。

> 確認: `build` フォルダに `[プロジェクト名].uf2` ファイルが存在していれば成功。

参照画像
<details>
<summary>Compile ボタンと Compile Project の確認（クリックして詳細を表示）</summary>  

![p2_4_comp.png](./images/p2/p2_4_comp.png)  
</details>

<details>
<summary>ビルド後に生成される [プロジェクト名].uf2 ファイル（クリックして詳細を表示）</summary>
<br><img src="./images/p2/p2_4_uf2.png"  style="border: 1px solid black;" alt="p2_4_uf2.png">  
</details>

#### 4.1.6 書込み  
ビルド完了後、対象ボードに `[プロジェクト名].uf2` ファイルを書き込む必要がある。  
書込み方法は 3 種類存在するため、以下にその手順を記載する。  
また、いずれの方法でも同様の結果を得られるため、書込みを行う場合は任意の 1 つを選択して実施すること。  
  
- USB 接続による書込み（ドライブにコピー）
1. 対象ボードの **BOOTSEL ボタン** を押下しながら USB ケーブル（黒）で PC に接続する。
2. ドライブが認識されたら **BOOTSEL ボタン** を離す。
3. `build` フォルダにある `[プロジェクト名].uf2` ファイルをコピーする。
4. 認識したドライブの直下にファイルをペーストする。
  > 確認: ペースト後、ドライブが切断されれば成功。

  参照画像
    <details>
    <summary>USB ケーブル（黒）接続で認識されるドライブ（クリックして詳細を表示）</summary>
    ※ Pico W ではドライブ名は **RPI-RP2**  
      Pico 2 W ではドライブ名は **RP2350**
    <br><img src="./images/p2/p2_4_drive.png"  style="border: 1px solid black;" alt="p2_4_drive.png">  
    </details>

  <details>
  <summary>認識したドライブの直下にファイルをコピー（クリックして詳細を表示）</summary> 
  <br><img src="./images/p2/p2_4_drive_copy.png"  style="border: 1px solid black;" alt="p2_4_drive_copy.png">  
  </details>  

- picotool による書込み（USB 経由）
1. 対象ボードの **BOOTSEL ボタン** を押下しながら USB ケーブル（黒）で PC に接続する。
2. ドライブが認識されたら **BOOTSEL ボタン** を離す。
3. VS Code の画面下部にある **Run ボタン** をクリックする。
> 確認: 手順実施後、ターミナルの右枠にある **Run Project** にチェックマークがついていれば成功。

  参照画像
  <details>
  <summary>Run ボタンと Run Project の確認（クリックして詳細を表示）</summary> 
    <br><img src="./images/p2/p2_4_run.png"  alt="p2_4_run.png">  
  </details>  

- デバッグプローブによる書込み（SWD 経由）
1. デバッグプローブと PC を USB ケーブル（白）で接続する。
2. 対象ボードと PC を USB ケーブル（黒）で接続する。
3. VS Code の左側にあるアクティビティバーから、**Raspberry Pi Pico** をクリックする。
4. 表示されるメニューから **Flash Project（SWD）** を実行する。
> 確認: 手順実施後、ターミナルの右枠にある **Flash** にチェックマークがついていれば成功。

  参照画像
  <details>
  <summary>Flash Project と Flash の確認（クリックして詳細を表示）</summary> 
    <br><img src="./images/p2/p2_4_Flash.png"  alt="p2_4_Flash.png">  
  </details>  



#### 4.1.7 動作確認
書込みを実施後、対象ボードのオンボード LED が 0.5 秒の間隔で点滅していることを確認する。

### 4.2 題材 2: ボタン入力
#### 4.2.1 題材 2 で作成するもの
題材 2 では、対象ボードのタクトスイッチを押下すると、オンボード LED が点灯するプログラムを作成する。

#### 4.2.2 配線 
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、ビルドを行う。

#### 4.2.3 題材 2 のプロジェクト作成
題材 2 を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  

- Console over USB
    <details>
    <summary>参照画像（クリックして詳細を表示）</summary> 
    赤枠の箇所にチェックを入れる。  

    ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

    </details>

#### 4.2.4 コーディング  
題材 2 の動作に必要なファイルの詳細を記載する。
作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更する。

<details>
<summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

`[プロジェクト名].c` 内のコードを以下に変更する。

```c
#include "pico/stdlib.h"       // GPIOや時間管理など、Pico SDKの基本機能
#include "pico/cyw43_arch.h"   // Pico W / Pico 2 WのオンボードLEDを制御する機能
#include "hardware/sync.h"     // 割込みの一時停止・再開に使用する機能

// ボタンを接続するGPIO番号
const uint BUTTON_PIN = 14;

// チャタリングを除去するための待ち時間（20ミリ秒）
const uint32_t DEBOUNCE_TIME_US = 20000;

 
//割込み処理とメイン処理で共有する変数
//volatileを付けることで、コンパイラによる最適化を制限する

//ボタンの状態変化が発生したことをメイン処理に通知する
volatile bool button_changed = false;

// 最後にボタンの割込みが発生した後の経過時間を記録
volatile uint32_t interrupt_time = 0;


// GPIO割込み発生時に呼び出されるコールバック関数
void gpio_callback(uint gpio, uint32_t events)
{
    // 対象のGPIO以外から割込みが発生した場合は処理しない
    if (gpio != BUTTON_PIN) {
        return;
    }

    // ボタンの状態が変化したことをメイン処理に通知する
    button_changed = true;

    // 割込みが発生した時刻を記録する
    // チャタリング中は割込みが複数回発生するため、最後に発生した時刻が更新される
    interrupt_time = time_us_32();
}


int main(void)
{
    // CYW43チップを初期化する
    if (cyw43_arch_init()) {
        return -1;
    }

    // 起動時にオンボードLEDを消灯する
    cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, 0);

    // ボタン用GPIOを初期化する
    gpio_init(BUTTON_PIN);

    // GPIOを入力モードに設定する
    gpio_set_dir(BUTTON_PIN, GPIO_IN);

    // 内部プルアップ抵抗を有効にする
    // ボタン未押下：HIGH
    // ボタン押下中：LOW（ボタンをGNDに接続する場合）
    gpio_pull_up(BUTTON_PIN);

    // GPIOの立ち下がり・立ち上がりの両方で割込みを有効にする
    // FALL：HIGHからLOW（ボタンを押下したとき）
    // RISE：LOWからHIGH（ボタンを離したとき）
    gpio_set_irq_enabled_with_callback(
        BUTTON_PIN,
        GPIO_IRQ_EDGE_FALL | GPIO_IRQ_EDGE_RISE,
        true,
        &gpio_callback
    );

    // 現在のボタン状態を保持する変数
    // false：未押下、true：押下中
    bool button_pressed = false;

    // メインループ
    while (true) {

        // 割込み処理によってボタンの状態変化が通知された場合
        if (button_changed) {

            // 割込みを一時停止する
            // 割込み処理とメイン処理が共有変数を同時に変更することを防ぐ
            uint32_t irq_state = save_and_disable_interrupts();

            // 最後の割込み発生から20ミリ秒以上経過したか確認する
            // チャタリングが収まるまで状態の確定を待つ
            if ((uint32_t)(time_us_32() - interrupt_time)
                >= DEBOUNCE_TIME_US) {

                // GPIOの現在の状態を読み取る
                // LOWなら押下中、HIGHなら未押下
                bool current_state = (gpio_get(BUTTON_PIN) == 0);

                // 状態変化の通知を解除する
                button_changed = false;

                // 割込みを再開する
                restore_interrupts(irq_state);

                // 前回確定した状態と現在の状態を比較する
                if (current_state != button_pressed) {

                    // ボタンの状態を更新する
                    button_pressed = current_state;

                    // ボタンを押下している間はLEDを点灯し、
                    // 離している間はLEDを消灯する
                    cyw43_arch_gpio_put(
                        CYW43_WL_GPIO_LED_PIN,
                        button_pressed
                    );
                }

            } else {
                // 20ミリ秒経過していない場合は、
                // チャタリングが収まっていないと判断して割込みを再開する
                restore_interrupts(irq_state);
            }
        }

        // メインループ内でほかに処理がない場合の補助関数
        tight_loop_contents();
    }

    return 0;
}
```

</details>

#### 4.2.5 ビルド  
[4.1.5 ビルド](#415-ビルド) の項目を参照し、ビルドを行う。

#### 4.2.6 書込み  
[4.1.6 書込み](#416-書込み) の項目を参照し、ビルドを行う。

#### 4.2.7 動作確認  
書込み実行後、タクトスイッチを押下するとオンボード LED が点灯し、離すと消灯することを確認する。

### 4.3 題材 3: UART 出力
#### 4.3.1 題材 3 で作成するもの
UART を利用してシリアルターミナルにボタンを押下した回数をメッセージ出力するプログラムを作成する。

#### 4.3.2 配線 
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、ビルドを行う。

#### 4.3.3 題材 3 のプロジェクト作成
題材 3 を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  

- Console over UART
    <details>
    <summary>参照画像（クリックして詳細を表示）</summary>  
    赤枠の箇所にチェックを入れる。  

    ![p2_4_pro_d1_3.png](./images/p2/p2_4_pro_d1_3.png) 

    </details>

#### 4.3.4 コーディング
題材 3 の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更する。

<details>
<summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

`[プロジェクト名].c` ファイル内のコードを以下に変更する。

```c
#include <cstdio>              // printf()を使用するためのヘッダ
#include "pico/stdlib.h"       // Pico SDKの基本機能
#include "hardware/uart.h"    // UART通信機能
#include "hardware/sync.h"    // 割込みの一時停止・再開機能

// ボタンを接続するGPIO番号
const uint BUTTON_PIN = 14;

// UARTの通信設定
const uint UART_TX_PIN = 0;        // UART送信ピン（GP0）
const uint UART_RX_PIN = 1;        // UART受信ピン（GP1）
const uint32_t UART_BAUD_RATE = 115200;  //Tera Termのシリアルボード設定のスピードの値

// チャタリング除去時間（20ミリ秒）
const uint32_t DEBOUNCE_TIME_US = 20000;

// ボタンの状態変化を通知するフラグ
volatile bool button_changed = false;

// 最後に割込みが発生した時刻
volatile uint32_t interrupt_time = 0;


// GPIO割込み発生時に呼び出される関数
void gpio_callback(uint gpio, uint32_t events)
{
    // 対象のGPIO以外から割込みが発生した場合は処理しない
    if (gpio != BUTTON_PIN) {
        return;
    }

    // ボタンの状態が変化したことを通知
    button_changed = true;

    // 割込み発生時刻を記録
    interrupt_time = time_us_32();
}


int main(void)
{

    // UARTなどの標準入出力を初期化する
    stdio_init_all();
    
    // ボタン用GPIOを初期化
    gpio_init(BUTTON_PIN);
    gpio_set_dir(BUTTON_PIN, GPIO_IN);
    gpio_pull_up(BUTTON_PIN);

    // GPIOの立ち下がり・立ち上がりで割込みを有効にする
    gpio_set_irq_enabled_with_callback(
        BUTTON_PIN,
        GPIO_IRQ_EDGE_FALL | GPIO_IRQ_EDGE_RISE,
        true,
        &gpio_callback
    );

    // ボタンの押下回数
    uint32_t press_count = 0;

    // 前回確定したボタンの状態
    bool button_pressed = false;

    // メインループ
    while (true) {

        // ボタンの状態変化が通知されている場合
        if (button_changed) {

            // 割込みを一時停止
            uint32_t irq_state = save_and_disable_interrupts();

            // 最後の割込みから20ミリ秒経過したか確認
            if ((uint32_t)(time_us_32() - interrupt_time)
                >= DEBOUNCE_TIME_US) {

                // 現在のボタン状態を取得
                // LOWの場合は押下中
                bool current_state = (gpio_get(BUTTON_PIN) == 0);

                // 状態変化の通知を解除
                button_changed = false;

                // 割込みを再開
                restore_interrupts(irq_state);

                // ボタンの状態が変化した場合
                if (current_state != button_pressed) {

                    // ボタンの状態を更新
                    button_pressed = current_state;

                    // ボタンを押下した場合のみカウント
                    if (button_pressed) {

                        // 押下回数を1増やす
                        press_count++;

                        // シリアルターミナルにメッセージを出力
                        printf("押下回数: %lu回\n",
                               (unsigned long)press_count);
                    }
                }

            } else {
                // 20ミリ秒経過していない場合は割込みを再開
                restore_interrupts(irq_state);
            }
        }

        // ループ処理によるCPUの負荷軽減
        sleep_ms(1);
    }

    return 0;
}
```

</details>

#### 4.3.5 ビルド  
[4.1.5 ビルド](#415-ビルド) の項目を参照し、ビルドを行う。

#### 4.3.6 書込み  
[4.1.6 書込み](#416-書込み) の項目を参照し、ビルドを行う。

#### 4.3.7 動作確認
書込み実施後、Tera Term を使用して以下の手順でメッセージの確認を行う。  

1. [2.3 動作確認](#23-動作確認) を参照し、シリアル通信の接続を行う。
2. 対象ボードのタクトスイッチを複数回押下する。

> 確認: スイッチの押下 1 回ごとにメッセージが表示されれば成功。  
> また、表示内容が **押下回数: （押下回数）回** であることを確認すれば成功。

  参照画像
  <details>
  <summary>シリアルターミナルの表示確認（クリックして詳細を表示）</summary> 
  複数回ボタンを押下した際の表示
    <br><img src="./images/p2/p2_4_tera_check.png"  alt="p2_4_tera_top.png">  
  </details>  

### 4.4 題材 4: タイマ割込み
#### 4.4.1 題材 4 で作成するもの
題材 4 ではタイマ割込みを用いて、0.5 秒ごとにオンボード LED が点滅するプログラムを作成する。

#### 4.4.2 配線 
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、ビルドを行う。

#### 4.4.3 題材 4 のプロジェクト作成
題材 4 を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  

- Console over USB  
   <details>
  <summary>参照画像（クリックして詳細を表示）</summary> 
  下図赤枠の箇所にチェックを入れる。  

  ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

  </details> 

- Pico W onboard LED  
  <details>
  <summary>参照画像（クリックして詳細を表示）</summary> 
  下図赤枠の箇所にチェックを入れる。  
  
  ![p2_4_pro_d1_2.png](./images/p2/p2_4_pro_d1_2.png) 

  </details> 

#### 4.4.4 コーディング
題材 4 の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更する。

<details>
<summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

```c
#include "pico/stdlib.h"       // Pico SDKの基本機能
#include "pico/cyw43_arch.h"   // Pico W / Pico 2 WのオンボードLED制御

// タイマ割込みによって変更されるLEDの状態
volatile bool led_state = false;


// タイマ割込み時に呼び出される関数を定義する
bool timer_callback(repeating_timer_t *rt)
{
    // LEDの状態を反転させる
    if (led_state == false) {
        led_state = true;
    } else {
        led_state = false;
    }
    
    return true;
}


int main(void)
{
    // CYW43チップを初期化する
    int init_result = cyw43_arch_init();

    if (init_result != 0) {
        return -1;
    }

    // 起動時にLEDを消灯する
    cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, 0);

    // 繰り返しタイマを管理する構造体
    repeating_timer_t timer;

    // 0.5秒間隔でタイマ割込みを発生させる
    // タイマ割込みが発生するたびにtimer_callback関数を呼び出す
    bool timer_result = add_repeating_timer_ms(
        500,
        timer_callback,
        NULL,
        &timer
    );

    // タイマ割込みの設定に失敗した場合は終了する
    if (timer_result == false) {
        return -1;
    }

    // メインループ側の現在のLEDの状態を保持する変数
    bool current_led_state = false;

    // メインループ
    while (true) {

        // タイマ割込みによってLEDの状態が変わったか確認
        if (led_state != current_led_state) {

            // LEDの状態を更新する
            current_led_state = led_state;
            
            // current_led_stateの状態を参照しLEDを点灯/消灯させる
            cyw43_arch_gpio_put(
                CYW43_WL_GPIO_LED_PIN,
                current_led_state
            );
        }

        // ループ処理によるCPUの負荷軽減
        sleep_ms(1);
    }

    return 0;
}
```

</details>

#### 4.4.5 ビルド  
[4.1.5 ビルド](#415-ビルド) の項目を参照し、ビルドを行う。

#### 4.4.6 書込み  
[4.1.6 書込み](#416-書込み) の項目を参照し、ビルドを行う。

#### 4.4.7 動作確認
書込み実施後、対象ボードのオンボード LED が 0.5 秒の間隔で点滅していることを確認する。

---

## 5. コーディング・ビルド・書込み（FreeRTOS）

本章では、リアルタイム OS（RTOS）である **FreeRTOS** を導入し、複数タスクの並行動作およびタスク間通信の実装と実機での動作確認を行う。
本章では、**FreeRTOS** をプロジェクトに導入する。  
複数の処理を並行して動かす方法や、処理同士でデータを受け渡す方法の実装と動作確認を行う。

---

### 5.1 FreeRTOS の導入・設定

この節では、マルチタスク OS である **FreeRTOS** をプロジェクトへ導入し、複数の処理をタスクとして並行動作させるための設定を行う。

本節で理解してほしい内容は以下の通り。
- **RTOS なし（第 4 章）と比べて何が楽になるか**
- **1 コア動作と 2 コア動作（SMP）の違い**
- **FreeRTOS をプロジェクトへ導入・設定する手順**

<details>
<summary>RTOS なしの題材との違い（クリックして詳細を表示）</summary>

第 4 章のプログラムでは、1 つのループ内で経過時間を計算したり、タイマ割込みと共有変数・割込み禁止処理を組み合わせてタイミングを管理したりする必要があった。

FreeRTOS を導入すると、機能ごとに独立したタスクとして記述できる。  
そのため、**他の処理の待ち時間を意識したタイミング調整や複雑な割込み管理を書かずに、複数の処理を同時に動かしやすくなる**。

</details>

<details>
<summary>1 コア動作と 2 コア動作（SMP）の違い（クリックして詳細を表示）</summary>

Pico W および Pico 2 W には、計算を行う CPU コアが **2 つ** 搭載されている。  
FreeRTOS では、設定によって **1 つのコアだけを使う動き** と **2 つのコアを同時に使う動き（SMP: Symmetric Multiprocessing / 対称型マルチプロセッシング）** を切り替えられる。
 
| 比較項目 | 1 コア動作（本手順書の標準設定） | 2 コア動作（SMP） |
|---|---|---|
| **タスクの動き方** | **1 つのコアだけ**を使い、複数のタスクを高速に切り替えながら並行して動かす | **2 つのコアの両方**にタスクを割り振り、本当に同時に動かす |
| **扱いやすさ** | 同時に動く処理が 1 つずつ切り替わるため、データの衝突が起きにくく扱いやすい | 2 つの処理が同時に同じデータへ触れることがあるため、順番待ちの制御が必要になる |

</details>

#### 5.1.1 FreeRTOS の導入と設定手順

あらかじめ [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照して新規プロジェクトを作成したうえで、以下の手順を実施する。

1. プロジェクトのルートフォルダ（`CMakeLists.txt` がある階層）をエクスプローラーで開く。  
2. 下記のリンクより、[Raspberry Pi 公式 FreeRTOS-Kernel GitHub](https://github.com/raspberrypi/FreeRTOS-Kernel)（FreeRTOS のプログラム本体）にアクセスする。  
3. ページ右上の **Code** ボタンをクリックする。  
   <img src="images/p3/p3_5_freertos_code.png" alt="FreeRTOS-Kernel Code ボタン" width="450">  
4. **Download ZIP** をクリックしてダウンロードする。  
   <img src="images/p3/p3_5_freertos_download.png" alt="FreeRTOS-Kernel ダウンロード" width="450">  
5. ダウンロードした ZIP ファイルを展開する。  
   <img src="images/p3/p3_5_freertos_unzip.png" alt="FreeRTOS-Kernel 解凍" width="450">  
6. 展開したフォルダの名前を `FreeRTOS-Kernel` に変更する。  
   <img src="images/p3/p3_5_freertos_folder.png" alt="FreeRTOS-Kernel 配置" width="450">  
7. 名前を変更した `FreeRTOS-Kernel` フォルダを、プロジェクトのルートフォルダ直下に配置する。  
8. プロジェクトのルートフォルダ直下に `FreeRTOSConfig.h` を新規作成する。  
   <img src="images/p3/p3_5_freertos_filecreate.png" alt="FreeRTOS ファイル生成" width="450">  
9. `FreeRTOSConfig.h` の内容を以下に記述して保存する。  

   <details>
   <summary>FreeRTOSConfig.h の記述内容（クリックして詳細を表示）</summary>

   FreeRTOS の動作に必要な全設定が含まれているため、以下のコードを **すべて** コピーして `FreeRTOSConfig.h` に貼り付ける。

   ```c
   #ifndef FREERTOS_CONFIG_H
   #define FREERTOS_CONFIG_H

   // スケジューリング・タスク基本設定
   #define configUSE_PREEMPTION                    1                       // 優先度が高いタスクへの自動切り替えを有効化（1: 有効）
   #define configUSE_PORT_OPTIMISED_TASK_SELECTION 0                       // 汎用的なタスク選択方式を使用（0: 汎用方式）
   #define configUSE_TICKLESS_IDLE                 0                       // アイドル時の省電力（ティックレス）機能を無効化（0: 無効）
   #define configCPU_CLOCK_HZ                      150000000               // 対象ボードの動作周波数（Pico 2 W: 150 MHz / Pico W: 125 MHz）
   #define configTICK_RATE_HZ                      ((TickType_t)1000)      // 時間カウントの基準周波数（1000 Hz = 1 ミリ秒単位）
   #define configMAX_PRIORITIES                    5                       // タスクに設定できる優先度の段階数（0 ～ 4）
   #define configMINIMAL_STACK_SIZE                ((configSTACK_DEPTH_TYPE)256) // 1 タスクあたりの最小作業メモリ量（256 ワード = 1,024 バイト）
   #define configMAX_TASK_NAME_LEN                 16                      // タスク名の最大文字数（終端文字を含む）
   #define configUSE_16_BIT_TICKS                  0                       // 時間カウント変数に 32 bit 型を使用（0: 32 bit 使用）
   #define configIDLE_SHOULD_YIELD                 1                       // アイドルタスクが同じ優先度の他タスクへ処理権を譲る（1: 有効）
   #define configUSE_TASK_NOTIFICATIONS            1                       // タスク間での軽量な通知機能を有効化（1: 有効）
   #define configTASK_NOTIFICATION_ARRAY_ENTRIES   3                       // タスクごとに保持できる通知の数
   #define configUSE_MUTEXES                       1                       // 共有データの順番待ち制御（ミューテックス）を有効化（1: 有効）
   #define configUSE_RECURSIVE_MUTEXES             1                       // 同じタスクから複数回ロックできるミューテックスを有効化（1: 有効）
   #define configUSE_COUNTING_SEMAPHORES           1                       // 複数の利用枠を管理するカウンティングセマフォを有効化（1: 有効）
   #define configQUEUE_REGISTRY_SIZE               10                      // デバッグ用に登録できるキュー・セマフォの最大数
   #define configUSE_QUEUE_SETS                    0                       // 複数のキューをまとめて待機する機能を無効化（0: 無効）
   #define configUSE_TIME_SLICING                  1                       // 同じ優先度のタスク同士を一定時間ごとに切り替える（1: 有効）
   #define configUSE_NEWLIB_REENTRANT              0                       // C 標準ライブラリ用の再入可能構造体を無効化（0: 無効）
   #define configENABLE_BACKWARD_COMPATIBILITY     0                       // 古いバージョンの FreeRTOS との互換機能を無効化（0: 無効）
   #define configNUM_THREAD_LOCAL_STORAGE_POINTERS 5                       // タスク固有のデータを保存するポインタの数

   // メモリ割り当て設定
   #define configSUPPORT_STATIC_ALLOCATION         0                       // 静的メモリ割り当てを無効化（0: 無効）
   #define configSUPPORT_DYNAMIC_ALLOCATION        1                       // 動的メモリ割り当て（xTaskCreate 等）を有効化（1: 有効）
   #define configTOTAL_HEAP_SIZE                   (128 * 1024)            // タスクやキュー生成に使用する専用メモリの総容量（128 KB）
   #define configAPPLICATION_ALLOCATED_HEAP        0                       // ヒープメモリ領域を FreeRTOS 側で自動確保する（0: 自動確保）

   // フック関数設定（デバッグ・監視用コールバック）
   #define configUSE_IDLE_HOOK                     0                       // アイドル時に呼ばれる独自処理（フック）を無効化（0: 無効）
   #define configUSE_TICK_HOOK                     0                       // 1 ミリ秒ごとに呼ばれる独自処理（フック）を無効化（0: 無効）
   #define configCHECK_FOR_STACK_OVERFLOW          0                       // スタック領域のあふれ検知機能を無効化（0: 無効）
   #define configUSE_MALLOC_FAILED_HOOK            0                       // メモリ確保失敗時の独自処理を無効化（0: 無効）
   #define configUSE_DAEMON_TASK_STARTUP_HOOK      0                       // タイマ管理タスク起動時の独自処理を無効化（0: 無効）

   // ソフトウェアタイマ設定
   #define configUSE_TIMERS                        1                       // FreeRTOS 管理のソフトウェアタイマ機能を有効化（1: 有効）
   #define configTIMER_TASK_PRIORITY               (configMAX_PRIORITIES - 1) // タイマ管理タスクの優先度（最高優先度: 4）
   #define configTIMER_QUEUE_LENGTH                10                      // タイマ操作コマンドを貯められるキューの長さ
   #define configTIMER_TASK_STACK_DEPTH            1024                    // タイマ管理タスクに割り当てる作業メモリ量（1024 ワード）

   // 割込み優先度設定
   #define configKERNEL_INTERRUPT_PRIORITY         255                     // FreeRTOS カーネル自身の割込み優先度（最低優先度）
   #define configMAX_SYSCALL_INTERRUPT_PRIORITY    16                      // FreeRTOS の関数を呼び出せる割込みの最高優先度

   // 機能関数の有効化（1: 使用可能にする）
   #define INCLUDE_vTaskPrioritySet                1                       // タスクの優先度を後から変更する関数を有効化
   #define INCLUDE_uxTaskPriorityGet               1                       // タスクの現在の優先度を取得する関数を有効化
   #define INCLUDE_vTaskDelete                     1                       // タスクを削除する関数を有効化
   #define INCLUDE_vTaskSuspend                    1                       // タスクを一時停止する関数を有効化
   #define INCLUDE_vTaskDelayUntil                 1                       // 一定周期で正確に待機する関数を有効化
   #define INCLUDE_vTaskDelay                      1                       // 指定した時間だけタスクを待機させる関数を有効化
   #define INCLUDE_xTaskGetSchedulerState          1                       // スケジューラの動作状態を取得する関数を有効化
   #define INCLUDE_xTimerPendFunctionCall          1                       // 割込みからタイマ管理タスクへ処理を委譲する関数を有効化

   // RP2350（Pico 2 W / Cortex-M33）固有ハードウェア設定
   #define configENABLE_FPU                        1                       // 浮動小数点演算ユニット（FPU）を有効化（1: 有効）
   #define configENABLE_MPU                        0                       // メモリ保護ユニット（MPU）を無効化（0: 無効）
   #define configENABLE_TRUSTZONE                  0                       // セキュリティ機能（TrustZone）を無効化（0: 無効）
   #define configRUN_FREERTOS_SECURE_ONLY          1                       // TrustZone 無効時のセキュア専用動作を有効化（1: 有効）

   // Pico SDK の例外ハンドラ名と FreeRTOS カーネルのハンドラ名を接続
   #define vPortSVCHandler                         isr_svcall              // タスク開始時の SVCall 例外ハンドラを接続
   #define xPortPendSVHandler                      isr_pendsv              // タスク切り替え時の PendSV 例外ハンドラを接続
   #define xPortSysTickHandler                     isr_systick             // 1 ms 周期の SysTick 割込みハンドラを接続

   // アサーション（異常検知）設定
   #define configASSERT( x ) if( ( x ) == 0 ) { portDISABLE_INTERRUPTS(); for( ;; ); }

   #endif /* FREERTOS_CONFIG_H */
   ```

   ##### 主な項目の意味
   `FreeRTOSConfig.h` には動作に必要な全設定を記述する必要があるが、そのうち動き方やメモリ使用量に関わる代表的な項目の意味は以下の通り。

   | マクロ名 | 設定値（例） | 意味・役割 |
   |---|---|---|
   | **`configUSE_PREEMPTION`** | `1` | 優先度の高いタスクが動ける状態になったとき、実行中のタスクを切り替えるかどうかの設定（`1`: 切り替える、`0`: 切り替えない） |
   | **`configCPU_CLOCK_HZ`** | `150000000` | 対象ボードの動作速度（Hz）。Pico 2 W は `150000000`（150 MHz）、Pico W は `125000000`（125 MHz）を指定する |
   | **`configTICK_RATE_HZ`** | `1000` | 時間を数える基準の周波数（Hz）。`1000` にすると 1 ミリ秒（0.001 秒）単位で待ち時間を指定できる |
   | **`configMAX_PRIORITIES`** | `5` | タスクにつけられる優先度の段階数（`0` ～ `4`）。数字が大きいほど優先して動く |
   | **`configMINIMAL_STACK_SIZE`** | `256` | 1 つのタスクに割り当てる最小限の作業メモリ量（ワード単位。32 bit 対象ボードでは 256 × 4 = 1,024 バイト） |
   | **`configTOTAL_HEAP_SIZE`** | `128 * 1024` | タスクとデータ受け渡し用の領域（キュー）を作るために確保する、FreeRTOS 専用のメモリ総容量（バイト単位） |
   | **`configUSE_MUTEXES`** | `1` | 複数のタスクが同じデータへ同時に触れないよう順番待ちさせる機能を使うかどうかの設定（`1`: 使う） |
   | **`configUSE_TIMERS`** | `1` | FreeRTOS が管理するタイマ機能を使うかどうかの設定（`1`: 使う） |
   | **`configRUN_FREERTOS_SECURE_ONLY`** | `1` | `configENABLE_TRUSTZONE` を `0` にした構成で、FreeRTOS をセキュア側のみで動作させる設定（`1`: 有効） |
   | **`vPortSVCHandler` / `xPortPendSVHandler` / `xPortSysTickHandler`** | `isr_svcall` / `isr_pendsv` / `isr_systick` | Pico SDK 側の例外ハンドラ名と FreeRTOS カーネルのハンドラを結びつける設定。未設定だと `vTaskStartScheduler()` 後にタスクへ切り替わらず停止する |
   | **`INCLUDE_vTaskDelay`** | `1` | タスクを一定時間待機させる関数 `vTaskDelay()` を使えるようにする設定（`1`: 使う） |

   </details>

10. プロジェクトのルートフォルダ直下にある `CMakeLists.txt` を開き、以下の **3 箇所** に設定を追記して保存する。  
    <img src="images/p3/p3_5_freertos_cmakelists.png" alt="FreeRTOS CMakeLists" width="600">  

    <details>
    <summary>CMakeLists.txt の追記内容（クリックして詳細を表示）</summary>

    #### ① ポート設定を追記する
    `pico_sdk_init()` のすぐ下に、以下のどちらかを追記する。

- **Pico W を使用する場合** こちらを記載
      ```cmake
      # Initialise the Raspberry Pi Pico SDK
      pico_sdk_init()

      include(${CMAKE_CURRENT_LIST_DIR}/FreeRTOS-Kernel/portable/ThirdParty/GCC/RP2040/FreeRTOS_Kernel_import.cmake)
      ```

- **Pico 2 W を使用する場合** こちらを記載
      ```cmake
      # Initialise the Raspberry Pi Pico SDK
      pico_sdk_init()

      include(${CMAKE_CURRENT_LIST_DIR}/FreeRTOS-Kernel/portable/ThirdParty/GCC/RP2350_ARM_NTZ/FreeRTOS_Kernel_import.cmake)
      ```

    #### ② インクルードフォルダ設定を追記する
    手順 9 で保存した `FreeRTOSConfig.h` を読み込ませるため、`add_executable(...)` ブロックのすぐ下に、以下の内容を追記する。

    ```cmake
    # FreeRTOSConfig.h を読み込むためにルートフォルダを追加
    target_include_directories(プロジェクト名 PRIVATE
        ${CMAKE_CURRENT_LIST_DIR}
    )
    ```

    > 注意:
    > 上記内容がテンプレートに最初から記述されている場合は、本手順をスキップし、③ を行う。

    #### ③ FreeRTOS 本体のライブラリを追記する
    `# Add any user requested libraries` 直下の `target_link_libraries` を以下のように追記する。  

    ```cmake
    # Add any user requested libraries
    target_link_libraries(プロジェクト名
        ...
        FreeRTOS-Kernel-Heap4        # ← 追記：FreeRTOS 本体のライブラリ
    )
    ```
    > 注意: `CMakeLists.txt` にはプロジェクト固有の設定が自動生成されているため、既存の記述は消さずに追記すること。

    </details>

11. VS Code から、コマンドパレット（`Ctrl + Shift + P`）から **Raspberry Pi Pico: Configure CMake** をクリックする。  
12. [4.1.5 ビルド](#415-ビルド) を参照し、ビルドを実行する。  

> 確認: ビルドがエラーなく完了すれば成功。  

---

### 5.2 題材 5: 複数タスク

この節では、FreeRTOS の **タスク（Task）** を使い、オンボード LED を点滅させる処理とタクトスイッチ（GP14）の押下を監視する処理を並行して動作させるプログラムを作成する。

#### 5.2.1 題材 5 で作成するもの
題材 5 では、以下の 2 つのタスクを同時に動かし、LED の点滅中であってもボタン操作へ即座に反応できるプログラムを作成する。
- **LED タスク（`vLedTask`）**: 点滅フラグが有効な間、オンボード LED を 0.25 秒間隔で点滅させる。
- **ボタンタスク（`vButtonTask`）**: GP14 のタクトスイッチの押下を監視し、押下されるたびに点滅の ON / OFF を切り替える。

#### 5.2.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照して行う（オンボード LED と GP14 に接続したタクトスイッチを使用する）。

#### 5.2.3 題材 5 のプロジェクト作成と FreeRTOS の導入
1. [4.1.3 題材 1 のプロジェクト作成](#413-題材-1-のプロジェクト作成) を参照し、新規プロジェクトを作成する。  
2. [5.1.1 FreeRTOS の導入と設定手順](#511-freertos-の導入と設定手順) を実施し、プロジェクトへ FreeRTOS を導入する。  

#### 5.2.4 コーディング
1. 作成したプロジェクト内にある `[プロジェクト名].c` を開く。  
2. 既存のコードをすべて削除し、以下の内容を貼り付けて保存する。  

   <details>
   <summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

   `[プロジェクト名].c` ファイル内のコードを以下の内容に変更する。

   ```c
   #include "pico/stdlib.h"        // GPIO や基本入出力機能に使用
   #include "pico/cyw43_arch.h"    // Pico W / Pico 2 W の無線チップ（CYW43）経由でオンボード LED を制御するために使用
   #include "FreeRTOS.h"           // FreeRTOS の基本型・マクロ定義
   #include "task.h"               // タスク生成（xTaskCreate）や待機（vTaskDelay）に使用

   // 使用する GPIO 番号と動作パラメータの定義
   #define BUTTON_PIN      14      // タクトスイッチを接続する GPIO 番号（GP14）
   #define BLINK_DELAY_MS  250     // LED の点滅切り替え間隔（ミリ秒）

   // ボタンタスクと LED タスクの間で共有する点滅有効フラグ
   // コンパイラの最適化による読み飛ばしを防ぐため volatile を付与する
   static volatile bool s_blink_enabled = false;

   // --------------------------------------------------
   // 補助関数：オンボード LED の点灯・消灯を安全に切り替える
   // --------------------------------------------------
   static void set_onboard_led(bool on)
   {
       // FreeRTOS タスクから CYW43 ドライバを安全に呼び出すため、排他ロックで囲む
       cyw43_arch_lwip_begin();
       cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, on ? 1 : 0);
       cyw43_arch_lwip_end();
   }

   // --------------------------------------------------
   // タスク 1：点滅フラグが有効な間、オンボード LED を点滅させるタスク
   // --------------------------------------------------
   void vLedTask(void *pvParameters)
   {
       // 未使用引数のコンパイラ警告を抑制
       (void)pvParameters;

       // 現在の LED 点灯状態を保持する変数（false：消灯、true：点灯）
       bool led_state = false;

       while (1)
       {
           if (s_blink_enabled)
           {
               // 点滅有効時：現在の点灯状態を反転して出力する
               led_state = !led_state;
               set_onboard_led(led_state);

               // 指定ミリ秒だけこのタスクを待機状態にし、他のタスクへ CPU を譲る
               vTaskDelay(pdMS_TO_TICKS(BLINK_DELAY_MS));
           }
           else
           {
               // 点滅無効時：状態をリセットして消灯を維持する
               led_state = false;
               set_onboard_led(false);

               // CPU を占有しないよう短い待機を入れる
               vTaskDelay(pdMS_TO_TICKS(50));
           }
       }
   }

   // --------------------------------------------------
   // タスク 2：ボタン（GP14）の押下を監視し、点滅の ON / OFF を切り替えるタスク
   // --------------------------------------------------
   void vButtonTask(void *pvParameters)
   {
       // 未使用引数のコンパイラ警告を抑制
       (void)pvParameters;

       // 前回のループ時点でのボタン押下状態を保持する変数
       bool prev_pressed = false;

       while (1)
       {
           // 内部プルアップ有効のため、ボタンを押下すると LOW（0）になる
           bool is_pressed = (gpio_get(BUTTON_PIN) == 0);

           // 「未押下（false）→ 押下（true）」に変化した瞬間だけを検出
           if (is_pressed && !prev_pressed)
           {
               // 点滅の有効・無効を反転させる
               s_blink_enabled = !s_blink_enabled;
           }

           // 次回の比較用に現在の状態を保存する
           prev_pressed = is_pressed;

           // 20 ミリ秒待機（他タスクへ処理を譲りつつ、チャタリングの影響を緩和する）
           vTaskDelay(pdMS_TO_TICKS(20));
       }
   }

   // --------------------------------------------------
   // メイン関数：ハードウェア初期化・タスク登録・スケジューラ起動
   // --------------------------------------------------
   int main(void)
   {
       // 無線チップ（CYW43）を初期化する（オンボード LED の制御に必須）
       if (cyw43_arch_init() != 0)
       {
           return -1;
       }

       // ボタン接続用 GPIO（GP14）を入力・内部プルアップに設定する
       gpio_init(BUTTON_PIN);
       gpio_set_dir(BUTTON_PIN, GPIO_IN);
       gpio_pull_up(BUTTON_PIN);

       // 起動直後はオンボード LED を消灯状態にしておく
       set_onboard_led(false);

       // LED 点滅タスクを生成・登録する（優先度：2）
       xTaskCreate(
           vLedTask,                   // 実行するタスク関数
           "LED_Task",                 // タスク名（デバッグ用）
           configMINIMAL_STACK_SIZE,   // スタックサイズ
           NULL,                       // タスクへ渡す引数（今回はなし）
           2,                          // タスク優先度（2）
           NULL                        // タスクハンドル（今回は取得しない）
       );

       // ボタン監視タスクを生成・登録する（優先度：1）
       xTaskCreate(
           vButtonTask,                // 実行するタスク関数
           "Button_Task",              // タスク名（デバッグ用）
           configMINIMAL_STACK_SIZE,   // スタックサイズ
           NULL,                       // タスクへ渡す引数（今回はなし）
           1,                          // タスク優先度（1）
           NULL                        // タスクハンドル（今回は取得しない）
       );

       // FreeRTOS スケジューラの起動（ここから各タスクが並行動作を開始する）
       vTaskStartScheduler();

       // スケジューラ起動後はここには戻らない（メモリ不足などで起動失敗した場合のみ到達）
       while (1)
       {
       }
   }
   ```

   </details>

   <details>
   <summary>プログラムのポイント解説（クリックして詳細を表示）</summary>

   ##### 使用している主な FreeRTOS 関数・マクロ
   | 関数・マクロ名 | 役割 | 本プログラムでの使い方 |
   |---|---|---|
   | **`xTaskCreate()`** | 新しいタスクを作成し、FreeRTOS の管理対象（スケジューラ）に登録する | `main()` 内で `vLedTask`（優先度 `2`）と `vButtonTask`（優先度 `1`）の 2 つを登録している |
   | **`vTaskDelay()`** | 指定した時間だけ現在のタスクを「待機状態」にし、CPU の実行権を他のタスクへ譲る | `vLedTask` では 250 ms（点滅時）または 50 ms（消灯維持時）、`vButtonTask` では 20 ms の待機に使用。待機中は別のタスクが動くため処理が止まらない |
   | **`pdMS_TO_TICKS()`** | ミリ秒（ms）を FreeRTOS 内部の時間単位（Tick 数）へ変換する | `pdMS_TO_TICKS(250)` のように記述することで、`configTICK_RATE_HZ` の設定値に関わらずミリ秒単位で直感的に時間を指定できる |
   | **`vTaskStartScheduler()`** | 登録されたタスクの管理（スケジューリング）を開始する | `main()` の最後で 1 回だけ呼び出す。この関数を呼んだ瞬間から各タスクが動き始める |

   ##### タスク関数の書き方のルール
- **戻り値と引数の型を固定する**: `void 関数名(void *pvParameters)` の形で定義する。
- **無限ループ（`while (1)`）で構成する**: タスクは対象ボードの電源が入っている間ずっと動き続ける前提のため、関数の末尾に到達して `return` してはいけない。
- **ループ内に必ず待機処理（`vTaskDelay()` など）を入れる**: 待機処理を入れずに無限ループを回すと、同じ優先度や低い優先度のタスクへ処理権が回らなくなる。

   </details>

#### 5.2.5 ビルド
[4.1.5 ビルド](#415-ビルド) の項目を参照し、ビルドを行う。

#### 5.2.6 書込み
[4.1.6 書込み](#416-書込み) の項目を参照し、ビルドを行う。

#### 5.2.7 動作確認
1. 起動直後はオンボード LED が消灯していることを目視で確認する。  
2. ブレッドボード上のタクトスイッチ（GP14）を 1 回押下する。  
3. もう 1 回タクトスイッチ（GP14）を押下する。  

> 確認: 1 回目の押下でオンボード LED が約 0.25 秒間隔で点滅を始め、2 回目の押下で消灯して点滅が止まれば成功。  

> 注意: 本プログラムでは `prev_pressed` 変数で「離された状態 → 押下された状態」に変化した瞬間だけを判定しているため、ボタンを長押ししても 1 回だけ切り替わる。

---

### 5.3 題材 6: タスク間通信

この節では、FreeRTOS の **キュー（Queue）** を使い、ボタン押下イベントを安全に受け渡してオンボード LED の点灯・消灯を切り替えるプログラムを作成する。

<details>
<summary>キュー（Queue）とは何か（クリックして詳細を表示）</summary>

**キュー（Queue）** とは、複数のタスク間でデータを安全に受け渡すための仕組みである。
本題材では、送信側タスクがキューの末尾へデータを入れ（送信）、受信側タスクがキューの先頭から入れた順番通りにデータを取り出す活用をしている。

#### 共有変数（題材 5）との違い
題材 5 では `s_blink_enabled` という共有変数を使ってタスク間で状態をやり取りしたが、複数タスクが同時に変数を読み書きするとデータの衝突や取りこぼしが起きるおそれがある。キューを使うと、以下のメリットが得られる。

| 比較項目 | 共有変数（題材 5） | キュー（題材 6） |
|---|---|---|
| **データの安全性** | 複数タスクが同時に読み書きすると値が上書き・破損する危険がある | FreeRTOS が内部で排他制御を行うため、安全に受け渡しできる |
| **複数イベントの保持** | 最新の 1 つの状態しか保持できない | 指定した個数（本題材では最大 5 件）まで順番に貯めて処理できる |
| **受信側の待ち方** | 定期的に変数の変化を監視（ポーリング）する必要がある | データが届くまで CPU を使わずに休止し、届いた瞬間に自動で動き出す |

</details>

#### 5.3.1 題材 6 で作成するもの
題材 6 では、以下の 2 つのタスクをキューで連携させ、共有変数を使わずにイベントを順番通り安全に受け渡すプログラムを作成する。
- **ボタンタスク（`vButtonTask` / 送信側）**: GP14 のタクトスイッチの押下を検知し、キューへイベントデータを送信する。
- **制御タスク（`vControlTask` / 受信側）**: キューからイベントデータを受信するまで待機し、届いたらオンボード LED の点灯・消灯を切り替える。

#### 5.3.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照して行う（題材 5 と同じ配線）。

#### 5.3.3 題材 6 のプロジェクト作成と FreeRTOS の導入
1. [4.1.3 題材 1 のプロジェクト作成](#413-題材-1-のプロジェクト作成) を参照し、新規プロジェクトを作成する。  
2. [5.1.1 FreeRTOS の導入と設定手順](#511-freertos-の導入と設定手順) を実施し、プロジェクトへ FreeRTOS を導入する。  

#### 5.3.4 コーディング
1. 作成したプロジェクト内にある `[プロジェクト名].c` を開く。  
2. 既存のコードをすべて削除し、以下の内容を貼り付けて保存する。  

   <details>
   <summary>[プロジェクト名].c の変更（クリックして詳細を表示）</summary>

   `[プロジェクト名].c` ファイル内のコードを以下の内容に変更する。

   ```c
   #include "pico/stdlib.h"        // GPIO や基本入出力機能に使用
   #include "pico/cyw43_arch.h"    // Pico W / Pico 2 W の無線チップ（CYW43）経由でオンボード LED を制御するために使用
   #include "FreeRTOS.h"           // FreeRTOS の基本型・マクロ定義
   #include "task.h"               // タスク生成（xTaskCreate）や待機（vTaskDelay）に使用
   #include "queue.h"              // キュー生成（xQueueCreate）や送受信（xQueueSend / xQueueReceive）に使用

   // 使用する GPIO 番号とキュー設定の定義
   #define BUTTON_PIN      14      // タクトスイッチを接続する GPIO 番号（GP14）
   #define QUEUE_LENGTH    5       // キューに最大で貯められるイベントの個数

   // タスク間でデータをやり取りするためのキューハンドル
   static QueueHandle_t s_button_queue = NULL;

   // --------------------------------------------------
   // 補助関数：オンボード LED の点灯・消灯を安全に切り替える
   // --------------------------------------------------
   static void set_onboard_led(bool on)
   {
       // FreeRTOS タスクから CYW43 ドライバを安全に呼び出すため、排他ロックで囲む
       cyw43_arch_lwip_begin();
       cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, on ? 1 : 0);
       cyw43_arch_lwip_end();
   }

   // --------------------------------------------------
   // タスク 1（送信側）：ボタン押下を検知し、キューへイベントを送信するタスク
   // --------------------------------------------------
   void vButtonTask(void *pvParameters)
   {
       // 未使用引数のコンパイラ警告を抑制
       (void)pvParameters;

       // 前回のループ時点でのボタン押下状態を保持する変数
       bool prev_pressed = false;

       while (1)
       {
           // 内部プルアップ有効のため、ボタンを押下すると LOW（0）になる
           bool is_pressed = (gpio_get(BUTTON_PIN) == 0);

           // 「未押下（false）→ 押下（true）」に変化した瞬間だけを検出
           if (is_pressed && !prev_pressed)
           {
               // 送信するイベントデータ（押下通知を表す値として 1 を設定）
               uint8_t event = 1;

               // キューの末尾にイベントデータを送信する（空きができるまで待機）
               xQueueSend(s_button_queue, &event, portMAX_DELAY);
           }

           // 次回の比較用に現在の状態を保存する
           prev_pressed = is_pressed;

           // 20 ミリ秒待機（他タスクへ処理を譲りつつ、チャタリングの影響を緩和する）
           vTaskDelay(pdMS_TO_TICKS(20));
       }
   }

   // --------------------------------------------------
   // タスク 2（受信側）：キューからイベントを受信し、LED の点灯状態を切り替えるタスク
   // --------------------------------------------------
   void vControlTask(void *pvParameters)
   {
       // 未使用引数のコンパイラ警告を抑制
       (void)pvParameters;

       // 現在の LED 点灯状態を保持する変数（false：消灯、true：点灯）
       bool led_state = false;

       // キューから取り出したデータを受け取る変数
       uint8_t received_event = 0;

       while (1)
       {
           // キューにデータが届くまで待機する（データがない間は CPU を使わずに休止する）
           if (xQueueReceive(s_button_queue, &received_event, portMAX_DELAY) == pdPASS)
           {
               // イベントを受信したら LED の点灯状態を反転して出力する
               led_state = !led_state;
               set_onboard_led(led_state);
           }
       }
   }

   // --------------------------------------------------
   // メイン関数：ハードウェア初期化・キュー生成・タスク登録・スケジューラ起動
   // --------------------------------------------------
   int main(void)
   {
       // 無線チップ（CYW43）を初期化する（オンボード LED の制御に必須）
       if (cyw43_arch_init() != 0)
       {
           return -1;
       }

       // ボタン接続用 GPIO（GP14）を入力・内部プルアップに設定する
       gpio_init(BUTTON_PIN);
       gpio_set_dir(BUTTON_PIN, GPIO_IN);
       gpio_pull_up(BUTTON_PIN);

       // 起動直後はオンボード LED を消灯状態にしておく
       set_onboard_led(false);

       // uint8_t 型（1 バイト）のデータを最大 5 個まで格納できるキューを生成する
       s_button_queue = xQueueCreate(QUEUE_LENGTH, sizeof(uint8_t));

       // キューの生成に成功した場合のみ、タスクを登録してスケジューラを起動する
       if (s_button_queue != NULL)
       {
           // ボタン監視タスク（送信側）を生成・登録する（優先度：2）
           xTaskCreate(
               vButtonTask,                // 実行するタスク関数
               "Button_Task",              // タスク名（デバッグ用）
               configMINIMAL_STACK_SIZE,   // スタックサイズ
               NULL,                       // タスクへ渡す引数（今回はなし）
               2,                          // タスク優先度（2）
               NULL                        // タスクハンドル（今回は取得しない）
           );

           // LED 制御タスク（受信側）を生成・登録する（優先度：1）
           xTaskCreate(
               vControlTask,               // 実行するタスク関数
               "Control_Task",             // タスク名（デバッグ用）
               configMINIMAL_STACK_SIZE,   // スタックサイズ
               NULL,                       // タスクへ渡す引数（今回はなし）
               1,                          // タスク優先度（1）
               NULL                        // タスクハンドル（今回は取得しない）
           );

           // FreeRTOS スケジューラの起動（ここから各タスクが並行動作を開始する）
           vTaskStartScheduler();
       }

       // スケジューラ起動後はここには戻らない（メモリ不足などで起動失敗した場合のみ到達）
       while (1)
       {
       }
   }
   ```

   > 注意: キューの生成（`xQueueCreate`）は、必ずタスク生成（`xTaskCreate`）およびスケジューラ開始（`vTaskStartScheduler`）よりも前に実行すること。未生成のキュー（`NULL`）へアクセスするとプログラムが停止する原因となる。

   </details>

   <details>
   <summary>プログラムのポイント解説（クリックして詳細を表示）</summary>

   ##### 使用している主な FreeRTOS 関数・マクロ
   | 関数・マクロ名 | 役割 | 本プログラムでの使い方 |
   |---|---|---|
   | **`xQueueCreate()`** | 指定した個数・データサイズのキューをメモリ上に作成する | `main()` 内で `xQueueCreate(5, sizeof(uint8_t))` を呼び出し、1 バイトのデータを最大 5 個まで保持できるキューを作成している |
   | **`xQueueSend()`** | キューの末尾にデータのコピーを書き込む（送信する） | `vButtonTask` がボタン押下を検知したタイミングで、`event` 変数（値 `1`）をキューへ送信している |
   | **`xQueueReceive()`** | キューの先頭からデータを取り出す（受信する）。キューが空の間は待機状態になる | `vControlTask` のループ先頭で呼び出し、データが届くまで CPU を消費せずに待機（ブロック）している |
   | **`portMAX_DELAY`** | キューの空き待ちやデータ到着待ちの最大時間を「無期限」に指定する定数 | `xQueueReceive(..., portMAX_DELAY)` と指定することで、ボタンが押されるまで `vControlTask` が無駄なループを回さず効率よく待機できる |

   ##### キューを使うメリットと注意点
- **データの取りこぼしを防げる（FIFO：先入れ先出し）**: 素早くボタンを複数回押下した場合でも、キューに順番にデータが蓄えられるため、受信側タスクは送られた回数分だけ確実に処理を実行できる。
- **イベント駆動で効率よく待機できる**: 受信側の `vControlTask` には `vTaskDelay()` を書いていないが、`xQueueReceive()` がデータ到着まで自動的にタスクを待機状態にしてくれる。
- **生成順序のルール**: キューは必ず `xTaskCreate()` および `vTaskStartScheduler()` よりも前に `xQueueCreate()` で生成し、戻り値が `NULL` でないことを確認してからタスクを起動する。

   </details>

#### 5.3.5 ビルド
[4.1.5 ビルド](#415-ビルド) の項目を参照し、ビルドを行う。

#### 5.3.6 書込み
[4.1.6 書込み](#416-書込み) の項目を参照し、書込みを行う。

#### 5.3.7 動作確認
1. 起動直後はオンボード LED が消灯していることを目視で確認する。  
2. ブレッドボード上のタクトスイッチ（GP14）を 1 回押下する。  
3. もう 1 回タクトスイッチ（GP14）を押下する。  

> 確認: タクトスイッチを押下するたびにオンボード LED の点灯・消灯が切り替われば成功。

---

## 6. デバッグ
本章では、対象ボード書き込んだプログラムを VS Code からデバッグする方法を示す。

### 6.1 デバッガの接続（配線図・写真）
本節ではデバッグに必要な接続方法を示す。
<br>なお、デバッグプローブには "D" と "U" の線があるが、デバッグにおいては"D"側の接続があれば十分であるため、"D" 側の接続方法のみを示す。("U" 側の接続有無は問わない)。

| 必要な機材 | 概要 |
|:-|:-|
| デバッグプローブ | 対象ボードと SWD 通信を行うため使用する。 |
| USB ケーブル（白） | デバッグプローブと PC を接続する。 |
| USB ケーブル（黒） | 通信には不要だが、通電のため PC と接続する。 |

1. 対象ボードとデバッグプローブを画像のように接続する。
   <br><img src="./images/p4/p4_6.1_DebugProbe_SWD_Connection.png" width="300">
2. 対象ボードと PC を、USB（黒）で接続する。
3. デバッグプローブと PC を、USB（白）で接続する。

> 確認: [6.2 デバッグの開始](#62-デバッグの開始) にて、デバッグが正常に開始されることを確認する。

### 6.2 デバッグの開始
本節ではデバッグの開始手順を示す。

1. VS Code にて任意のプロジェクトを開く。
2. 左側のアクティビティバーにある「Raspberry Pi」のアイコンをクリックする。
   <br><img src="./images/p4/p4_6.n_VSCode_RaspberryPi_Icon.png" width="300">
3. `Switch Build Type 〇〇` をクリックし、ビルドタイプを Debug に変更する。
   <br><img src="./images/p4/p4_6.2_Debug_of_Switch_BulidType.png" width="300">
4. ウインドウ右下の「Compile」をクリックし、コンパイルを実行する。
	<br><img src="./images/p4/p4_6.2_Debug_CompileButton.png" width="500">
5. 左側のアクティビティバーにある「実行とデバッグ」のアイコンをクリックする。
    <br><img src="./images/p4/p4_6.n_VSCode_Debug_Icon.png" width="300">
6. ▷ マークの右のプルダウンより、「Pico Debug（Cortex-Debug）」を選択する。
   <br><img src="./images/p4/p4_6.2_Debug_Start_PullDown.png" width="500">  
7. ▷ マークをクリックして、実行を行う。
   <br><img src="./images/p4/p4_6.2_Debug_of_Start.png" width="500">
> 確認: VS Code 上に **デバッグ操作バー**（画像参照）が表示されていれば成功。
><br><img src="./images/p4/p4_6.2_Debug_Control_Bar.png" width="300">

### 6.3 ブレークポイント・ステップ実行
本節では、[4.1 題材 1: LED 点滅](#41-題材-1-led-点滅) のプロジェクトを用いて、ブレークポイント・ステップ実行についての確認手順を示す。

#### 6.3.1 ブレークポイントの確認
本項では、ブレークポイントの確認手順を示す。
<br>ブレークポイントとは、「実行中のプログラムを一時停止させる行」を指定する機能である。
<br>なお、ブレークポイントの追加/削除はプログラムの実行中であっても行える。
<br>以下に確認手順を記載する。

1. [4.1 題材 1: LED 点滅](#41-題材-1-led-点滅) のプロジェクトを開く。
2. [6.2 デバッグの開始](#62-デバッグの開始) を参照して、デバッグを開始する。
3. ソースコード内の、**点灯処理** および **消灯処理** にそれぞれブレークポイントを追加する（画像参照）。
	<br><img src="./images/p4/p4_6.3_Debug_BreakPoint.png" width="500">
4. **F5 キー**を繰り返し押下する。
>確認：手順4の実行で、黄色いハイライトが**点灯処理**と**消灯処理**を交互に移動していれば成功
>	<br><img src="./images/p4/p4_6.4_Debug_Yellow_HighLight1.png" width="500">
>	<br><img src="./images/p4/p4_6.4_Debug_Yellow_HighLight2.png" width="500">

#### 6.3.2 ステップ実行の確認
本項では、ステップ実行の確認手順を示す。

ブレークポイントなどでプログラムを一時停止させながら、処理を段階的に進める機能である。
<br>VS Code においては、「操作メニュー」、または「ショートカットキー」を使用して以下の操作を行える。
<br><img src="./images/p4/p4_6.3_Debug_Control_Bar.png" >

| No | 操作 | ショートカット | 概要 |
|:-|:-|:-|:-|
| ① | デバイスリセット | - | 対象ボードを再起動する（対象ボードの保持する変数値などをリセットする）。 |
| ② | 続行／一時停止 | `F5`／`F6` | プログラムを再開する。/プログラムを一時停止する。 |
| ③ | ステップオーバー | `F10` | 次の処理に進む。（関数呼び出しがあってもその内部に進まない） |
| ④ | ステップイン | `F11` | 次の処理に進む。（関数呼び出しがあればその内部に進む。） |
| ⑤ | ステップアウト | `Shift + F11` | 現在の関数の処理を終え、呼び出し元に戻る。 |
| ⑥ | 再起動 | `Ctrl + Shift + F5` | 対象ボードとデバッグツールの両方を再起動する。 |
| ⑦ | 停止 | `Shift + F5` | デバッグを終了する。 |

1. [4.1 題材 1: LED 点滅](#41-題材-1-led-点滅)のプロジェクトを開く。
2. [6.2 デバッグの開始](#62-デバッグの開始)を参照して、デバッグを開始する。
3. **F10 キー**を繰り返し押下する。
>確認：手順3の実行で、黄色いハイライトが1処理ずつ移動していれば成功。
>	<br><img src="./images/p4/p4_6.4_Debug_Yellow_HighLight1.png">
>	<br><img src="./images/p4/p4_6.4_Debug_Yellow_HighLight3.png">

### 6.4 変数・メモリ・レジスタの確認
本節では、[4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のプロジェクトを用いて、変数・メモリ・レジスタについての確認手順を示す。
なおレジスタは CPU レジスタと周辺機器レジスタの 2 種類があるため、それぞれの確認手順を示す。

#### 6.4.1 変数の確認
本項では、変数の確認手順を示す。
<br>変数の確認をすることで、プログラムに意図しない挙動があった際の原因特定などが行える。
<br>本項においては、[4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のコードに記述している `press_count` を確認する。

1. [4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のプロジェクトを開く。
2. [6.2 デバッグの開始](#62-デバッグの開始) を参照して、デバッグを開始する。
3. 左側のアクティビティバーにある「実行とデバッグ」のアイコンをクリックする。
   <br><img src="./images/p4/p4_6.n_VSCode_Debug_Icon.png" width="300">
4. **変数** → **Local** とタブを展開し、`press_count` の値を観測できるようにする。
	<br><img src="./images/p4/p4_6.4_Debug_Variable.png" width="300">
5. ソースコード内の、「`press_count` の値をインクリメントする行」にブレークポイントを追加する（画像参照）。
	<br><img src="./images/p4/p4_6.4_Debug_UART_BreakPoint.png" width="500">
6. `press_count`を進める（**F5 キー**と**対象ボードのタクトスイッチ**を交互に繰り返し押下する）。
>確認：手順6の実行で、`press_count`の値が1ずつ増加していれば成功。

#### 6.4.2 メモリの確認
本項では、メモリの確認手順を示す。
<br>メモリを確認することで、マイコンのメモリやポインタ変数を使用した際、メモリへの読み書きが意図した通りに行われているかの確認や、メモリ破壊の原因特定などが行える。

1. [4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のプロジェクトを開く。
2. `press_count` のアドレスを `ptr` として取得するため、ソースコード内に下記を画像のよう追記する。
	```c
		uint32_t * volatile ptr = &press_count;
	```
	<img src="./images/p4/p4_6.4_Debug_Add_Ptr.png" width="500">
3. [6.2 デバッグの開始](#62-デバッグの開始) を参照して、デバッグを開始する。
4. 左側のアクティビティバーにある「実行とデバッグ」のアイコンをクリックする。
   <br><img src="./images/p4/p4_6.n_VSCode_Debug_Icon.png" width="300">
5.  **変数** → **Local** とタブを展開し、`ptr` の値を観測できるようにする。
	<br><img src="./images/p4/p4_6.4_Debug_Ptr_Address.png" width="300">
6. ソースコード内の、「`press_count` の値をインクリメントする行」にブレークポイントを追加する（画像参照）。
   	<br><img src="./images/p4/p4_6.4_Debug_UART_BreakPoint.png" width="500">
7. ブレークポイントまで処理を進める（**F5 キー** を押下してから**対象ボードのタクトスイッチ**を押下する）。
8. `ptr` の値をコピーして控えておく。
9.  `Ctrl + Shift + P` キーを押下し、コマンドパレットを開く。
10. コマンドパレットより、`Cortex-Debug: View Memory（Legacy）` を選択する。
	<br><img src="./images/p4/p4_6.4_Debug_Ctrl+Shift+P_Memory.png">
11. コマンドパレットに `ptr` の値を入力し、`Enter` キーを押下する。
    <br><img src="./images/p4/p4_6.4_Debug_Memory_Pallet1.png">
12. コマンドパレットに `4`（`uint32_t` 型のサイズ）を入力し、`Enter` キーを押下する。
    <br><img src="./images/p4/p4_6.4_Debug_Memory_Pallet2.png">
13. VS Code 上で `Memory [ptrのアドレス値,4].cdmem` のファイルが開かれることを確認する。
14. `press_count`を進める（**F5 キー**と**対象ボードのタクトスイッチ**を交互に繰り返し押下する）。
>確認：手順14の実行で、`Memory [ptrのアドレス値,4].cdmem` における赤枠部分の値が1ずつ増加していれば成功。
><br><img src="./images/p4/p4_6.4_Debug_Memory.png" width="500">

#### 6.4.3 CPU レジスタの確認
本項では、CPU レジスタの確認手順を示す。
<br>CPU レジスタの確認を行うことで、CPU 内部の演算結果や命令の実行位置、FreeRTOS 使用時のタスク切替などを確認できる。
<br>下表は本研修で使用する CPU の主なレジスタを示す。

|レジスタ|名称|概要|
|:-|:-|:-|
|r0～r12|汎用レジスタ|演算やデータの一時保持に使用する。|
|sp|スタックポインタ|スタックの現在位置を保持する。|
|lr|リンクレジスタ|関数の戻り先アドレスなどを保持する。|
|pc|プログラムカウンタ|命令の実行位置を管理する。|

1. [4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のプロジェクトを開く。
2. [6.2 デバッグの開始](#62-デバッグの開始) を参照して、デバッグを開始する。
3. 左側のアクティビティバーにある「実行とデバッグ」のアイコンをクリックする。
   	<br><img src="./images/p4/p4_6.n_VSCode_Debug_Icon.png" width="300">
4. **変数** → **Registers** とタブを展開し、`pc` の値を観測できるようにする。
	<br><img src="./images/p4/p4_6.4_Debug_CPU_Register.png" width="300">
5. 「`main` 関数」から処理が始まっていることを確認し、その際の `pc` の値を観測する。
	<br><img src="./images/p4/p4_6.4_Debug_HighLight_of_main.png"> 
6. 「`gpio_callback` 関数」にブレークポイントを追加する（画像参照）。
	<br><img src="./images/p4/p4_6.4_Debug_CPU_Register_BreakPoint_1.png" width="500">
7. 手順6で追加したブレークポイントまで処理を進め（**F5 キー** を押下してから**対象ボードのタクトスイッチ**を押下する）、その際の `pc` の値を観測する。
	<br><img src="./images/p4/p4_6.4_Debug_HighLight_of_KANSUU.png"> 

>確認：手順 5 → 7 の実行で、`pc` が「`main` を含む値」 → 「`gpio_callback` を含む値」に変化していれば成功。
><br><img src="./images/p4/p4_6.4_Debug_CPU_Register_Check.png" width="500">

#### 6.4.4 周辺機器レジスタの確認
本項では周辺機器レジスタの確認手順を示す。
<br>周辺機器レジスタを確認することで、プログラム上の変数だけでは把握できない、ハードウェアの設定や動作状態を確認できる。

- **本手順で確認する値について**
	<br>本項における確認対象は、タクトスイッチが接続された GP14 に対応する周辺機器レジスタである、「**GPIO_IN** の **ビット番号14**」の値である。
	<br>なお、確認対象のレジスタ名とビット番号は、公式データシートなどから特定できる。

	GPIO_IN の値は16進数で表示されているが、2進数で表すと各ビットが対応する GPIO ピンの入力状態を示す。
	<br>確認対象であるビット番号14は、2進数における右から15桁目に該当する。
	<br>従って本手順では、「タクトスイッチの押下によって**ビット番号14**の値が `1` → `0` に変化すること」を確認する（下表参照）。

	| タクトスイッチの状態 | 16 進数（表示値） | 2進数（32 bit） |
	|:-|:-|:-|
	| 未押下時 | 0x0000`4`003 | 0000 0000 0000 0000 0`1`00 0000 0000 0011 |
	| 押下時 | 0x0000`0`003 | 0000 0000 0000 0000 0`0`00 0000 0000 0011 |

1. [4.3 題材 3: UART 出力](#43-題材-3-uart-出力) のプロジェクトを開く。
2. [6.2 デバッグの開始](#62-デバッグの開始) を参照して、デバッグを開始する。
3. **XPeripherals** → **SIO** とタブを展開し、「タクトスイッチの入力状態に対応する周辺機器レジスタ」である **GPIO_IN** の値を観測できるようにする。
	<br><img src="./images/p4/p4_6.4_Debug_XPeripherals_Register.png" width="300">
4. ソースコード内の `press_count` の値をインクリメントする行にブレークポイントを追加する（画像参照）。
   	<br><img src="./images/p4/p4_6.4_Debug_UART_BreakPoint.png" width="500">
5. ブレークポイントまで処理を進める（**F5 キー** を押下してから**対象ボードのタクトスイッチ**を押下する）。
6. 対象ボードのタクトスイッチを **押下せず** `F10` キーを押下し、**GPIO_IN** を観測する。
7. 対象ボードのタクトスイッチを **押下しながら** `F10` キーを押下し、**GPIO_IN** を観測する。

>確認：手順6→7の実行で、**GPIO_IN** の値が画像のように変動していれば成功。
><br><img src="./images/p4/p4_6.4_Debug_XPeripherals_Register_Check.png">

---

## 7. トラブルシューティング
本章では、本手順書におけるトラブルシューティングを記載する。
以下に、症状/想定される原因/その対処方法を列挙する。

| 症状 | 原因 | 対処 |
|---|---|---|
| VSCodeのアクティビティバーに拡張機能のアイコンが見つからない。 | ワークスペースが**制限モード**で開かれているため。 | **ワークスペースの信頼**を行う。（手順は記載していない。） |
| マイコンの接続やプログラムの実行が正常に行えない。 | 一時的な動作不良が発生している。 | マイコンのUSBケーブルの抜き差しや、VSCodeの再起動を行う。 |
| PCとマイコンの接続がうまくいかない | 複数プロジェクトを同時に開いており、COMポートへの接続で競合が起きている。 | 開くプロジェクトを一つのみにする。 |
| マイコンにプログラムを書き込んでも動作しない。 | マイコンのフラッシュメモリに残った不良データが問題を起こしている。 | [フラッシュメモリのリセットを行うファームウェア（公式GitHub配布）](https://github.com/raspberrypi/pico-sdk-prebuilts/releases/download/v2.3.1-0/nuke_universal.uf2)をマイコンに書き込んだのち、再度任意プログラムの書き込みを行う。 |
| デバッグ開始時に `Failed to generate gdb commands` のエラーが表示される。 | GDBの起動に失敗している。（Cortex-Debug拡張機能において既知の不具合） | `Debug Project` を再実行する。 |
| デバッグ中、ステップ実行を経ても変数の値が `optimized out` から変化しない。 | リリースビルドによるコンパイラの最適化が行われ、実行時に変数の値を追跡できなくなっている。 | ビルドタイプを `Debug` に変更して再ビルド後、デバッグを行う。 |
| [9. MicroPython](#9-micropython)の作業において、マイコンの接続がうまくいかない。 | MicroPico拡張機能の設定において、接続先のCOMポートが誤ったCOMポートに固定されている。 | VSCodeの設定を開き、`micropico.manualComDevice` の設定値を空欄（自動検出）に変更する。 |

## 8. 参考資料
- [Hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html)：C/C++ におけるハードウェア制御用 API の仕様
- [FreeRTOS Documentation](https://freertos.org/Documentation/00-Overview)：FreeRTOS の API の仕様
- [Quick reference for the RP2](https://docs.micropython.org/en/latest/rp2/quickref.html)：MicroPython におけるハードウェア制御用 API の使用方法
- [Raspberry Pi Pico W Pinout](https://datasheets.raspberrypi.com/picow/PicoW-A4-Pinout.pdf)：Pico W のピン配置および各ピンの機能
- [Raspberry Pi Pico 2 W Pinout](https://pip-assets.raspberrypi.com/categories/1088-raspberry-pi-pico-2-w/documents/RP-008305-DS-1-pico-2-w-pinout.pdf)：Pico 2 W のピン配置および各ピンの機能
- [RP2040 Datasheet](https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf)：RP2040 のハードウェア仕様、レジスタおよびメモリマップ
- [RP2350 Datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)：RP2350 のハードウェア仕様、レジスタおよびメモリマップ  
  
<!-- ボード独自の追加章がある場合は、ここから「## 9. ～」として追加する -->
## 9. MicroPython による開発

### 9.1 準備・開発環境構築

この節では、**MicroPython** の概要と C/C++ との違いを理解し、すでに導入済みの **Raspberry Pi Pico** 拡張機能（`Raspberry Pi Pico: New Project`）および **MicroPico** を用いて Raspberry Pi Pico W および Pico 2 W で MicroPython を動かす環境を整える。

<details>
<summary>MicroPython とは何か（クリックして詳細を表示）</summary>

**MicroPython** は、Python 3 をマイクロコントローラ（対象ボード）などの組み込み機器向けに最適化したプログラミング言語処理系である。

対象ボード内部に MicroPython のファームウェアを書き込むことで、PC 上で書いた Python コードをボードへ転送して動作させたり、対話型シェル（**REPL**）を使って 1 行ずつ処理を試したりできる。

</details>

<details>
<summary>C/C++ との違い（メリット・デメリット）（クリックして詳細を表示）</summary>

C/C++（Pico SDK）と MicroPython では、開発の流れや得意な領域が異なる。

| 比較項目 | MicroPython | C/C++（Pico SDK） |
|---|---|---|
| **コードの書きやすさ** | 文法がシンプルで短く書けるため、初心者やプロトタイピング（試作）に向いている | 型宣言やポインタ、ビルド設定などが必要で学習コストが高い |
| **変更の反映スピード** | ファイルを保存してボードへ転送するだけで試せるため、試行錯誤が速い | ソースコード変更のたびに CMake 設定やビルド（`.uf2` 生成）が必要になる |
| **実行速度・メモリ効率** | インタプリタ／バイトコード実行のため、C/C++ より処理速度は遅くメモリも消費する | ネイティブ機械語として動作するため、高速処理・リアルタイム制御・省メモリに強い |
| **ハードウェア制御・ライブラリ** | 標準ライブラリやボード向けモジュールが揃っているが、細かい低レベル制御や最新 SDK 機能の追従は C/C++ が有利 | レジスタ操作や割込み、FreeRTOS など細かい制御や最新 SDK 機能へ直接アクセスしやすい |

</details>

<details>
<summary>使用ツールとバージョン目安・構成図（クリックして詳細を表示）</summary>

MicroPython 開発を始めるにあたり、以下のツールとファームウェアを使用する。

- **Visual Studio Code（VS Code）**: エディタ本体（`v1.137.0` 以降を推奨。Windows 11 環境を想定）
- **Raspberry Pi Pico 拡張機能**: `Raspberry Pi Pico: New Project` によるプロジェクト作成や管理を行う拡張機能
- **MicroPico 拡張機能**: MicroPython のファイル転送や REPL 操作を行う拡張機能
- **Python**: PC 側の実行環境（`3.10` 以降を推奨）
- **MicroPython ファームウェア（`.uf2`）**: 使用するボード（Raspberry Pi Pico W または Raspberry Pi Pico 2 W）向けの公式 `.uf2` ファイル（MicroPython 公式サイトから入手する最新版）

</details>

#### 9.1.1 MicroPython ファームウェアの書込み手順

以下の手順で MicroPython ファームウェアを対象ボードへ書込み、MicroPython 動作状態にする。

1. ブラウザで [MicroPython 公式サイトのダウンロードページ](https://micropython.org/download/) を開く。  
2. 使用するボード（`Pico W` または `Pico 2 W`）のページを開き、最新の MicroPython ファームウェア（`.uf2` ファイル）をダウンロードする。  
   <img src="images/p5/p5_9_pico_download.png" alt="Pico ファームウェア選択" width="600">  
3. 対象ボード本体の **BOOTSEL** ボタンを押下しながら、USB ケーブルで対象ボードと PC を接続する。  
4. PC 上にストレージドライブ（Pico W は `RPI-RP2`、Pico 2 W は `RP2350`）が表示されたら、**BOOTSEL** ボタンを離す。  
5. ダウンロードした `.uf2` ファイルを、表示されたストレージドライブの直下にコピーする。  
6. 認識したドライブの直下にファイルをペーストする。  
> 確認: ペースト後、ドライブが切断されれば成功。


#### 9.1.2 VS Code 拡張機能の確認と導入手順

本項では、[1.1.2 VS Code 拡張機能のインストール](#112-vs-code-拡張機能のインストール) での **Raspberry Pi Pico** インストールに伴い導入されている拡張機能を確認し、必要に応じて **MicroPico** 拡張機能を導入する。

1. VS Code を起動する。  
2. 左側のアクティビティバーにある「拡張機能」アイコンをクリックする。  
3. 拡張機能の **インストール済** 項目に **Raspberry Pi Pico**（発行元: **raspberry-pi**）と **MicroPico** が表示されていることを確認する。  
   > 注意: **Raspberry Pi Pico** が未導入の場合は、[1.1.2 VS Code 拡張機能のインストール](#112-vs-code-拡張機能のインストール) の手順でインストールを行うこと。  
4. **MicroPico** が表示されていない場合は、検索ボックスに `MicroPico` と入力して検索する。  
5. 検索結果の **MicroPico** を選択し、「インストール」ボタンをクリックする。  
   <img src="images/p5/p5_9_extension_download.png" alt="Raspberry Pi アイコン選択" width="300">  

> 確認: 拡張機能の **インストール済** 項目に **Raspberry Pi Pico** と **MicroPico** の両方が表示されれば成功。

---

### 9.2 基本操作

この節では、MicroPython による開発の基本操作を示す。

#### 9.2.1 プロジェクトの作成
この項では、VS Code 上で新規 MicroPython プロジェクトを作成する手順を記載する。  
以下の手順で MicroPython 用のプロジェクトを作成する。

1. VS Code を起動する。  
2. 左側のアクティビティバーにある **Raspberry Pi** のアイコンをクリックする。  
   <img src="images/p5/p5_9_VSCode_RaspberryPiOpen.png" alt="Raspberry Pi アイコン選択" width="250">  
3. サイドバーの **Project** メニューから **New MicroPython Project** をクリックする。  
   <img src="images/p5/p5_9_new_project.png" alt="New Project 選択" width="250">  
4. プロジェクト作成画面が開いたら、**Name** に任意のプロジェクト名（半角英数字）を入力する。  
   <img src="images/p5/p5_9_project_name.png" alt="プロジェクト名入力" width="400">  
5. **Location** の **Change** をクリックし、プロジェクトを保存するフォルダを選択する。  
   <img src="images/p5/p5_9_location.png" alt="保存先フォルダ選択" width="400">  
6. **Create** ボタンをクリックする。  
   <img src="images/p5/p5_9_create_btn.png" alt="Create ボタン押下" width="400">  

> 確認: 新しいウィンドウでプロジェクトが開き、プロジェクト内にデフォルト生成されるファイルである `blink.py` が生成されていれば成功。  
   <img src="images/p5/p5_9_create_blink.png" alt="blink.py 生成確認" width="400">  

---

#### 9.2.2 対話モード（REPL）の基本操作
この項では REPL の基本操作を示す。題材として REPL 上からオンボード LED を操作する。

<details>
<summary>REPL の概要（クリックして詳細を表示）</summary>

**REPL（Read-Eval-Print Loop）** とは、対象ボード上で Python のプログラムを 1 行ずつ入力し、その場で評価・実行して結果を表示する対話型の実行環境である。  
ファイルを作成・保存しなくても、LED の点灯確認や計算処理、関数・モジュールの動作確認をリアルタイムに試すことができる。  

</details>

以下の手順で REPL を表示し、対話コンソール上からオンボード LED を操作する。

1. [9.2.1 プロジェクトの作成](#921-プロジェクトの作成) を参照し、新規プロジェクトを作成する（作成済みのプロジェクトを開いた状態の VS Code を使用する場合は手順 2 へ進む）。  
2. VS Code を立ち上げた状態で、対象ボード本体と PC をデータ通信対応の USB ケーブルで接続する。  
3. 画面下部に REPL 用のターミナルタブ（プロンプト `>>>`）が自動的に表示されたことを確認する。  
   <img src="images/p5/p5_9_repl_terminal.png" alt="プロジェクト名入力" width="400">  
    > 注意: ターミナルタブが自動的に表示されない場合は、`Ctrl + @` キーを押下してパネルを表示する。  
4. REPL コンソール（`>>>`）に `from machine import Pin` と入力して `Enter` キーを押下する。  
5. REPL コンソールに `led = Pin("LED", Pin.OUT)` と入力して `Enter` キーを押下する。  
   <img src="images/p5/p5_9_repl_command.png" alt="REPL" width="400">  
6. REPL コンソールに `led.value(1)` と入力して `Enter` キーを押下する。  
   <img src="images/p5/p5_9_repl_ledoff.png" alt="LED OFF" width="400">  
7. REPL コンソールに `led.value(0)` と入力して `Enter` キーを押下する。  
   <img src="images/p5/p5_9_repl_ledon.png" alt="LED ON" width="400">  
> 確認: 項目 6 の実行時に LED の点灯、項目 7 の実行時に LED の消灯を確認すれば成功。  

---

#### 9.2.3 ボードへのファイル保存
この項では、PC 上で作成した Python ファイルを対象ボード内部のフラッシュメモリへ保存し、REPL から `import` して実行する操作を示す。

<details>
<summary>ボードへのファイル保存について（クリックして詳細を表示）</summary>

PC 上で作成した Python ファイル（例: `led_blink.py`）を対象ボード内部のフラッシュメモリへアップロードすると、ボード側にプログラムファイルを保存できる。  
`main.py` 以外のファイル名で保存したプログラムは電源投入時に自動実行されず、REPL 上で `import ファイル名`（`.py` は不要）と入力することで任意のタイミングで呼び出して実行できる。

</details>

以下の手順で Python ファイルをボードへ保存し、REPL からインポートして実行する。

1. [9.2.1 プロジェクトの作成](#921-プロジェクトの作成) を参照し、新規プロジェクトを作成する（作成済みのプロジェクトを開いた状態の VS Code を使用する場合は手順 2 へ進む）。  
2. VS Code を立ち上げた状態で、対象ボード本体と PC をデータ通信対応の USB ケーブルで接続する。  
3. 画面下部に REPL 用のターミナルタブ（プロンプト `>>>`）が自動的に表示されたことを確認する。  
   <img src="images/p5/p5_9_repl_terminal.png" alt="プロジェクト名入力" width="400">  
    > 注意: ターミナルタブが自動的に表示されない場合は、`Ctrl + @` キーを押下してパネルを表示する。  
4. VS Code のエクスプローラーで、プロジェクトフォルダ直下に `led_blink.py` を新規作成する。  
   <img src="images/p5/p5_9_led_blink_create.png" alt="led_blink.py 作成" width="200">  
5. 作成した `led_blink.py` に以下のコードを記述する。  

   <details>
   <summary>led_blink.py の記述内容（クリックして詳細を表示）</summary>

   ```python
   import time              # 待機処理（sleep）を行うためのモジュールを読み込む
   from machine import Pin  # GPIO ピンを制御するためのクラスを読み込む

   # Pico W / Pico 2 W のオンボード LED ピンを出力設定で初期化する
   led = Pin("LED", Pin.OUT)

   # オンボード LED を 3 回点滅させる
   for i in range(3):
       led.value(1)         # オンボード LED を点灯する
       time.sleep(0.5)      # 0.5 秒待機する
       led.value(0)         # オンボード LED を消灯する
       time.sleep(0.5)      # 0.5 秒待機する
   ```

   </details>

6. `Ctrl + S` キーを押下して `led_blink.py` を保存する。  
7. エクスプローラータブで `led_blink.py` を右クリックする。  
8. 表示されたメニューの **MicroPico >** から **Upload File to Board** をクリックしてファイルをボードへ保存する。  
   <img src="images/p5/p5_9_led_blink_upload.png" alt="ファイルアップロード" width="400">  
   > 確認: 画面右下に `[led_blink.py の絶対パス] was uploaded successfully.` と表示されればアップロード成功。     
   <img src="images/p5/p5_9_led_blink_upload_successfully.png" alt="ファイルアップロード成功" width="400">  

---

#### 9.2.4 main.py の自動実行
この項では、電源投入時や再起動時にプログラムを自動実行させるための `main.py` の配置と動作確認を行う。

<details>
<summary>main.py の自動実行について（クリックして詳細を表示）</summary>

MicroPython では、ボード内部のストレージ直下に `main.py` というファイル名でプログラムを保存すると、**電源投入時やリセット（再起動）時に自動的に `main.py` が起動** する。  
PC と接続せずに USB 充電器やモバイルバッテリーなどで単体動作させたい場合に使用する。

</details>

以下の手順で `main.py` をボードへ転送し、USB 再接続後に自動実行されることを確認する。

1. [9.2.1 プロジェクトの作成](#921-プロジェクトの作成) を参照し、新規プロジェクトを作成する（[9.2.3 ボードへのファイル保存](#923-ボードへのファイル保存) と同じプロジェクトを開いた状態の VS Code を使用する場合は手順 2 へ進む）。  
2. VS Code を立ち上げた状態で、対象ボード本体と PC をデータ通信対応の USB ケーブルで接続する。  
3. 画面下部に REPL 用のターミナルタブ（プロンプト `>>>`）が自動的に表示されたことを確認する。  
   <img src="images/p5/p5_9_repl_terminal.png" alt="プロジェクト名入力" width="400">  
   > 注意: ターミナルタブが自動的に表示されない場合は、`Ctrl + @` キーを押下してパネルを表示する。  
4. VS Code のエクスプローラーで、プロジェクトフォルダ直下に `main.py` を新規作成する。  
   <img src="images/p5/p5_9_main_create.png" alt="main.py 作成" width="200">  
5. 作成した `main.py` に以下のコードを記述する。  

   <details>
   <summary>main.py の記述内容（クリックして詳細を表示）</summary>

   ```python
   import time              # 待機処理（sleep）を行うためのモジュールを読み込む
   from machine import Pin  # GPIO ピンを制御するためのクラスを読み込む

   # Pico W / Pico 2 W のオンボード LED ピンを出力設定で初期化する
   led = Pin("LED", Pin.OUT)

   while True:
       # オンボード LED を点灯する
       led.value(1)
       time.sleep(0.5)  # 0.5 秒待機する

       # オンボード LED を消灯する
       led.value(0)
       time.sleep(0.5)  # 0.5 秒待機する
   ```

   </details>

6. `Ctrl + S` キーを押下して `main.py` を保存する。  
7. エクスプローラータブで `main.py` を右クリックする。  
8. 表示されたメニューの **MicroPico >** から **Upload File to Board** をクリックして `main.py` をボードへ転送する。  
   <img src="images/p5/p5_9_main_upload.png" alt="ファイルアップロード" width="400">  
9. 対象ボードから USB ケーブルをいったん取り外す。  
10. 対象ボードへ再度 USB ケーブルを接続する。  
11. コマンドパレットから `MicroPico: Restart Board and Show Output` を選択する。  
   <img src="images/p5/p5_9_command_palette.png" alt="コマンドパレット" width="400">  
> 確認: `main.py` が実行（LED が約 0.5 秒間隔で自動的に点滅）されれば成功。  

---

### 9.3 題材 1: LED 点滅
本節では、MicroPython で [4.1 題材 1: LED 点滅](#41-題材-1-led-点滅) と同様のプログラムを作成する手順を示す。

#### 9.3.1 題材 1 で作成するもの
対象ボード上にある LED を点滅させるプログラムを作成する。

#### 9.3.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、接続を行う。

#### 9.3.3 題材 1 のプロジェクト作成
以下の手順で MicroPython のプロジェクトを作成する。

1. 左側のアクティビティバーにある Raspberry Pi のアイコンをクリックする。
2. サイドバーから New MicroPython Project をクリックする。
   <br><img src="./images/p5/p5_9.3_Make_Python_Project_01.png" width="300">
3. プロジェクト作成画面が開いたら、Name に任意のプロジェクト名（半角英数字）を入力する。
4. Create ボタンをクリックする。
	<br><img src="./images/p5/p5_9.3_Make_Python_Project_02.png" width="300">

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `blink.py` が生成されていれば成功。
><br><img src="./images/p5/p5_9.3_Make_Python_Project_03.png" width="300">

#### 9.3.4 コーディング
以下の手順で MicroPython のコーディングを行う。

1. プロジェクト内にある `blink.py` を削除する。
2. プロジェクト内に `main.py` を作成する。

	<details><summary>ファイル名と自動実行について</summary>
	
	標準的な MicroPython の仕様において、対象ボードに書き込んだ `.py` ファイルのうち `main.py` と `boot.py` の 2 つは、起動時に自動実行される。
	<br>本節では作成したプログラムを自動実行させるため、`blink.py`（デフォルトのファイル名）を削除し、`main.py` に変更している。

	| ファイル名 | 実行タイミング | 主な用途 |
	|:-|:-|:-|
	| `boot.py` | 起動時（最初） | 初期設定 |
	| `main.py` | 起動時（`boot.py` の後） | メイン処理 |
	| その他の `.py` | 実行指示・呼び出し時 | 個別の機能・処理 |

	≪未定≫参考: [MicroPython 公式 - Reset and Boot Sequence](https://docs.micropython.org/en/latest/reference/reset_boot.html)

	</details>
	<br>

3. `main.py` の内容を以下に変更する。

	<details>
	<summary>main.py の変更（クリックして詳細を表示）</summary>

	```python
	from machine import Pin
	from time import sleep_ms

	# オンボードLEDを出力として設定する
	led = Pin("LED", Pin.OUT)

	# LEDの点滅処理を繰り返す
	while True:

		# オンボードLEDを点灯させる
		led.value(1)

		# 500ミリ秒（0.5秒）待機する
		sleep_ms(500)

		# オンボードLEDを消灯させる
		led.value(0)

		# 500ミリ秒（0.5秒）待機する
		sleep_ms(500)
	```

	</details>

#### 9.3.5 ビルド
標準的な MicroPython の仕様において、C/C++ のような事前ビルドは不要であるため、必要な操作手順はない。

#### 9.3.6 書込み
以下の手順で対象ボードに MicroPython のコードを書き込む。

1. `main.py` を保存する。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. `main.py` を右クリックし、`Upload File to Board` を選択する。
    <br><img src="./images/p5/p5_9.3_Upload_Main_to_Board.png" width="300">

> 確認: VS Code 右下に、下記のポップアップが表示されれば成功。
>	<br><img src="./images/p5/p5_9.3_Writing_Finish.png" width="300">

#### 9.3.7 動作確認
1.  キーボードで `Ctrl + Shift + P` キーを押下し、コマンドパレットを開く。
2.  コマンドパレットから `Restart Board and Show Output` を選択する。
    <br><img src="./images/p5/p5_9.3_Ctrl+Shift+P_Writing_Board.png" width="300">

> 確認: 対象ボードのオンボード LED が 0.5 秒の間隔で点滅していれば成功。

### 9.4 題材 2: ボタン入力
本節では、MicroPython で [4.2 題材 2: ボタン入力](#42-題材-2-ボタン入力) と同様のプログラムを作成する手順を示す。

#### 9.4.1 題材 2 で作成するもの
対象ボードのタクトスイッチを押下すると、オンボードの LED が点灯するプログラムを作成する。

#### 9.4.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、接続を行う。

#### 9.4.3 題材 2 のプロジェクト作成
以下の手順で MicroPython のプロジェクトを作成する。

1. 左側のアクティビティバーにある Raspberry Pi のアイコンをクリックする。
2. サイドバーから New MicroPython Project をクリックする。
   <br><img src="./images/p5/p5_9.3_Make_Python_Project_01.png" width="300">
3. プロジェクト作成画面が開いたら、Name に任意のプロジェクト名（半角英数字）を入力する。
4. Create ボタンをクリックする。
	<br><img src="./images/p5/p5_9.3_Make_Python_Project_02.png" width="300">

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `blink.py` が生成されていれば成功。
><br><img src="./images/p5/p5_9.3_Make_Python_Project_03.png" width="300">

#### 9.4.4 コーディング
以下の手順で MicroPython のコーディングを行う。

1. プロジェクト内にある `blink.py` を削除する。
2. プロジェクト内に `main.py` を作成する。
3. `main.py` の内容を以下に変更する。

	<details>
	<summary>main.py の変更（クリックして詳細を表示）</summary>

	```python
	from machine import Pin, disable_irq, enable_irq
	from time import ticks_us, ticks_diff, sleep_ms

	# ボタンを接続するGPIO番号
	BUTTON_PIN = 14

	# チャタリングを除去するための待ち時間（20ミリ秒）
	DEBOUNCE_TIME_US = 20000

	# ボタンの状態変化を通知するフラグ
	button_changed = False

	# 最後に割込みが発生した時刻
	interrupt_time = 0

	# GPIO割込み発生時に呼び出される関数
	def gpio_callback(pin):
		global button_changed, interrupt_time

		# ボタンの状態変化を通知する
		button_changed = True

		# 割込みが発生した時刻を記録する
		interrupt_time = ticks_us()

	# オンボードLEDを出力として設定し、消灯する
	led = Pin("LED", Pin.OUT)
	led.value(0)

	# ボタン用GPIOを入力モードに設定する
	# 内部プルアップ抵抗を有効にする
	button = Pin(BUTTON_PIN, Pin.IN, Pin.PULL_UP)

	# 前回確定したボタンの状態
	button_pressed = False

	# GPIOの立ち下がり・立ち上がりで割込みを有効にする
	button.irq(
		trigger=Pin.IRQ_FALLING | Pin.IRQ_RISING,
		handler=gpio_callback,
		hard=True
	)

	# メインループ
	while True:

		# ボタンの状態変化が通知されている場合
		if button_changed:

			# 割込みを一時停止する
			irq_state = disable_irq()

			# 最後の割込みから20ミリ秒経過したか確認する
			if ticks_diff(ticks_us(), interrupt_time) >= DEBOUNCE_TIME_US:

				# GPIOの現在の状態を読み取る
				# LOWなら押下中、HIGHなら未押下
				current_state = (button.value() == 0)

				# 状態変化の通知を解除する
				button_changed = False

				# 割込みを再開する
				enable_irq(irq_state)

				# ボタンの状態が変化した場合
				if current_state != button_pressed:

					# ボタンの状態を更新する
					button_pressed = current_state

					# 押下中はLEDを点灯し、未押下時は消灯する
					led.value(button_pressed)

			else:
				# チャタリングが収まっていないため割込みを再開する
				enable_irq(irq_state)

		# ループ処理によるCPUの負荷軽減
		sleep_ms(1)
	```

	</details>

#### 9.4.5 ビルド
標準的な MicroPython の仕様において、C/C++ のような事前ビルドは不要であるため、必要な操作手順はない。

#### 9.4.6 書込み
以下の手順で対象ボードに MicroPython のコードを書き込む。

1. `main.py` を保存する。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. `main.py` を右クリックし、`Upload File to Board` を選択する。
    <br><img src="./images/p5/p5_9.3_Upload_Main_to_Board.png" width="300">

> 確認: VS Code 右下に、下記のポップアップが表示されれば成功。
><br><img src="./images/p5/p5_9.3_Writing_Finish.png" width="300">

#### 9.4.7 動作確認
1. キーボードで `Ctrl + Shift + P` キーを押下し、コマンドパレットを開く。
2. コマンドパレットから `Restart Board and Show Output` を選択する。
   <br><img src="./images/p5/p5_9.3_Ctrl+Shift+P_Writing_Board.png" width="300">
3. 対象ボードのタクトスイッチを押下する。

> 確認: タクトスイッチを押下すると LED が点灯し、離すと消灯すれば成功。


### 9.5 題材 3: UART 出力
本節では、MicroPython で [4.3 題材 3: UART 出力](#43-題材-3-uart-出力) と同様のプログラムを作成する手順を示す。

#### 9.5.1 題材 3 で作成するもの
UART を利用してシリアルターミナルにボタンを押下した回数をメッセージ出力するプログラムを作成する。

#### 9.5.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、接続を行う。

#### 9.5.3 題材 3 のプロジェクト作成
以下の手順で MicroPython のプロジェクトを作成する。

1. 左側のアクティビティバーにある Raspberry Pi のアイコンをクリックする。
2. サイドバーから New MicroPython Project をクリックする。
   <br><img src="./images/p5/p5_9.3_Make_Python_Project_01.png" width="300">
3. プロジェクト作成画面が開いたら、Name に任意のプロジェクト名（半角英数字）を入力する。
4. Create ボタンをクリックする。
	<br><img src="./images/p5/p5_9.3_Make_Python_Project_02.png" width="300">

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `blink.py` が生成されていれば成功。
><br><img src="./images/p5/p5_9.3_Make_Python_Project_03.png" width="300">

#### 9.5.4 コーディング
以下の手順で MicroPython のコーディングを行う。

1. プロジェクト内にある `blink.py` を削除する。
2. プロジェクト内に `main.py` を作成する。
3. `main.py` の内容を以下に変更する。

	<details>
	<summary>main.py の変更（クリックして詳細を表示）</summary>

	```python
	from machine import Pin, UART, disable_irq, enable_irq
	from time import ticks_us, ticks_diff, sleep_ms

	# ボタンを接続するGPIO番号
	BUTTON_PIN = 14

	# UARTの通信設定
	UART_TX_PIN = 0
	UART_RX_PIN = 1
	UART_BAUD_RATE = 115200

	# チャタリングを除去するための待ち時間（20ミリ秒）
	DEBOUNCE_TIME_US = 20000

	# ボタンの状態変化を通知するフラグ
	button_changed = False

	# 最後に割込みが発生した時刻
	interrupt_time = 0

	# GPIO割込み発生時に呼び出される関数
	def gpio_callback(pin):
		global button_changed, interrupt_time

		# ボタンの状態変化を通知する
		button_changed = True

		# 割込みが発生した時刻を記録する
		interrupt_time = ticks_us()

	# UARTを初期化する
	uart = UART(
		0,
		baudrate=UART_BAUD_RATE,
		tx=Pin(UART_TX_PIN),
		rx=Pin(UART_RX_PIN),
		bits=8,
		parity=None,
		stop=1
	)

	# ボタン用GPIOを入力モードに設定する
	# 内部プルアップ抵抗を有効にする
	button = Pin(BUTTON_PIN, Pin.IN, Pin.PULL_UP)

	# ボタンの押下回数
	press_count = 0

	# 前回確定したボタンの状態
	button_pressed = False

	# GPIOの立ち下がり・立ち上がりで割込みを有効にする
	button.irq(
		trigger=Pin.IRQ_FALLING | Pin.IRQ_RISING,
		handler=gpio_callback,
		hard=True
	)

	# メインループ
	while True:

		# ボタンの状態変化が通知されている場合
		if button_changed:

			# 割込みを一時停止する
			irq_state = disable_irq()

			# 最後の割込みから20ミリ秒経過したか確認する
			if ticks_diff(ticks_us(), interrupt_time) >= DEBOUNCE_TIME_US:

				# GPIOの現在の状態を読み取る
				current_state = (button.value() == 0)

				# 状態変化の通知を解除する
				button_changed = False

				# 割込みを再開する
				enable_irq(irq_state)

				# ボタンの状態が変化した場合
				if current_state != button_pressed:

					# ボタンの状態を更新する
					button_pressed = current_state

					# ボタンを押下した場合のみカウントする
					if button_pressed:

						# 押下回数を1増やす
						press_count += 1

						# UARTからメッセージを出力する
						uart.write(
							"押下回数: {}回\r\n".format(press_count).encode("utf-8")
						)

			else:
				# チャタリングが収まっていないため割込みを再開する
				enable_irq(irq_state)

		# ループ処理によるCPUの負荷軽減
		sleep_ms(1)
	```

	</details>

#### 9.5.5 ビルド
標準的な MicroPython の仕様において、C/C++ のような事前ビルドは不要であるため、必要な操作手順はない。

#### 9.5.6 書込み
以下の手順で対象ボードに MicroPython のコードを書き込む。

1. `main.py` を保存する。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. `main.py` を右クリックし、`Upload File to Board` を選択する。
    <br><img src="./images/p5/p5_9.3_Upload_Main_to_Board.png" width="300">

> 確認: VS Code 右下に、下記のポップアップが表示されれば成功。
><br><img src="./images/p5/p5_9.3_Writing_Finish.png" width="300">

#### 9.5.7 動作確認

1. [2.1.2 デバッグプローブ経由の接続](#212-デバッグプローブ経由の接続) を参照し、Tera Term との接続を行う。
	> 注意: Tera Term との接続時、MicroPico が使用する COM ポートも表示されるが、デバッグプローブ側の COM ポートを選択すること。
2. キーボードで `Ctrl + Shift + P` キーを押下し、コマンドパレットを開く。
3. コマンドパレットから `Restart Board and Show Output` を選択する。
   <br><img src="./images/p5/p5_9.3_Ctrl+Shift+P_Writing_Board.png" width="300">
4. 対象ボードのタクトスイッチを複数回押下する。

> 確認: 手順 4 の実行時、タクトスイッチの押下 1 回ごとに、Tera Term に「**押下回数: （実際の押下回数）回**」が表示されれば成功。


### 9.6 題材 4: タイマ割込み
本節では、MicroPython で [4.4 題材 4: タイマ割込み](#44-題材-4-タイマ割込み) と同様のプログラムを作成する手順を示す。

#### 9.6.1 題材 4 で作成するもの
タイマ割込みを用いて、0.5 秒ごとにオンボードの LED の点灯・消灯を切り替えるプログラムを作成する。

#### 9.6.2 配線
対象ボードと機材の配線は、[4.1.2 配線](#412-配線) の項目を参照し、接続を行う。

#### 9.6.3 題材 4 のプロジェクト作成
以下の手順で MicroPython のプロジェクトを作成する。

1. 左側のアクティビティバーにある Raspberry Pi のアイコンをクリックする。
2. サイドバーから New MicroPython Project をクリックする。
   <br><img src="./images/p5/p5_9.3_Make_Python_Project_01.png" width="300">
3. プロジェクト作成画面が開いたら、Name に任意のプロジェクト名（半角英数字）を入力する。
4. Create ボタンをクリックする。
	<br><img src="./images/p5/p5_9.3_Make_Python_Project_02.png" width="300">

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `blink.py` が生成されていれば成功。
><br><img src="./images/p5/p5_9.3_Make_Python_Project_03.png" width="300">

#### 9.6.4 コーディング
以下の手順で MicroPython のコーディングを行う。

1. プロジェクト内にある `blink.py` を削除する。
2. プロジェクト内に `main.py` を作成する。
3. `main.py` の内容を以下に変更する。

	<details>
	<summary>main.py の変更（クリックして詳細を表示）</summary>

	```python
	from machine import Pin, Timer
	from time import sleep_ms

	# タイマ割込みによって変更されるLEDの状態
	led_state = False

	# タイマ割込み時に呼び出される関数
	def timer_callback(timer):
		global led_state

		# LEDの状態を反転させる
		led_state = not led_state

	# オンボードLEDを出力として設定する
	led = Pin("LED", Pin.OUT)

	# 起動時にLEDを消灯する
	led.value(0)

	# メインループ側の現在のLEDの状態
	current_led_state = False

	# タイマを生成する
	timer = Timer()

	# 0.5秒間隔でタイマ割込みを発生させる
	# タイマ割込みが発生するたびにtimer_callback関数を呼び出す
	timer.init(
		period=500,
		mode=Timer.PERIODIC,
		callback=timer_callback,
		hard=True
	)

	# メインループ
	while True:

		# タイマ割込みによってLEDの状態が変わったか確認する
		if led_state != current_led_state:

			# LEDの状態を更新する
			current_led_state = led_state

			# LEDを点灯・消灯させる
			led.value(current_led_state)

		# ループ処理によるCPUの負荷軽減
		sleep_ms(1)
	```

	</details>

#### 9.6.5 ビルド
標準的な MicroPython の仕様において、C/C++ のような事前ビルドは不要であるため、必要な操作手順はない。

#### 9.6.6 書込み
以下の手順で対象ボードに MicroPython のコードを書き込む。

1. `main.py` を保存する。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. `main.py` を右クリックし、`Upload File to Board` を選択する。
    <br><img src="./images/p5/p5_9.3_Upload_Main_to_Board.png" width="300">

> 確認: VS Code 右下に、下記のポップアップが表示されれば成功。
><br><img src="./images/p5/p5_9.3_Writing_Finish.png" width="300">

#### 9.6.7 動作確認
1. キーボードで `Ctrl + Shift + P` キーを押下し、コマンドパレットを開く。
2. コマンドパレットから `Restart Board and Show Output` を選択する。
   <br><img src="./images/p5/p5_9.3_Ctrl+Shift+P_Writing_Board.png" width="300">

> 確認: 対象ボードのオンボード LED が 0.5 秒の間隔で点滅していれば成功。

### 9.7 デバッガの接続（配線図・写真）
デバッガ（デバッグプローブ）は使用しない。

### 9.8 デバッグの開始
本節では、MicroPython のデバッグの開始手順を示す。

1. VS Code にて任意のプロジェクトを開く。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. デバッグしたいソースファイル（〇〇.py）を右クリックする。
4. `MicroPico` → `Run Current File on Board` とクリックする。
	<br><img src="./images/p5/p5_9.8_MicroPython_Debug_Exe.png">

> 確認: ターミナルに画像のような表示があれば成功
>	<br><img src="./images/p5/p5_9.8_MicroPython_Debug_Start.png">

### 9.9 ブレークポイント・ステップ実行
本節では、[9.3 題材 1:LED 点滅](#93-題材1led点滅)のプロジェクトを用いて、ブレークポイント・ステップ実行についての確認手順を示す。

ブレークポイントやステップ実行によるデバッグは、[9.1 準備・開発環境構築](#91-準備開発環境構築)で構築した環境においては使用できない（MicroPico の機能として実装されていない）。
<br>そのため本節においては、ソースファイル内にデバッグ用のコードを追記し実行することで、疑似的にブレークポイント・ステップ実行を行う。

#### 9.9.1 ブレークポイントの確認
本項では MicroPython における疑似的なブレークポイントについて示す。
<br>`input()` には入力を受け付けるまでプログラムの処理が止まる仕様があるため、これを活用する。

1. [9.3 題材 1:LED 点滅](#93-題材1led点滅)のプロジェクトを開く。
2. 疑似ブレークポイントとして、ソースファイル内に下記の 2 行を追記する（追記場所は画像参照）。
	- `input("LED ON")`
	- `input("LED OFF")`
	<br><img src="./images/p5/p5_9.9.1_MicroPython_Debug_BreakPoint.png">
3. main.py を保存する。
4. [9.8 デバッグの開始](#98-デバッグの開始)を参照して、デバッグを開始する。
5. ターミナルに `LED ON` が表示されたら、キーボードで `半角スペース` → `Enter` と入力する。
	> 注意：本手順において、`input()` は「何らかの文字列 + Enter」で入力をする必要がある（**Enter のみでは入力が完了しない**）。

> 確認: 手順 5 の実行で、ターミナルに `LED OFF` が表示されれば成功
>   <br><img src="./images/p5/p5_9.9.1_MicroPython_Debug_BreakPoint_input2.png">

#### 9.9.2 ステップ実行の確認
本項では MicroPython における疑似的なステップ実行について示す。

[9.9.1 ブレークポイントの確認](#991-ブレークポイントの確認)で示した `input()` 関数を各処理の直前に追記することで、疑似的なステップ実行が可能となる。
<br>入力を行うたびに次の `input()` まで処理が進むため、プログラムを段階的に実行することが出来る。

### 9.10 変数・メモリ・レジスタの確認
本節では、変数・メモリ・レジスタについての確認手順を示す。

#### 9.10.1 変数の確認
本項では MicroPython における変数の確認手順を示す。
<br>確認をしたい処理の直後に `print()` で変数の値を表示させることで確認を行う。

1. [9.5 題材 3:UART 出力](#95-題材3uart出力)のプロジェクトを開く。
2. ソースファイル内に、画像のように下記の 1 行を追記する。
	<br>`print("≪デバッグ≫ press_countの値：", press_count)`
	<br><img src="./images/p5/p5_9.10.1_MicroPython_Debug_Variable.png">
3. [9.8 デバッグの開始](#98-デバッグの開始)を参照して、デバッグを開始する。
4. `press_count` の値を進めるため、**対象ボードのタクトスイッチを押す操作**を繰り返す。

> 確認: 手順 4 の実行によって、ターミナル上に表示される `press_count` の値が 1 ずつ増加していれば成功
>	<br><img src="./images/p5/p5_9.10.1_MicroPython_Debug_Variable_Check.png">

#### 9.10.2 メモリの確認
本項では MicroPython におけるメモリの確認手順を示す。
<br>なお、本項で指定している `0x20000000` は対象マイコンの RAM の先頭アドレスである。

1. 任意のプロジェクトを開く。
2. 対象ボードと PC が USB ケーブル（黒）で接続されていることを確認する。
3. ターミナル上で次のコマンドを入力する。
	<br>`import machine`
	<br><img src="./images/p5/p5_9.10.2_MicroPython_Debug_Memory_1.png">
4. ターミナル上で次のコマンドを入力する。
	<br>`machine.mem32[0x20000000]`
	<br><img src="./images/p5/p5_9.10.2_MicroPython_Debug_Memory_2.png">

> 確認: ターミナル上にメモリの値が表示されれば成功
> <br><img src="./images/p5/p5_9.10.2_MicroPython_Debug_Memory_3.png">

<details><summary>import machine について</summary>

`import machine` は、MicroPython が提供する machine モジュールを読み込むためのコードである。
<br>実行することで、マイコンのハードウェアを操作するための機能が使用可能になる。

</details>

<details><summary>machine.mem32 について</summary>

`machine.mem32` は、machine モジュールが提供するメモリアクセス機能である。
<br>指定したアドレスのデータを 32 bit 単位で読み書きできる。
<br>組み込み開発においてはメモリ・レジスタの確認に活用でき、該当するアドレスを[8. 参考資料](#8-参考資料)の公式データシートから特定できる。

</details>

#### 9.10.3 CPU レジスタの確認
[9.1 準備・開発環境構築](#91-準備開発環境構築)で構築した環境においては、CPU レジスタを直接確認するデバッグ機能は提供されていない。
<br>上記の理由から[6.4.3 CPU レジスタの確認](#643-cpuレジスタの確認)と同様の確認は困難であるため、本項では確認手順を扱わない。

#### 9.10.4 周辺機器レジスタの確認
本項では MicroPython における周辺機器レジスタの確認手順を示す。
<br>なお、本項で指定している `0xD0000004` は GPIO_IN レジスタのアドレスである。

1. [9.5 題材 3:UART 出力](#95-題材3uart出力)のプロジェクトを開く。
2. [9.8 デバッグの開始](#98-デバッグの開始)を参照して、デバッグを開始する。
3. ターミナル上で `Ctrl + C` を押し、プログラムの実行を中断する。
	<br><img src="./images/p5/p5_9.10.4_MicroPython_Debug_Ctrl+C.png">
4. ターミナル上で次のコマンドを入力する。
	<br>`import machine`
	<br><img src="./images/p5/p5_9.10.4_MicroPython_Debug_XPeripherals_Register_1.png">
5. 対象ボードのタクトスイッチを**押さず**、次のコマンドを入力する。
	<br>`machine.mem32[0xD0000004]`
	<br><img src="./images/p5/p5_9.10.4_MicroPython_Debug_XPeripherals_Register_2.png">
6. 対象ボードのタクトスイッチを**押しながら**、手順 5 と同じコマンドを実行する。
   	<br><img src="./images/p5/p5_9.10.4_MicroPython_Debug_XPeripherals_Register_3.png">

> 確認: ①手順 5 の実行で、タクトスイッチ**未押下**を意味する値が表示されていれば成功
><br>確認: ②手順 6 の実行で、タクトスイッチ**押下**を意味する値が表示されていれば成功
>	<br><img src="./images/p5/p5_9.10.4_MicroPython_Debug_XPeripherals_Register_Check.png">

<details><summary>確認している値について</summary>

本項における `machine.mem32` の出力は、アドレス `0xD0000004` から取得した 32 bit のデータを**10進数**にしたものである。
<br>32 bit データの各桁には、対応するピンの入力状態が反映されている。
<br>タクトスイッチが接続されたピンは **GP14** であり、対応する値は **右から15桁目** である。

| タクトスイッチの状態 | 2 進数（32 bit） | 10 進数（表示値） |
|:-|:-|:-|
| 未押下時 | 0000 0000 0000 0000 0`1`00 0000 0000 0001 | 16385 |
| 押下時 | 0000 0000 0000 0000 0`0`00 0000 0000 0001 | 1 |

</details>


<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->



