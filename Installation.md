[手動インストール](#手動インストール)か[半自動インストール](#半自動インストール)のいずれかの方法でインストールしてください.

---

# 手動インストール

MODの構成ファイルをWebブラウザ等を使用してダウンロードし, 手動で配置する方法です.

### 構成ファイルのダウンロード

[BepInExフレームワーク](https://github.com/BepInEx/BepInEx/releases/tag/v6.0.0-pre.2)と[MOD本体](https://github.com/fronsglaciei/ysyqol/releases/latest)をダウンロードしてください.

BepInExフレームワークは`BepInEx-Unity.IL2CPP-win-x64-6.0.0-pre.2.zip`をダウンロードしてください. *IL2CPP-win-x64*環境向けであることをよくご確認ください.

MOD本体は最新版の`FG.Mods.YSYard.QoL.zip`をダウンロードしてください.

### ディレクトリ構成の構築

ダウンロードした構成ファイルのzipファイルを展開し, 以下のようなディレクトリ構成を構築してください.

* gameroot
  * Yog-Sothoth's Yard_Data
  * Yog-Sothoth's Yard.exe
  * UnityCrashHandler64.exe
  * UnityPlayer.dll
  * baselib.dll
  * GameAssembly.dll
  * **winhttp.dll**
  * **doorstop_config.ini**
  * **dotnet**
  * **BepInEx**
    * **core**
    * **patchers**
    * **plugins**
      * **FG.Mods.YSYard.QoL**
        * **FG.Defs.YSYard.QoL.dll**
        * **FG.Mods.YSYard.QoL.dll**
        * **tldata.json**
        * **End.mp4.srt**

<img width="959" height="859" alt="directory_ysyqol" src="https://github.com/user-attachments/assets/482fd23f-25e5-49d9-a360-8b3a064d31b8" />

`gameroot`はゲームのインストール先に読み替えて下さい. 例として, Steamの設定で*ストレージ(ライブラリフォルダ)*を`D:\steam`としている場合, `D:\steam\steamapps\common\Yog-Sothoth's Yard`がゲームのインストール先ディレクトリとなります.

太字で示したファイル, ディレクトリはBepInExおよび当MODを構成するための追加分です.

---

# 半自動インストール

専用のインストーラを使用して, 手動インストールの過程を自動で行う方法です.

この方法はシステムに`.NET Framework 4.8`以上がインストールされた環境でのみ実行できます. サポートが終了していないバージョンのWindows 11であれば, 通常はインストールされています.

### インストーラのダウンロード

当リポジトリの[releases](https://github.com/fronsglaciei/ysyqol/releases/latest)から`YSYQoLInstaller.exe`をダウンロードしてください.

### インストールの実行

`インストール`ボタンをクリックするとMODのインストールが始まります. 表示されるメッセージボックスに従ってインストールを進めてください.

<img width="804" height="181" alt="installer_ysyqol" src="https://github.com/user-attachments/assets/e7ca0c75-a314-498e-826c-686024eb997f" />

### インストーラに関する諸注意

配布されるインストーラにはデジタル署名がないため, Windows Defenderにブロックされる可能性があります.

インストーラは以下のような挙動をとります

* Steamクライアントのインストール先を検索
  * 既定の場所にない場合はレジストリの情報を取得
* Steamの設定ファイルを読み込み, ゲームのインストール先を検索
* BepInExとMODのダウンロードと展開

ビルド元のソースコードはリポジトリに公開していますが, 信用できない場合は[手動インストール](#手動インストール)を推奨します.

---

# MODの動作確認

MODが正常にインストールされると, ゲーム内設定画面にMODの設定ボタンが追加表示されるようになります.

<img width="154" height="186" alt="settings_button_ysyqol" src="https://github.com/user-attachments/assets/57613bc5-43ce-4767-8968-3bcecdda2214" />

### BepInExについて

初回起動時, *BepInEx IL2CPP*は初期化処理で`BepInEx`ディレクトリ以下に各種ファイルを生成します. しばらく時間がかかるので, スタート画面が表示されるまでお待ちください.

また, ゲームのアップデートが配信された後に起動すると, 同様の初期化処理が実行される場合があります.

---

# アンインストール

インストールのときとは反対に, ゲームのインストール先ディレクトリから以下を削除するとMODをアンインストールできます.

* winhttp.dll
* doorstop_config.ini
* dotnet およびその配下のディレクトリとファイルすべて
* BepInEx およびその配下のディレクトリとファイルすべて
 