<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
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
| 0.2 | 2026/11/27 | 安田 創 | 第0章を追加 |
| 0.3 | 2026/11/27 | 安田 創 | 第1章を追加 |
| 0.4 | 2026/11/30 | 清水 玖也 | 第2章を追加 |
| 0.5 | 2026/12/1 | 安田 創 | 第3章を追加 |
| 0.6 | 2026/12/1 | 飯笹 良太 | 第4章を追加 |

---

## 0. 概要

### 0.1 この手順書でできること

本手順書は、**Raspberry Pi Pico W** および **Raspberry Pi Pico 2 W** を対象とした、C/C++ 言語による組込み開発の環境構築から実機での動作確認・デバッグまでの一連の手順をまとめたものです。

なお、本手順書内では用語を以下のように統一して記載します。

* **マイコン**: Raspberry Pi Pico W と Raspberry Pi Pico 2 W の両方を指す場合
* **Pico W** / **Pico 2 W**: それぞれのボード単体を指す場合

最後まで進めることで、以下の作業ができるようになります。

* **開発環境の構築**: Visual Studio Code（VS Code）と公式拡張機能を用いた C/C++ ビルド環境のセットアップ
* **プロジェクトの作成とビルド**: 対象マイコン（Pico W / Pico 2 W）に合わせた新規プロジェクトの作成とビルド
* **基本機能の実装（RTOS なし）**: LED 点滅（題材 1）、ボタン入力（題材 2）、UART 出力（題材 3）、タイマ割込み（題材 4）の実装と実機での動作確認
* **マルチタスクの実装（FreeRTOS）**: FreeRTOS の導入・設定、および複数タスク（題材 5）、タスク間通信（題材 6）の実装
* **実機デバッグとログ確認**: Raspberry Pi デバッグプローブを用いた書込み、ブレークポイント・ステップ実行、変数・レジスタ確認、およびシリアルターミナルでの UART ログ確認
* **MicroPython による開発（発展）**: MicroPython 環境の構築と基本題材（題材 1 〜 4）の実装・デバッグ

---

### 0.2 必要な機材

開発および実機検証を進めるにあたり、以下の機材を準備してください。

| 品名 | 数量 | 備考 |
|---|---|---|
| Raspberry Pi Pico W / Pico 2 W | 1 人 1 台 | 開発するボード |
| Raspberry Pi デバッグプローブ | 1 人 1 台 | デバッグ・UART 接続 |
| USB ケーブル（データ通信対応） | 1 人 2 本 | マイコン用(黒)<br>デバッグプローブ用(白) |
| ブレッドボード・ジャンパ線 | 1 人 1 式 | 配線 |
| タクトスイッチ | 1 人 1 個 | 題材 2（ボタン入力） |

> 注意: USB ケーブルは必ずデータ通信対応のものを使用すること。充電専用ケーブルでは PC に認識されない。

---

### 0.3 前提知識・事前準備

本手順書を進めるにあたり、以下の知識および環境が事前に準備されていることを前提とします。未完了の項目がある場合は、先に該当する手順書を参照して準備を整えてください。

#### 0.3.1 前提とする基礎知識

* **Windows の基本操作**: エクスプローラーでのファイル操作、デバイスマネージャーでの COM ポート確認、およびコマンドプロンプトの基本的な操作ができること
* **C/C++ 言語の基礎文法**: 変数、関数、ヘッダファイル（`.h` / `.hpp`）とソースファイル（`.c` / `.cpp`）の基本的な構造を理解していること
* **Pico W / Pico 2 W の基本仕様**: 自身が使用するマイコン（RP2040 搭載の Pico W か、RP2350 搭載の Pico 2 W か）を把握しており、BOOTSEL ボタンや SWD デバッグ端子、GPIO ピン配置の概要を理解していること

#### 0.3.2 事前準備（環境・ツール）

* **開発用 PC の用意**: Windows 11（64 bit）推奨。USB ポートが 2 口以上空きがあること（不足する場合は USB ハブを用意すること）
* **Visual Studio Code（VS Code）のインストール**: 最新版の VS Code が開発用 PC にインストール済みであること

---

## 1. 開発環境構築

本章では、マイコン開発に必要なソフトウェア（シリアルターミナル・VS Code 拡張機能）およびドライバのインストールを行います。

> 注意: Visual Studio Code（VS Code）のインストールは、「0.3 前提知識・事前準備」にて完了していることを前提とする。未完了の場合は先に準備を済ませること。

---

### 1.1 ツールのインストール

#### 1.1.1 Tera Term のインストール

本節では、PC とマイコンをシリアル通信で接続し、データの送受信や確認をするために使用する Tera Term のインストール手順を記載する。  
なお、Tera Term が PC にインストールされていない場合のみ、本節の手順を実施すること。

1. 下記のリンクより、Tera Term 公式 GitHub にアクセスする。  
   [Tera Term 公式 GitHub](https://github.com/TeraTermProject/teraterm/releases)
2. Tera Term 5.7.1 の Assets から **teraterm-5.7.1-x64.exe** をダウンロードする。  
   ![TeraTermダウンロード画面](images/p1/p1_1_TeraTermDownLoad.png)
3. ダウンロードした **teraterm-5.7.1-x64.exe** をダブルクリックする。  
   ![TeraTermダウンロード選択画面](images/p1/p1_1_TeraTermDownLoadSelect.png)
4. 「インストールモードの選択」画面が開いたら、**現在のユーザー用にインストール(M)(推奨)** を選択する。  
   ![インストールモードの選択画面](images/p1/p1_1_TeraTermInstallMode.png)
5. 「セットアップに使用する言語の選択」画面が開いたら、インストール中に利用する言語として **日本語** を選択し、「OK」を押下する。  
   ![セットアップ言語選択画面](images/p1/p1_1_TeraTermSetupLanguageSelect.png)
6. 「使用許諾契約書の同意」画面が開いたら、**同意する(A)** を選択する。  
   ![使用許諾契約書画面](images/p1/p1_1_TeraTermLicense.png)
7. **次へ(N)** を押下する。  
   ![使用許諾契約書次へ画面](images/p1/p1_1_TeraTermLicenseNext.png)
8. 「インストール先の指定」画面が開いたら、**次へ(N)** を押下する。  
   ![インストール先指定画面](images/p1/p1_1_TeraTermInstallLocate.png)
9. 「コンポーネントの選択」画面が開いたら、**次へ(N)** を押下する。  
   ![コンポーネントの選択画面](images/p1/p1_1_TeraTermComponent.png)
10. 「言語の選択」画面が開いたら、**日本語(J)** を選択し、**次へ(N)** を押下する。  
    ![言語の選択画面](images/p1/p1_1_TeraTermLangugae.png)
11. 「スタートメニューフォルダーの指定」画面が開いたら、**次へ(N)** を押下する。  
    ![スタートメニューフォルダーの指定画面](images/p1/p1_1_TeraTermStartMenu.png)
12. 「追加タスクの選択」画面が開いたら、**次へ(N)** を押下する。  
    ![追加タスクの選択画面](images/p1/p1_1_TeraTermAddTask.png)
13. 「インストールの準備完了」画面が開いたら、**インストール(I)** を押下する。  
    ![インストール準備完了](images/p1/p1_1_TeraTermSetupOK.png)

> 確認: 「Tera Term セットアップウィザードの完了」が表示されれば成功。  
> ![インストール完了画面](images/p1/p1_1_TeraTermInstallOK.png)

#### 1.1.2 VS Code 拡張機能のインストール

本節では、VS Code 上でマイコンのプロジェクト作成やビルド、デバッグを行うために使用する公式拡張機能 **Raspberry Pi Pico** のインストール手順を記載する。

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

> 注意: 拡張機能のインストール後、必要なツールや SDK の自動ダウンロードがバックグラウンドで実行される場合がある。画面右下の通知が消えるまで待つこと。また、同名の非公式拡張機能と間違えないよう、発行元が **raspberry-pi** であることを必ず確認すること。s

---

### 1.2 ドライバのインストール

使用するマイコンによって、ドライバインストールの要否が異なります。

* **Pico W を使用する場合**: Windows 環境で USB 通信・書込みを行うため、**Zadig** を用いてドライバをインストールする（以下の手順を実施）。
* **Pico 2 W を使用する場合**: Windows 標準ドライバで動作するため、本節の作業は**不要**。「1.3 インストールできたことの確認」へ進むこと。

#### 1.2.1 Zadig のダウンロードとドライバのインストール（Pico W のみ）

1. 下記のリンクより、Zadig 公式サイトにアクセスする。  
   [Zadig 公式サイト](https://zadig.akeo.ie/)  
   ![Zadig 公式サイト](images/p1/p1_2_zadig_site.png)
2. ページ内の Download 欄から最新版の **Zadig 2.x** をダウンロードする。  
   ![Zadig ダウンロードリンク](images/p1/p1_2_zadig_download.png)
3. Pico W 本体の **BOOTSEL ボタン** を押したまま、USB ケーブルで PC と接続する。
4. PC に接続したら、**BOOTSEL ボタン** から指を離す。
5. ダウンロードした **zadig-2.x.exe** をダブルクリックする。  
   ![Zadig 実行ファイル選択](images/p1/p1_2_zadig_DownlaodSelect.png)
6. 「ユーザーアカウント制御」画面が表示されたら、管理者権限で実行する。
7. Zadig が起動したら、メニューバーの **Options** をクリックする。  
   ![Options メニュー選択](images/p1/p1_2_zadig_options.png)
8. **List All Devices** をクリックしてチェックを入れる。  
   ![List All Devices 選択](images/p1/p1_2_zadig_list_all.png)
9. 上部のプルダウンメニューをクリックし、**RP2 Boot (Interface 1)** を選択する。  
   ![RP2 Boot (Interface 1) 選択](images/p1/p1_2_zadig_device.png)
10. 矢印（`->`）の右側にあるドライバ選択欄の矢印をクリックし、**WinUSB (v6.1.xxxx.xxxxx)** を選択する。  
    ![WinUSB ドライバ選択](images/p1/p1_2_zadig_winusb.png)
11. **Install Driver**（すでにドライバが入っている場合は **Reinstall Driver**）を押下する。  
    ![Install Driver ボタン押下](images/p1/p1_2_zadig_install.png)

> 確認: 「The driver was installed successfully.」のダイアログが表示されれば成功。確認後、「×」ボタンを押下して Zadig を閉じ、PC から Pico W の USB ケーブルを一度抜くこと。  
> ![ドライバインストール完了画面](images/p1/p1_2_zadig_ok.png)

> 注意: プルダウンメニューでは必ず **RP2 Boot (Interface 1)** を選択すること。PC に接続されているマウスやキーボードなど、別の USB 機器のドライバを誤って書き換えないよう十分注意すること。

---

### 1.3 インストールできたことの確認

ここまでの手順で必要なツールと環境が正しくセットアップできているかを確認します。

1. Windows のスタートメニューから **Tera Term** を起動し、起動ダイアログが表示されることを確認する。確認後、「キャンセル」を押して閉じる。  
   ![Tera Term 起動確認](images/p1/p1_3_TeraTermCheck.png)
2. VS Code を開き、左側のアクティビティバーにある **Raspberry Pi のアイコン** をクリックする。
3. サイドバーに「New C/C++ Project」「Import Project」などのメニューが表示されることを確認する。  
<table>
  <tr>
    <td><img src="images/p1/p1_3_VSCode_RaspberryPiOpen.png" width="250"></td>
    <td><img src="images/p1/p1_3_VSCode_RaspberryPiCheck.png" width="250"></td>
  </tr>
</table>
> 確認: Tera Term が正常に起動し、VS Code の Raspberry Pi 拡張機能メニューが表示されていれば成功。

---

## 2. シリアルターミナルの使い方
本手順書において、シリアルターミナルとして「Tera Term」を使用する。
<br>なお、[9.MicroPython](#9-micropython)においては「REPL」を使用する。

### 2.1 使用するツールと接続方法
本手順書においてシリアルターミナルとして使用するツールは、「Tera Term」である。
<br>本節ではその接続方法を説明する。
<br>接続方法は二種類ある。任意の接続方法でTeraTermと接続する。

#### 2.1.1 USB経由の接続

|必要な機材|概要|
|:-|:-|
|USBケーブル(黒)|マイコンとPCを接続する。|

1. マイコンとPCをUSBケーブルで接続する。
	>確認：[2.3 動作確認](#23-動作確認)にて、手順4の確認事項を満たせば成功

#### 2.1.2 デバッグプローブ経由の接続

|必要な機材|概要|
|:-|:-|
|デバッグプローブ|マイコンからUART通信を行うため使用する。|
|USBケーブル(白)|デバッグプローブとPCを接続する。|
|USBケーブル(黒)|通信には不要だが、通電のためPCと接続する。|

1. マイコンとデバッグプローブを画像のように接続する。
	<br><img src="./images/p1/p1_2_DebugProbe_UART_Connection.png" width="300">
2. マイコンとPCを、USB(黒)で接続する。
3. デバッグプローブとPCを、USB(白)で接続する。
	>確認：[2.3 動作確認](#23-動作確認)にて、手順6の確認事項を満たせば成功

### 2.2 通信設定
本節では、Tera Termでシリアル通信を行う際の設定方法を示す。

1. Tera Termの設定タブより「シリアルポート」を選択する。
	<br><img src="./images/p1/p1_2_TeraTerm_SerialPort_Config1.png" width="300">

2. 設定画面で画像のように設定値を入力する。
	<br><img src="./images/p1/p1_2_TeraTerm_SerialPort_Config2.png" width="300"> 

	>確認：[2.3 動作確認](#23-動作確認)にて、手順4,6の確認事項を満たせば成功

### 2.3 動作確認
本節では、USB経由およびデバッグプローブ経由の両方で、シリアル通信が正常に行えることを確認する。
<br>なお、動作確認の対象となるプログラムが既にマイコンに書き込まれている場合は、手順3から実施する。

1. マイコンのBOOTSELボタンを押しながら、USBケーブル(黒)でPCとマイコンを接続する。
    >注意：表示されるドライブ名がボードによって異なる。
	>|ドライブ名|マイコンの種類|
	>|:-|:-|
	>|RPI-RP2|Pico W|
	>|RP2350|Pico 2 W|

2. 下記の.uf2ファイルをダウンロードし、接続されたドライブに格納する。
	>注意：ファイル格納後にドライブが自動切断されるが、正常な挙動である。
	- - [hello_universal.uf2](https://github.com/raspberrypi/pico-sdk-prebuilts/releases/download/v2.3.1-0/hello_universal.uf2) （1秒おきに「Hello, world!」を繰り返し出力するプログラム。配布元：[Raspberry Pi公式GitHub](https://github.com/raspberrypi/pico-sdk-prebuilts/releases/tag/v2.3.1-0)）

3. Tera Termを起動し、シリアル欄より [2.1.1 USB経由の接続](#211-usb経由の接続)のCOMポート番号を指定する。
	<br><img src="./images/p1/p1_2_TeraTerm_init.png" width="300">
	- **COMポート番号の確認方法**
		<br>COMポート番号は、デバイスマネージャーを開きながら対象機器のUSBケーブルを抜き差しすることで確認できる。
		<br><img src="./images/p1/p1_2_DeviceManager_SerialPort.png" width="300">


4. [2.2 通信設定](#22-通信設定ポートボーレートなど)に従い、通信設定を行う。
	>確認：Tera Termの画面にプログラムの想定通りの文字列が表示されていれば、**USB経由の接続**は成功<br>


5. 再度Tera Termを起動し、シリアル欄より [2.1.2 デバッグプローブ経由の接続](#212-デバッグプローブ経由の接続)のCOMポート番号を指定する。
   
6. [2.2 通信設定](#22-通信設定ポートボーレートなど)に従い、通信設定を行う。
	>確認：Tera Termの画面にプログラムの想定通りの文字列が表示されていれば、**デバッグプローブ経由の接続**は成功

## 3. プロジェクト作成

本章では、VS Code の公式拡張機能（Raspberry Pi Pico）を用いて、マイコン用の新規 C/C++ プロジェクトを作成する手順と、生成されるフォルダ・ファイルの構成について説明します。

---

### 3.1 新規プロジェクトの作成

本節では、VS Code 上で新規 C/C++ プロジェクトを作成する手順を記載する。  
各題材（第 4 章以降）を進める際は、本節の手順をベースとし、題材ごとに指定されたオプション項目にチェックを入れてプロジェクトを作成すること。

1. VS Code を起動する。  
2. 左側のアクティビティバーにある **Raspberry Pi** のアイコンをクリックする。  
   <img src="images/p3/p3_1_pico_icon.png" alt="Raspberry Pi アイコン選択" width="600">  
3. サイドバーの **Project** メニューから **New C/C++ Project** をクリックする。  
   <img src="images/p3/p3_1_new_project.png" alt="New C/C++ Project 選択" width="600">  
4. プロジェクト作成画面が開いたら、**Name** に任意のプロジェクト名（半角英数字）を入力する。  
   <img src="images/p3/p3_1_project_name.png" alt="プロジェクト名入力" width="600">  
5. **Board type** のプルダウンから、使用するマイコンを選択する。  
   * **Pico W を使用する場合**: **Pico W** を選択する。  
   * **Pico 2 W を使用する場合**: **Pico 2 W** を選択する。  
   <img src="images/p3/p3_1_board_select.png" alt="ボード選択画面" width="600">  
6. **Location** の「Change」をクリックし、プロジェクトを保存するフォルダを選択する。  
   <img src="images/p3/p3_1_location.png" alt="保存先フォルダ選択" width="600">  
7. **Features** 欄で、各題材で指定されたオプションにチェックを入れる。  
   <img src="images/p3/p3_1_features.png" alt="オプション選択欄" width="600">  
8. **Create** ボタンをクリックする。  
   <img src="images/p3/p3_1_create_btn.png" alt="Create ボタン押下" width="600">

> 確認: 新しいウィンドウでプロジェクトが開き、左側のエクスプローラーに `CMakeLists.txt` やソースファイル（`.c` / `.cpp`）が生成されていれば成功。  
> ![プロジェクト生成完了画面](images/p3/p3_1_project_created.png)

> 注意:
> * **ボード間の互換性について**: Pico W（RP2040）と Pico 2 W（RP2350）は搭載されているマイコンのアーキテクチャが異なるため、プロジェクトの互換性はない。**Pico W では Pico 2 W 用のプロジェクトは動作せず、Pico 2 W でも Pico W 用のプロジェクトは動作しない**ため、必ず手元のボードと一致する **Board type** を選択すること。
> * **文字種・パスについて**: プロジェクト名（**Name**）や保存先パス（**Location**）には、全角文字（日本語）や半角スペースを含めないこと。ビルドエラーの原因となる。
> * **初回作成時の待ち時間**: 初回作成時は SDK やビルドツールの初期化に数分かかる場合があるため、画面右下の通知が消えるまで待つこと。

<details>
<summary>New C/C++ Project の設定項目一覧（クリックして詳細を表示）</summary>

プロジェクト作成画面で設定する全項目の役割は以下の通りです。

#### Basic Settings（基本設定）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Name** | プロジェクト名（半角英数字のみ。全角や半角スペースは不可） | 題材ごとに指定する名称 |
| **Example（ボタン）** | 公式のサンプルプロジェクトからベースを選択するボタン | 押下不要（空のプロジェクトから作成） |
| **Board type** | 開発対象のマイコンを選択するプルダウン | 手元のボード（**Pico W** または **Pico 2 W**）を選択 |
| **Architecture (Pico 2)** | **Pico 2 W** 選択時に有効となる CPU アーキテクチャ（ARM / RISC-V）の選択 | デフォルト（**ARM**）のまま |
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
| **Console over USB (disables other USB use)** | `printf` などの標準出力を USB ケーブル経由で PC に出力する設定 | 題材 1 などで使用 |

#### Code generation options（コード生成オプション）

| 項目名 | 内容 | 本手順書での基本設定 |
|---|---|---|
| **Run the program from RAM rather than flash** | プログラムをフラッシュメモリではなく RAM 上に配置して実行する設定 | 未チェック（フラッシュ実行） |
| **Use project name as entry point file name** | メインのソースファイル名を `main.c` ではなく `<プロジェクト名>.c` にする設定 | チェックあり（デフォルト） |
| **Generate C++ code** | メインのソースファイルを C（`.c`）ではなく C++（`.cpp`）として生成する設定 | C++ で記述する場合にチェックを入れる |
| **Enable C++ RTTI (Uses more memory)** | C++ の実行時型情報（`dynamic_cast` や `typeid`）を有効化（メモリ消費増） | 未チェック（必要時のみ有効化） |
| **Enable C++ exceptions (Uses more memory)** | C++ の例外処理（`try` / `catch`）を有効化（メモリ消費増） | 未チェック（必要時のみ有効化） |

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
| **DebugProbe (CMSIS-DAP) [Default]** | Raspberry Pi デバッグプローブ（USB 接続）を使用する設定 | **こちらを選択（デフォルト）** |
| **SWD (Pi host, on Pi 5 it requires Linux Kernel >= 6.6.47)** | Raspberry Pi 本体の GPIO ピンから直接 SWD デバッグを行う設定 | 選択しない |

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


## 4. コーディング・ビルド・書込み(RTOSなし)
<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->
プロジェクト作成後、以下の題材1~4を元に、プロジェクトの作成からマイコンへの書き込みを実際に実施する。  
  
各題材のプログラムについてはraspberry pi 公式の[Hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html)を参照

### 4.1 題材1:LED点滅
#### 4.1.1 題材1で作成するもの
題材1ではマイコン上にあるLEDを点滅させるプログラムを作成する。

#### 4.1.2 配線 
マイコンと機材は以下の表に対応した接続を行う。  
配線をする場合、下図の配線図を参照して行うこと。
| 用途 | マイコン側 | つなぎ先 |
|---|---|---|
| LED | オンボードLED(無線チップ側) | 配線なし |
| ボタン | GP14 | タクトスイッチを通して GNDへ接続 |
| UART 送信 | GP0(TX) | デバッグプローブ「U」の RX |
| UART 受信 | GP1(RX) | デバッグプローブ「U」の TX |
| GND | GND ピン | デバッグプローブ「U」の GND |
| デバッグ | DEBUG 端子(SWCLK・GND・SWDIO) | デバッグプローブの「D」 |  

  <details>
  <summary>配線図(クリックして詳細を表示)</summary> 

  <br><img src="./images/p2/p2_4_design.png"  style="border: 1px solid black;" alt="p2_4_design.png"> 

  </details>

#### 4.1.3 題材1のプロジェクト作成
題材1を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  
- Console over USB  
  <details>
  <summary>参照画像(クリックして詳細を表示)</summary> 
  下図赤枠の箇所にチェックを入れる。  

  ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

  </details> 
- Pico W onboard LED  
  <details>
  <summary>参照画像(クリックして詳細を表示)</summary> 
  下図赤枠の箇所にチェックを入れる。  
  
  ![p2_4_pro_d1_2.png](./images/p2/p2_4_pro_d1_2.png) 

  </details> 

#### 4.1.4 コーディング
題材1の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある[プロジェクト名].cの内容を以下に変更する。
<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>
[プロジェクト名].cファイル内のコードを以下の内容に変更する。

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
1. vscodeの画面下部にある**compileボタン**を押下する
1. ターミナルに「**ターミナルはタスクで再利用されます、閉じるには任意のキーを押してください。**」と表示されることを確認する 
1. ターミナルの右枠にある**Compile Project**にチェックマークがついていていることを確認  

>確認：buildフォルダに[プロジェクト名].uf2ファイルが存在していれば成功  

参照画像
<details>
<summary>CompileボタンとCompile Projectの確認(クリックして詳細を表示)</summary>  

![p2_4_comp.png](./images/p2/p2_4_comp.png)  
</details>

<details>
<summary>ビルド後に生成される[プロジェクト名].uf2ファイル(クリックして詳細を表示)</summary>
<br><img src="./images/p2/p2_4_uf2.png"  style="border: 1px solid black;" alt="p2_4_uf2.png">  
</details>

#### 4.1.6 書き込み  
ビルド完了後、マイコンに[プロジェクト名].uf2ファイルを書き込む必要がある。  
書き込み方法は３種類存在するため、以下にその手順を記載する。  
また、いずれの方法でも同様の結果を得られるため、書き込みを行う場合は任意の1つを選択して実施すること。  
  
- USB接続による書き込み（ドライブにコピー）
1. マイコンのbootselボタンを押下しながらUSBケーブル(黒)でPCに接続する
2. ドライブが認識されたら**bootselボタン**を離す
3. buildフォルダにある[プロジェクト名].uf2ファイルをコピー
4. 認識したドライブの直下にファイルをペースト
  >確認：ペースト後、ドライブが切断されれば成功  

  参照画像
    <details>
    <summary>USBケーブル(黒)接続で認識されるドライブ(クリックして詳細を表示)</summary>
    ※pico Wではドライブ名は**RPI-RP2**  
    　pico 2Wではドライブ名は**RP2350**
    <br><img src="./images/p2/p2_4_drive.png"  style="border: 1px solid black;" alt="p2_4_drive.png">  
    </details>

  <details>
  <summary>認識したドライブの直下にファイルをコピー(クリックして詳細を表示)</summary> 
  <br><img src="./images/p2/p2_4_drive_copy.png"  style="border: 1px solid black;" alt="p2_4_drive_copy.png">  
  </details>  

- picotoolによる書き込み（USB経由）
1. マイコンの**bootselボタン**を押下しながらUSBケーブル(黒)でPCに接続する
1. ドライブが認識されたら**bootselボタン**を離す
1. vscodeの画面下部にある**Runボタン**を押下する
>確認：手順実施後、ターミナルの右枠にある**Run Project**にチェックマークがついていれば成功  

  参照画像
  <details>
  <summary>RunボタンとRun Projectの確認(クリックして詳細を表示)</summary> 
    <br><img src="./images/p2/p2_4_run.png"  alt="p2_4_run.png">  
  </details>  

- Debug Probeによる書き込み（SWD経由）
1. Debug ProbeとPCをUSBケーブル(白)で接続する
2. マイコンとPCをUSBケーブル(黒)で接続する
3. VSCodeの左側にあるアクティビティバーから、**raspberry pi pico**を押下する
4. 表示されるメニューから **Flash Project (SWD)** を実行する
>確認：手順実施後、ターミナルの右枠にある**Flush**にチェックマークがついていれば成功  

  参照画像
  <details>
  <summary>Flash ProjectとFlushの確認(クリックして詳細を表示)</summary> 
    <br><img src="./images/p2/p2_4_Flash.png"  alt="p2_4_Flash.png">  
  </details>  



#### 4.1.7 動作確認
書き込みを実施後、マイコンのオンボードLEDが0.5秒の間隔で点滅していることを確認する。

### 4.2 題材2:ボタン入力
#### 4.2.1 題材2で作成するもの
題材2では、マイコンのタクトスイッチを押下すると、オンボードのLEDが点灯するプログラムを作成する。

#### 4.2.2 配線 
マイコンと機材の配線は、[4.1.2 配線](#412-配線)の項目を参照し、ビルドを行う。

#### 4.2.3 題材2のプロジェクト作成
題材2を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  

- Console over USB
    <details>
    <summary>参照画像(クリックして詳細を表示)</summary> 
    赤枠の箇所にチェックを入れる。  

    ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

    </details>

#### 4.2.4 コーディング  
題材2の動作に必要なファイルの詳細を記載する。
作成したプロジェクト内にある[プロジェクト名].cの内容を以下に変更する。
<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>
[プロジェクト名].c内のコードを以下に変更する。

```c
#include "pico/stdlib.h"       // GPIOや時間管理など、Pico SDKの基本機能
#include "pico/cyw43_arch.h"   // Pico 2 WのオンボードLEDを制御する機能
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
[4.1.5 ビルド](#415-ビルド)の項目を参照し、ビルドを行う。

#### 4.2.6 書き込み  
[4.1.6 書き込み](#416-書き込み)の項目を参照し、書き込みを行う。

#### 4.2.7 動作確認  
書き込み実行後、タクトスイッチを押下するとLEDが点灯し、離すと消灯することを確認する。

### 4.3 題材3:UART出力
#### 4.3.1 題材3で作成するもの
UARTを利用してシリアルターミナルにボタンを押下した回数をメッセージ出力するプログラムを作成する。

#### 4.3.2 配線 
マイコンと機材の配線は、[4.1.2 配線](#412-配線)の項目を参照し、ビルドを行う。

#### 4.3.3 題材3のプロジェクト作成
題材3を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと。  
- Console over UART
    <details>
    <summary>参照画像(クリックして詳細を表示)</summary>  
    赤枠の箇所にチェックを入れる。  

    ![p2_4_pro_d1_3.png](./images/p2/p2_4_pro_d1_3.png) 

    </details>

#### 4.3.4 コーディング
題材3の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある[プロジェクト名].cの内容を以下に変更する。
<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>
[プロジェクト名].cファイル内のコードを以下に変更する。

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
const uint32_t UART_BAUD_RATE = 115200;  //teratermのシリアルボード設定のスピードの値

// チャタリング除去時間（20ミリ秒）
const uint32_t DEBOUNCE_TIME_US = 20000;

// ボタンの状態変化を通知するフラグ
volatile bool button_changed = false;

// 最後に割込みが発生した時刻
volatile uint32_t interrupt_time = 0;


// GPIO割込み発生時に呼び出される関数
void gpio_callback(uint gpio, uint32_t events)
{
    // 対象のGPIO以外は処理しない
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
[4.1.5 ビルド](#415-ビルド)の項目を参照し、ビルドを行う。

#### 4.3.6 書き込み  
[4.1.6 書き込み](#416-書き込み)の項目を参照し、ビルドを行う。

#### 4.3.7 動作確認
書き込み実施後、teratermを使用して以下の手順でメッセージの確認を行う。  
1. [2.3 動作確認](#23-動作確認)を参照し、シリアル通信の接続を行う 
2. マイコンのタクトスイッチを複数回押下する
>確認：スイッチの押下1回ごとにメッセージが表示される。  
また、表示内容が**押下回数: (押下回数)回**であることを確認すれば成功。

  参照画像
  <details>
  <summary>シリアルターミナルの表示確認(クリックして詳細を表示)</summary> 
  複数回ボタンを押下した際の表示
    <br><img src="./images/p2/p2_4_tera_check.png"  alt="p2_4_tera_top.png">  
  </details>  

### 4.4 題材4:タイマ割込み
#### 4.4.1 題材4で作成するもの
題材4ではタイマ割込みを用いて、0.5秒ごとにオンボードのLEDが点滅するプログラムを作成する。
#### 4.4.2 配線 
マイコンと機材の配線は、[4.1.2 配線](#412-配線)の項目を参照し、ビルドを行う。

#### 4.4.3 題材4のプロジェクト作成
題材4を作成するにあたり、[3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成)を参照してプロジェクトを作成する。  
その際、以下の項目にチェックを入れて作成を行うこと  
- Console over USB  
   <details>
  <summary>参照画像(クリックして詳細を表示)</summary> 
  下図赤枠の箇所にチェックを入れる。  

  ![p2_4_pro_d1.png](./images/p2/p2_4_pro_d1.png) 

  </details> 

- Pico W onboard LED  
  <details>
  <summary>参照画像(クリックして詳細を表示)</summary> 
  下図赤枠の箇所にチェックを入れる。  
  
  ![p2_4_pro_d1_2.png](./images/p2/p2_4_pro_d1_2.png) 

  </details> 

#### 4.4.4 コーディング
題材4の動作に必要なファイルの詳細を記載する。  
作成したプロジェクト内にある[プロジェクト名].cの内容を以下に変更する。
<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>

```c
#include "pico/stdlib.h"       // Pico SDKの基本機能
#include "pico/cyw43_arch.h"   // Pico 2 WのオンボードLED制御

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
[4.1.5 ビルド](#415-ビルド)の項目を参照し、ビルドを行う。

#### 4.4.6 書き込み  
[4.1.6 書き込み](#416-書き込み)の項目を参照し、書き込みを行う。

#### 4.4.7 動作確認
書き込みを実施後、マイコンのオンボードLEDが0.5秒の間隔で点滅していることを確認する。

## 5. コーディング・ビルド・書込み(FreeRTOS)

本章では、**FreeRTOS** をプロジェクトに導入する。  
複数の処理を並行して動かす方法や、処理同士でデータを受け渡す方法の実装と動作確認を行う。

---

### 5.1 FreeRTOSの導入・設定

**FreeRTOS** を導入すると、プログラムの処理を **タスク** と呼ばれる単位に分割できる。  
これにより、複数の処理を並行して動かすことが可能になる。

本節で理解してほしい内容は以下の通り。
* **RTOS なし（第 4 章）と比べて何が楽になるか**
* **1 コア動作と 2 コア動作（SMP）の違い**
* **FreeRTOS をプロジェクトへ導入・設定する手順**

<details>
<summary>RTOS なしの題材との違い(クリックして詳細を表示)</summary>
第 4 章のプログラムでは、1 つのループ内で経過時間を計算したり、タイマ割込みと共有変数・割込み禁止処理を組み合わせてタイミングを管理したりする必要があった。

FreeRTOS を導入すると、機能ごとに独立したタスクとして記述できる。  
そのため、<br>他の処理の待ち時間を意識したタイミング調整や複雑な割込み管理を書かずに、複数の処理を同時に動かしやすくなる</b>。

</details>

<details>
<summary>1 コア動作と 2 コア動作（SMP）の違い(クリックして詳細を表示)</summary>
Pico W および Pico 2 W には、計算を行う頭脳（CPU コア）が <b>2 つ</b> 搭載されている。  
FreeRTOS では、設定によって <b>1 つのコアだけを使う動き</b> と <b>2 つのコアを同時に使う動き（SMP: Symmetric Multiprocessing / 対称型マルチプロセッシング）</b> を切り替えられる。
 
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
   <img src="images/p3/p3_5_freertos_code.png" alt="FreeRTOS-Kernel Code ボタン" width="600">
4. **Download ZIP** をクリックしてダウンロードする。  
   <img src="images/p3/p3_5_freertos_download.png" alt="FreeRTOS-Kernel ダウンロード" width="600">
5. ダウンロードした ZIP ファイルを展開する。  
   <img src="images/p3/p3_5_freertos_unzip.png" alt="FreeRTOS-Kernel 解凍" width="600">
6. 展開したフォルダの名前を `FreeRTOS-Kernel` に変更し、プロジェクトのルートフォルダ直下に配置する。  
   <img src="images/p3/p3_5_freertos_folder.png" alt="FreeRTOS-Kernel 配置" width="600">
7. プロジェクトのルートフォルダ直下に `FreeRTOSConfig.h` を新規作成する。  
   <img src="images/p3/p3_5_freertos_filecreate.png" alt="FreeRTOS ファイル生成" width="600">
8. `FreeRTOSConfig.h` の内容を以下に記述して保存する。  

   <details>
   <summary>FreeRTOSConfig.hの記述内容(クリックして詳細を表示)</summary>
   FreeRTOS の動作に必要な全設定が含まれているため、以下のコードを**すべて**コピーして `FreeRTOSConfig.h` に貼り付ける。

   ```c
   #ifndef FREERTOS_CONFIG_H
   #define FREERTOS_CONFIG_H

   // スケジューリング・タスク基本設定
   #define configUSE_PREEMPTION                    1                       // 優先度が高いタスクへの自動切り替えを有効化（1: 有効）
   #define configUSE_PORT_OPTIMISED_TASK_SELECTION 0                       // 汎用的なタスク選択方式を使用（0: 汎用方式）
   #define configUSE_TICKLESS_IDLE                 0                       // アイドル時の省電力（ティックレス）機能を無効化（0: 無効）
   #define configCPU_CLOCK_HZ                      150000000               // マイコンの動作周波数（Pico 2 W: 150 MHz / Pico W: 125 MHz）
   #define configTICK_RATE_HZ                      ((TickType_t)1000)      // 時間カウントの基準周波数（1000 Hz = 1 ミリ秒単位）
   #define configMAX_PRIORITIES                    5                       // タスクに設定できる優先度の段階数（0 〜 4）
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

   // アサーション（異常検知）設定
   #define configASSERT( x ) if( ( x ) == 0 ) { portDISABLE_INTERRUPTS(); for( ;; ); }

   #endif /* FREERTOS_CONFIG_H */
   ```

   ##### 主な項目の意味
   `FreeRTOSConfig.h` には動作に必要な全設定を記述する必要があるが、そのうち動き方やメモリ使用量に関わる代表的な項目の意味は以下の通り。

   | マクロ名 | 設定値（例） | 意味・役割 |
   |---|---|---|
   | **`configUSE_PREEMPTION`** | `1` | 優先度の高いタスクが動ける状態になったとき、実行中のタスクを切り替えるかどうかの設定（`1`: 切り替える、`0`: 切り替えない） |
   | **`configCPU_CLOCK_HZ`** | `150000000` | マイコンの動作速度（Hz）。Pico 2 W は `150000000`（150 MHz）、Pico W は `125000000`（125 MHz）を指定する |
   | **`configTICK_RATE_HZ`** | `1000` | 時間を数える基準の周波数（Hz）。`1000` にすると 1 ミリ秒（0.001 秒）単位で待ち時間を指定できる |
   | **`configMAX_PRIORITIES`** | `5` | タスクにつけられる優先度の段階数（`0` 〜 `4`）。数字が大きいほど優先して動く |
   | **`configMINIMAL_STACK_SIZE`** | `256` | 1 つのタスクに割り当てる最小限の作業メモリ量（ワード単位。32 bit マイコンでは 256 × 4 = 1,024 バイト） |
   | **`configTOTAL_HEAP_SIZE`** | `128 * 1024` | タスクとデータ受け渡し用の領域（キュー）を作るために確保する、FreeRTOS 専用のメモリ総容量（バイト単位） |
   | **`configUSE_MUTEXES`** | `1` | 複数のタスクが同じデータへ同時に触れないよう順番待ちさせる機能を使うかどうかの設定（`1`: 使う） |
   | **`configUSE_TIMERS`** | `1` | FreeRTOS が管理するタイマ機能を使うかどうかの設定（`1`: 使う） |
   | **`INCLUDE_vTaskDelay`** | `1` | タスクを一定時間待機させる関数 `vTaskDelay()` を使えるようにする設定（`1`: 使う） |

   </details>

9. プロジェクトのルートフォルダ直下にある `CMakeLists.txt` を開き、以下の **3 箇所** に設定を追記して保存する。

   <img src="images/p3/p3_5_freertos_cmakelists.png" alt="FreeRTOS CMakeLists" width="600">

   <details>
   <summary>CMakeLists.txtの追記内容(クリックして詳細を表示)</summary>

   #### ① `pico_sdk_init()` の直下にポート設定を追記する
   ファイル中ほどにある `pico_sdk_init()` を探し、そのすぐ下に **使用しているマイコン側の 1 行のみ** を追記する（片方だけ記述すればよい）。

   * **Pico W を使用する場合**（こちらを記載）
     ```cmake
     # Initialise the Raspberry Pi Pico SDK
     pico_sdk_init()

     include(${CMAKE_CURRENT_LIST_DIR}/FreeRTOS-Kernel/portable/ThirdParty/GCC/RP2040/FreeRTOS_Kernel_import.cmake)
     ```

   * **Pico 2 W を使用する場合**（こちらを記載）
     ```cmake
     # Initialise the Raspberry Pi Pico SDK
     pico_sdk_init()

     include(${CMAKE_CURRENT_LIST_DIR}/FreeRTOS-Kernel/portable/ThirdParty/GCC/RP2350_ARM_NTZ/FreeRTOS_Kernel_import.cmake)
     ```

   #### ② `add_executable` の直下にインクルードフォルダ設定を追記する
   `FreeRTOSConfig.h` を読み込ませるため、`add_executable(...)` ブロックのすぐ下に以下の `target_include_directories` を追記する（`プロジェクト名` の部分は、作成したプロジェクト名に合わせる）。

   ```cmake
   add_executable(プロジェクト名
       プロジェクト名.c
   )

   # FreeRTOSConfig.h を読み込むためにルートフォルダを追加
   target_include_directories(プロジェクト名 PRIVATE
       ${CMAKE_CURRENT_LIST_DIR}
   )
   ```

   #### ③ ファイル下部の `target_link_libraries` に FreeRTOS ライブラリを追記する
   ファイル下部にある `target_link_libraries`（ライブラリ設定）を探し、`FreeRTOS-Kernel-Heap4` を追記する（`プロジェクト名` の部分は、作成したプロジェクト名そのままにしておく）。

   ```cmake
   # Add any user requested libraries
   target_link_libraries(プロジェクト名
       pico_stdlib
       pico_cyw43_arch_none
       FreeRTOS-Kernel-Heap4        # ← 追記：FreeRTOS 本体のライブラリ
   )
   ```

   > 注意:
   > * `CMakeLists.txt` にはプロジェクト固有の設定が自動生成されているため、既存の記述は消さずに追記すること。
   > * ② の `target_include_directories` がテンプレートに最初から記述されている場合は、重複して書かずに `${CMAKE_CURRENT_LIST_DIR}` が含まれていることだけ確認すればよい。

   </details>
   
10. `CMakeLists.txt` を編集したため、コマンドパレット（`Ctrl + Shift + P`）から **Raspberry Pi Pico: Configure CMake** を実行したうえで、[4.1.5 ビルド](#415-ビルド) を参照してビルドを実行する。

> 確認: ビルドがエラーなく完了すれば成功。

> 注意:
> * **FreeRTOS の取り込み手順の重要性**: FreeRTOS は Pico W および Pico 2 W の開発ツールに最初から含まれていないため、プロジェクトへ取り込む手順（`FreeRTOS-Kernel` の配置、`FreeRTOSConfig.h` の作成、`CMakeLists.txt` の編集）そのものが重要な工程となる。題材 5 および題材 6 で新規プロジェクトを作成する際は、毎回本節の手順を実施すること。
> * **ボードごとのパス指定**: Pico W と Pico 2 W では読み込む `FreeRTOS_Kernel_import.cmake` のパス（`RP2040` と `RP2350_ARM_NTZ`）が異なる。手元のマイコンと一致するパスが有効になっているか必ず確認すること。

### 5.2 題材5:複数タスク

この節では、オンボード LED を点滅させるタスクと UART ログを出力するタスクを実装し、複数タスクの並行動作を確認する。

1. [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照し、**Pico W onboard LED** と **Console over USB** にチェックを入れてプロジェクトを作成する。
2. [5.1 FreeRTOSの導入・設定](#51-freertosの導入設定) の手順に従い、プロジェクトへ FreeRTOS を導入する。
3. 作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更して保存する。

<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>
`[プロジェクト名].c` ファイル内のコードを以下の内容に変更する。

```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/cyw43_arch.h"
#include "FreeRTOS.h"
#include "task.h"

/* タスク 1: オンボード LED を 500 ms 間隔で点滅させる */
void vLedTask(void *pvParameters)
{
    bool led_state = false;

    while (1) {
        led_state = !led_state;
        cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, led_state);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

/* タスク 2: 1000 ms 間隔で UART（USB）にログを出力する */
void vLogTask(void *pvParameters)
{
    uint32_t count = 0;

    while (1) {
        count++;
        printf("[LogTask] Running... count = %lu\r\n", count);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

int main(void)
{
    stdio_init_all();

    if (cyw43_arch_init()) {
        printf("Wi-Fi / LED init failed\r\n");
        return -1;
    }

    /* 2 つのタスクを生成する */
    xTaskCreate(vLedTask, "LED_Task", 256, NULL, 1, NULL);
    xTaskCreate(vLogTask, "Log_Task", 256, NULL, 1, NULL);

    /* FreeRTOS スケジューラを開始する */
    vTaskStartScheduler();

    while (1) {
        /* スケジューラ開始後はここには到達しない */
    }
}
```

</details>

4. [4.1.5 ビルド](#415-ビルド) を参照し、ビルドを行う。
5. [4.1.6 書き込み](#416-書き込み) を参照し、マイコンへの書込みを行う。
6. [2.3 動作確認](#23-動作確認) を参照し、Tera Term でマイコンの COM ポートへ接続する（ボーレート: `115200`）。

> 確認: マイコン上の LED が 0.5 秒間隔で点滅し、同時に Tera Term の画面に `[LogTask] Running... count = 1` と 1 秒間隔で表示されれば成功。

> 注意: タスク内の待機処理には `sleep_ms()` ではなく必ず `vTaskDelay()` を使用すること。`sleep_ms()` を使うと他のタスクへの切り替えが行われなくなる。

---

### 5.3 題材6:タスク間通信

この節では、FreeRTOS のキュー（Queue）を用いてタスク間でデータを受け渡し、ボタン押下に応じて LED の点灯状態を切り替える処理を実装する。

1. マイコンの **GP14** ピン（または配線図指定のピン）と **GND** ピンの間にタクトスイッチを接続する（配線は [4.1.2 配線](#412-配線) を参照）。  
   <img src="images/p5/p5_4_wiring.png" alt="タクトスイッチ配線図" width="600">
2. [3.1 新規プロジェクトの作成](#31-新規プロジェクトの作成) を参照し、**Pico W onboard LED** と **Console over USB** にチェックを入れてプロジェクトを作成する。
3. [5.1 FreeRTOSの導入・設定](#51-freertosの導入設定) の手順に従い、プロジェクトへ FreeRTOS を導入する。
4. 作成したプロジェクト内にある `[プロジェクト名].c` の内容を以下に変更して保存する。

<details>
<summary>[プロジェクト名].cの変更(クリックして詳細を表示)</summary>
`[プロジェクト名].c` ファイル内のコードを以下の内容に変更する。

```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/cyw43_arch.h"
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"

#define BUTTON_PIN 14

/* タスク間でデータをやり取りするキューのハンドル */
static QueueHandle_t xButtonQueue = NULL;

/* 送信側タスク: ボタン押下を検知してキューにイベントを送る */
void vButtonTask(void *pvParameters)
{
    gpio_init(BUTTON_PIN);
    gpio_set_dir(BUTTON_PIN, GPIO_IN);
    gpio_pull_up(BUTTON_PIN);

    bool prev_state = true; /* プルアップのため未押下時は true (High) */

    while (1) {
        bool current_state = gpio_get(BUTTON_PIN);

        /* 押された瞬間（High -> Low）を検出する */
        if (prev_state == true && current_state == false) {
            uint8_t event = 1;
            xQueueSend(xButtonQueue, &event, portMAX_DELAY);
        }

        prev_state = current_state;
        vTaskDelay(pdMS_TO_TICKS(20)); /* チャタリング防止の待ち時間 */
    }
}

/* 受信側タスク: キューからデータを受け取ったら LED を反転しログを出す */
void vControlTask(void *pvParameters)
{
    bool led_state = false;
    uint8_t received_event = 0;

    while (1) {
        /* キューにデータが届くまで待機する */
        if (xQueueReceive(xButtonQueue, &received_event, portMAX_DELAY) == pdPASS) {
            led_state = !led_state;
            cyw43_arch_gpio_put(CYW43_WL_GPIO_LED_PIN, led_state);
            printf("[ControlTask] Button pressed! LED = %s\r\n", led_state ? "ON" : "OFF");
        }
    }
}

int main(void)
{
    stdio_init_all();

    if (cyw43_arch_init()) {
        printf("Wi-Fi / LED init failed\r\n");
        return -1;
    }

    /* uint8_t 型のデータを最大 5 個格納できるキューを作成する */
    xButtonQueue = xQueueCreate(5, sizeof(uint8_t));

    if (xButtonQueue != NULL) {
        xTaskCreate(vButtonTask, "Button_Task", 256, NULL, 2, NULL);
        xTaskCreate(vControlTask, "Control_Task", 256, NULL, 1, NULL);

        /* スケジューラを開始する */
        vTaskStartScheduler();
    }

    while (1) {
    }
}
```

</details>

5. [4.1.5 ビルド](#415-ビルド) を参照し、ビルドを行う。
6. [4.1.6 書き込み](#416-書き込み) を参照し、マイコンへの書込みを行う。
7. [2.3 動作確認](#23-動作確認) を参照し、Tera Term でマイコンの COM ポートへ接続する（ボーレート: `115200`）。
8. ブレッドボード上のタクトスイッチを押下する。

> 確認: タクトスイッチを押すたびにオンボード LED の点灯・消灯が切り替わり、Tera Term に `[ControlTask] Button pressed! LED = ON`（または `OFF`）と表示されれば成功。

> 注意: キューの生成（`xQueueCreate`）は、必ずタスク生成（`xTaskCreate`）およびスケジューラ開始（`vTaskStartScheduler`）よりも前に実行すること。未生成のキューにアクセスするとプログラムが停止する原因となる。

## 6. デバッグ

### 6.1 デバッガの接続(配線図・写真)
### 6.2 デバッグの開始
### 6.3 ブレークポイント・ステップ実行
### 6.4 変数・メモリ・レジスタの確認

## 7. トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| | | |

## 8. 参考資料

- 

<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->
## 9. MicroPython

### 9.1 準備・開発環境構築
### 9.2 基本操作
### 9.3 題材1:LED点滅
### 9.4 題材2:ボタン入力
### 9.5 題材3:UART出力
### 9.6 題材4:タイマ割込み
###	9.7 デバッグ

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
