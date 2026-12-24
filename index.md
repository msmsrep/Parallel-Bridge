---
title: Parallel-Bridge-LocalLink ユーザーガイド
seo_title: UNC パス・共有フォルダのリンクをブラウザーから開く (Edge / Chrome)
tagline: 社内サイトに書かれた共有フォルダのパスを、クリックひとつでエクスプローラーに開く
description: Edge や Chrome では開けない社内サイトの共有フォルダのパス (UNC パス・file:// リンク) を、クリックひとつでエクスプローラーに開く無料の Windows アプリと拡張機能。通信は社内で完結し、ログや解析もありません。
lang: ja
locale: ja_JP
alternate: /en/
image: /assets/img/og-ja.png
store_links: true
---

[English]({{ '/en/' | relative_url }}) ・ [プライバシーポリシー]({{ '/privacy-policy' | relative_url }})

社内のグループウェアや Wiki に `\\fileserver\共有\資料.xlsx` のようなパスが書いてあっても、
ブラウザはセキュリティ上の理由でそれを開けません。
**Parallel-Bridge-LocalLink** は、そのパスをクリックひとつでエクスプローラーに開けるようにします。

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/page-links.png' | relative_url }}" alt="社内ページの共有パスがリンクに変わった様子" loading="lazy">
  <figcaption>有効にしたサイトでは、共有パスがリンクになります</figcaption>
</figure>

- 通信はすべてあなたのパソコンと社内のファイルサーバーの間だけで完結します。
- 開いたフォルダの履歴やログは残しません。広告・アクセス解析・テレメトリもありません。
  → [プライバシーポリシー]({{ '/privacy-policy' | relative_url }})

## 必要なもの

| 項目 | 条件 |
|---|---|
| OS | Windows 10 バージョン 2004 以降、または Windows 11 (64 ビット) |
| ブラウザ | Microsoft Edge または Google Chrome |
| 構成 | Windows アプリ **Parallel-Bridge-LocalLink** と、お使いのブラウザー用の拡張機能 (Edge なら **Parallel-Bridge for Edge**、Chrome なら **Parallel-Bridge for Chrome**) |

アプリだけでも `pbridge://` のリンクは開けますが、
ふつうの社内ページで使うには拡張機能も必要です。

## 1. インストールする

ページ上部のボタン、または下のリンクから、アプリと拡張機能をインストールします。
拡張機能は、お使いのブラウザーに合わせてどちらか一方を入れてください (中身は同じです)。

### Windows アプリ

Microsoft Store から [Parallel-Bridge-LocalLink](https://apps.microsoft.com/detail/9MZS24SFBKR9) をインストールします。

インストールすると、Windows が `pbridge://` リンクをこのアプリに結び付けます。
特別な設定は要りません。

### Edge 拡張機能

Edge アドオンストアから [Parallel-Bridge for Edge](https://microsoftedge.microsoft.com/addons/detail/parallelbridge-for-edge/dmidfkmnkkedmhecpoamhlfmdjacciob) を追加します。

### Chrome 拡張機能

Chrome ウェブストアから [Parallel-Bridge for Chrome](https://chromewebstore.google.com/detail/jkpdfjipibgfpeehjgmcjpahmpfipkfl) を追加します。

Chrome で拡張機能を追加したあとは、ツールバーのパズルのアイコンからピン留めしておくと、
次の手順でアイコンを見つけやすくなります。

## 2. 使いたいサイトで有効にする

拡張機能は、**既定ではどのサイトでも動きません**。
あなたが許可したサイトでだけページを読みます。

1. 共有フォルダのパスが書かれた社内ページを開く
2. ツールバーの「Parallel-Bridge for Edge」(Chrome では「Parallel-Bridge for Chrome」) アイコンをクリック
3. **「このサイトで有効にする」** を押す
4. ブラウザーが「このサイトへのアクセスを許可しますか」と聞くので許可する

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/popup-enable.png' | relative_url }}" alt="ツールバーのアイコンから「このサイトで有効にする」を押す画面" loading="lazy">
</figure>

これで、そのサイトにある共有フォルダへのリンクを、クリックで開けるようになります。

リンクになっておらず、**文章中に文字として書かれただけのパス**は、最初は対象外です。
これもリンクにするには、次の設定をしてください。

1. 同じアイコンから「オプションを開く」を選ぶ
2. 「有効にしたサイト」で、そのサイトの **「本文中のパスもリンクにする」** をオンにする
3. 社内ページを再読み込みする

やめたいときは同じアイコンから「このサイトで無効にする」を押します。

## 3. リンクをクリックする

リンクをクリックすると、次の順で進みます。

1. **ブラウザーの確認** — 「Parallel-Bridge-LocalLink を開きますか？」という Edge / Chrome の確認が出ます。
   「常に許可」はサイト単位で効きます（別のサイトでは改めて確認が出ます）。
   `http://` で始まるサイトでは「常に許可」を選べず、毎回確認が出ます。
2. **Parallel-Bridge-LocalLink の確認** — 開こうとしている**パスの全文**と、
   リンクが名乗っている送信元が表示されます。内容を確かめて「開く」を押してください。
3. エクスプローラーが開き、対象のファイルが選択された状態になります。

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/app-confirm.png' | relative_url }}" alt="リンクをクリックすると、開くパスの全文を示す確認画面が出る" loading="lazy">
  <figcaption>Parallel-Bridge-LocalLink の確認画面</figcaption>
</figure>

同じ共有 (`\\サーバー\共有` 単位) をこれから何度も使うなら、
確認画面の **「この共有を常に許可」** を押すと次回から確認が省かれます。
許可の範囲は「[確認と許可のまとめ](#rules)」をご覧ください。

### クリックの使い分け

| 操作 | 動作 |
|---|---|
| クリック | フォルダを開いて対象を選択（推奨） |
| Shift + クリック | 既定のアプリで開く |
| Ctrl + クリック | パスをコピーするだけ |
| 右クリック → 「Parallel-Bridge for Edge」(Chrome では「Parallel-Bridge for Chrome」) | 上の 3 つをメニューから選ぶ |

リンクになっていないパスも、**文字列を選択して右クリック**すれば開けます。空白を含むパスにも使えます。

既定の動作は拡張機能のオプション「クリックしたときの動作」で変えられます。

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/click-action.png' | relative_url }}" alt="拡張機能のオプション「クリックしたときの動作」" loading="lazy">
</figure>

## 4. 確認と許可のまとめ {#rules}

ふつうのクリックは**フォルダを表示するだけ**なので、どの種類のファイルでも使えます。
ファイルの種類によって動作が変わるのは、**ファイルを直接開くとき** (Shift + クリックなど) だけです。

| 操作 | 確認画面 | 「この共有を常に許可」の範囲 |
|---|---|---|
| フォルダを表示 | その共有を許可するまで毎回出る | その共有のすべて |
| パスをコピー | その共有を許可するまで毎回出る | 「フォルダを表示」と共通 |
| 直接開く | その共有の、その種類を許可するまで毎回出る | その共有の、同じ種類のファイルだけ |

たとえば `\\fileserver\共有` にある `.xlsx` を直接開く操作を許可しても、
同じ共有の `.pdf` や、別の共有の `.xlsx` を直接開くときは確認が出ます。

許可した内容は[アプリの設定](#app-settings)の「確認なしで開ける共有」に並び、いつでも削除できます。

| 一覧の表示 | 意味 |
|---|---|
| `\\fileserver\共有` | フォルダの表示とパスのコピー |
| `\\fileserver\共有\*.xlsx` | `.xlsx` を直接開く |
| `\\fileserver\共有\*.` | 拡張子のないもの (多くはフォルダ) を直接開く |

ブラウザーの確認は、これとは別にサイトごとに出ます。

### 直接開かないファイル {#blocked-types}

次の種類は、許可の有無にかかわらず直接は開かず、入っているフォルダを表示します。

| 種類 | 拡張子 |
|---|---|
| プログラム・スクリプト | `.exe` `.com` `.scr` `.pif` `.cpl` `.bat` `.cmd` `.ps1` `.psm1` `.ps1xml` `.vbs` `.vbe` `.js` `.jse` `.wsf` `.wsh` `.wsc` `.sct` `.hta` `.jar` `.jnlp` `.py` `.pyw` `.pyz` |
| インストーラー | `.msi` `.msp` `.mst` `.msix` `.msixbundle` `.appx` `.appxbundle` `.appinstaller` `.application` `.appref-ms` |
| Windows の設定・管理 | `.reg` `.inf` `.msc` `.chm` `.diagcab` `.settingcontent-ms` |
| ショートカット・接続先 | `.lnk` `.url` `.rdp` `.library-ms` `.search-ms` `.searchconnector-ms` |
| Office アドイン | `.xll` `.wll` `.xla` `.xlam` `.ppam` |
| ディスクイメージ | `.iso` `.img` `.vhd` `.vhdx` |

`.xlsm` や `.docm` などのマクロ付き文書は直接開けます。
「常に許可」を押すと、その共有にある同じ種類の文書は確認なしで開くので、信頼できる共有でだけ使ってください。

### 開けるサーバー {#servers}

次のどれかに当てはまるサーバーだけを開きます。それ以外は、確認画面を出さずに止めます。

- `fileserver` のように、ドットを含まない名前
- `.local` または `.lan` で終わる名前
- パソコンが参加している社内ドメインの名前
- 社内用の IP アドレス (`10.x.x.x`、`172.16.x.x`〜`172.31.x.x`、`192.168.x.x`、`169.254.x.x`)

## 5. 設定

### 拡張機能のオプション

ツールバーのアイコン →「オプションを開く」。
変更は、開いているページを再読み込みすると反映されます。

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/ext-options.png' | relative_url }}" alt="拡張機能のオプション画面" loading="lazy">
</figure>

| 項目 | 説明 |
|---|---|
| 有効にしたサイト | 許可済みサイトの一覧。ここから取り消せます |
| 本文中のパスもリンクにする | リンクになっていない `\\サーバー\共有` という文字列もリンクにします。サイトごとに設定します（既定はオフ）。空白を含むパスは `「」` や `" "` で囲まれていれば認識します |
| クリックしたときの動作 | 上の表のとおり |
| 変換したリンクに印を付ける | 変換済みのリンクが見分けられるようになります |

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/auto-link.png' | relative_url }}" alt="「本文中のパスもリンクにする」のオフとオンで、文章中のパスがリンクになるかどうかを比べた画面" loading="lazy">
  <figcaption>「本文中のパスもリンクにする」をオンにすると、文章中に書かれたパスもリンクになります</figcaption>
</figure>

### アプリの設定 {#app-settings}

スタートメニューから Parallel-Bridge-LocalLink を起動すると設定画面が開きます。

| 項目 | 説明 |
|---|---|
| 確認なしで開ける共有 | 「この共有を常に許可」で許可した内容の一覧 ([見方](#rules))。選んで削除できます |
| 動作テスト | UNC パスを入力して、開けるかどうかをその場で確かめられます |
| 言語 | 日本語 / 英語 / Windows の設定に合わせる（次の起動から反映） |
| 設定フォルダを開く | 設定ファイルの保存先を開きます |

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/app-settings.png' | relative_url }}" alt="アプリの設定画面。動作テスト、確認なしで開ける共有、拡張機能の入手、言語が並ぶ" loading="lazy">
</figure>

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/app-test.png' | relative_url }}" alt="アプリの設定画面の動作テスト" loading="lazy">
  <figcaption>「動作テスト」で UNC パスが受理されるか確かめられます</figcaption>
</figure>

## 6. 困ったとき

### リンクをクリックしても何も起きない

- Windows アプリがインストールされているか確認してください
  (スタートメニューに Parallel-Bridge-LocalLink があるかどうかで分かります)。
- ブラウザーの確認ダイアログを以前「ブロック」してしまった可能性があります。
  アドレスバー左のアイコンからサイトの権限を見直してください。

### そのページのパスがリンクにならない

- そのサイトで「このサイトで有効にする」を押しているか確認してください。
- パスが `<a>` リンクになっていない文章中の文字列の場合は、
  オプションで、そのサイトの「本文中のパスもリンクにする」をオンにしてください。
- 有効にする前や設定を変える前から開いていたページは、再読み込みしてください。

### 右クリックメニューに Parallel-Bridge が出ない

- そのサイトで「このサイトで有効にする」を押しているか確認してください。
- メニューが出るのは、共有フォルダへのリンクか、選択した文字列を右クリックしたときだけです。
- サーバー名が日本語のリンクでは出ないことがあります。
  リンクをそのままクリックするか、パスの文字列を選択して右クリックしてください。

### 「このサーバーは許可リストにありません」と出る

安全のため、Parallel-Bridge-LocalLink は**社内ネットワーク (LAN) 内のサーバー**にしかアクセスしません。
インターネット上のサーバーを指すリンクは開けません ([開けるサーバー](#servers))。

<figure class="shot">
  <img src="{{ '/assets/img/guide/ja/app-blocked.png' | relative_url }}" alt="「実行ファイルは直接開きません」「このリンクは開けません」の画面" loading="lazy">
</figure>

社内のサーバーなのにこの表示が出るときは、`files.example.co.jp` のような長い名前が使われていないか確認してください。
パソコンがそのドメインに参加していないと、社内のサーバーだと判断できません。
`\\files\共有` のような短い名前か、社内用の IP アドレスで書かれたリンクなら開けます。
ページの管理者に、リンクの書き換えを相談してください。

### 「このパスは見つかりませんでした」「サーバーに接続できませんでした」と出る

パスの綴りを確認してください。
VPN にこれから接続する場合や、オフラインで使えるファイルの場合は
「そのまま開く」で続行できます。

### 「この項目を開けませんでした」と出る

Windows がファイルやフォルダを開けなかったときに、理由と一緒に表示します。
パスの綴り、共有フォルダへのアクセス権、そのファイルを開けるアプリが入っているかを確認してください。

### 「実行ファイルは直接開きません」と出る

`.exe` や `.bat` などの実行ファイルや、`.msc` `.iso` のようにプログラムを含みうるファイルは、安全のため直接は開きません。
代わりに、それが入っているフォルダを表示します ([対象の一覧](#blocked-types))。

### 毎回ブラウザの確認ダイアログが出る

Edge / Chrome の仕様です。「常に許可」は**サイト単位**で効くので、
別のサイトからクリックすると改めて確認が出ます。

`http://` で始まるサイトでは「常に許可」を選べないため、毎回確認が出ます。
社内サイトが `https://` でも開けるなら、そちらを使うと「常に許可」を選べます。

## 開発を支援する

Parallel-Bridge は無料で使えます。気に入っていただけたら、開発の支援をお願いします。
支援は任意で、使える機能は変わりません。

- [GitHub Sponsors](https://github.com/sponsors/msmsrep)
- [Ko-fi](https://ko-fi.com/msmsrep)

## お問い合わせ

<small>不具合の報告や要望は [GitHub の Issues](https://github.com/msmsrep/Parallel-Bridge/issues) まで。</small>
