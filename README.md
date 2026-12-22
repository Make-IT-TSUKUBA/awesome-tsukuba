# Awesome Tsukuba

[![Awesome badge]][Awesome] [![Lint badge]][Lint] [![Deployment badge]][Deployment]

[Awesome]: <https://awesome.re>
[Awesome badge]: <https://awesome.re/badge.svg>

[Lint]: <https://github.com/Make-IT-TSUKUBA/awesome-tsukuba/actions/workflows/lint.yml>
[Lint badge]: <https://github.com/Make-IT-TSUKUBA/awesome-tsukuba/actions/workflows/lint.yml/badge.svg>

[Deployment]: <https://github.com/Make-IT-TSUKUBA/awesome-tsukuba/actions/workflows/pages/pages-build-deployment>
[Deployment badge]: <https://github.com/Make-IT-TSUKUBA/awesome-tsukuba/actions/workflows/pages/pages-build-deployment/badge.svg>

筑波大学に関連する便利なツール・サイト・スマホアプリなどをまとめています。
プルリクエストは歓迎です。自分のプロジェクトを掲載されたくない、消して欲しいなどの要望があればすぐに対応します。

## 公式サービス

### Webサービス・Webサイト

- [Tulips](https://www.tulips.tsukuba.ac.jp/lib/) - 附属図書館のサイト。蔵書の検索や、自分が借りている書籍一覧、貸出延長などがWeb上で行える。
- [生涯メールアドレス](https://futureship.sec.tsukuba.ac.jp/alumni/mail/) - 筑波大学を卒業しても一生使えるGsuiteアカウントが作成できる。
- [筑波大学カード](https://futureship.sec.tsukuba.ac.jp/tsukubacard/) - 年会費無料のクレジットカードで、大学付近店舗で優待がある。
- [つくばリポジトリ](https://tsukuba.repo.nii.ac.jp) - 筑波大学で生み出された研究・教育成果を永続的に蓄積・保存し、インターネットを通してどなたでも無料にアクセスできるように公開する学術コンテンツデータベース。

### クラウドサービス

- [sメール](https://www.u.tsukuba.ac.jp/email/) - 大学で利用できるメールアドレス。
- [ホーム使用量確認・増量](https://www.u.tsukuba.ac.jp/disk/) - ホームディレクトリの容量を増量申請できる。
- [OneDrive for Business](https://onedrive.live.com/about/ja-jp/signin/) - 1TBまでOnedriveが利用できる。
- [リモートアクセス](https://www.u.tsukuba.ac.jp/remote/) - 大学の共用パソコンにVNCやブラウザからリモートデスクトップが行える。

### ネットワーク

- [VPNサービス](https://www.cc.tsukuba.ac.jp/wp/service/vpn/) - 大学学内からのみアクセスできるページに大学学外からアクセスできる。
- [Wi-Fi](https://www.cc.tsukuba.ac.jp/wp/service/wireless/) - 学内のWi-Fiアクセスポイント。802.1x接続も可能。
- [eduroam](https://www.cc.tsukuba.ac.jp/wp/service/eduroam/) - eduroamに加盟している他の大学に行った時、その大学でWi-Fiを利用できる。

### ライセンス付与・割引

- [SPSS サイトライセンス](https://www.cc.tsukuba.ac.jp/wp/service/sl/spss/) - 統計解析ソフトウェアの有償ライセンスが無料で利用できる。
- [Mathematica サイトライセンス](https://www.cc.tsukuba.ac.jp/wp/service/sl/mathematica/) - Mathematica for Studentsが無料で利用できる。
- [Microsoft 製品 (EES 特典：個人使用)](https://www.cc.tsukuba.ac.jp/wp/service/sl/ees/tokuten/) - Microsoft Officeが無料でインストールできる。
- [Microsoft Azure Dev Tools for Teaching](https://www.cc.tsukuba.ac.jp/wp/service/sl/ees/microsoft_azuredevtools/) - Windows 11やVisual Studio Enterpriseなどが無料で利用できる。
- <s>[MS Surface (終了)](https://web.archive.org/web/20230331125105/https://www.cc.tsukuba.ac.jp/wp/service/surface/)</s> - Surfaceを割引価格で購入できる。
- [Apple On Campus (AOC)](https://www.cc.tsukuba.ac.jp/wp/service/apple-on-campus/) - Apple製品を割引価格で購入できる。

## 公式サービス関連

### KdB

#### CLI

- [kdb-parse](https://github.com/Mimori256/kdb-parse) - KdBのデータをjsonにする。
- [kdb-crawler](https://github.com/s7tya/kdb-crawler) - KdBの提供するcsvを機械可読性を高めたJSONに変換する。このプログラムによって生成されたJSONはGitHubからも参照できる。Rust製。
- [twinkle-parser](https://github.com/nandenjin/twinkle-parser) - KdBの提供するcsvを機械可読性を高めたJSONに変換する。ライブラリとしても利用可能。TypeScript製。
- [kdb2-crawler](https://github.com/until-tsukuba/kdb2-crawler) - KdBの提供するcsvやHTMLをJSONへ変換するツール群。Golang製。

#### Webサービス・Webサイト

- [KdBもどき](https://make-it-tsukuba.github.io/alternative-tsukuba-kdb/) - KdBの代替サービス。フロントエンドのみで動作する。KdBより検索が高速。
- <s>[sylms Explorer (終了)](https://sylms-explorer.open.coins.tsukuba.ac.jp/)</s> - KdBの代替サービス。独自のデータベースとAPIを持っている。KdBより検索が高速。
- <s>[KdBシラバスミラー](https://github.com/Make-IT-TSUKUBA/alternative-tsukuba-syllabus/)</s> - KdBが保存しているシラバスページをミラーするサイト。KdBもどきから表示できる。
- <s>[KdB2 (終了)](https://web.archive.org/web/20231004195830/https://kdb2.tsukuba.one/)</s> - KdBの代替サービス。シラバスを参照、検索するためのREST APIを持つ。[オープンソース](https://github.com/until-tsukuba/kdb2-server)。

### manaba

#### CLI

- [manaba-attend](https://github.com/shuuji3/manaba-attend) - Manabaの出席カード(respon)の提出を自動化するプログラム。
- <s>[atmnb (終了)](https://github.com/qqpann/atmnb)</s> manaba出席のコマンドラインツール、Node.js版。

#### GUIアプリケーション

- [Manaba Scoring](https://github.com/a3suger/manaba_scoring) - manabaのレポート採点業務を支援するアプリケーション。

#### ブラウザ拡張

- [manaba Enhanced (Chrome, Firefox)](https://chrome.google.com/webstore/detail/manaba-enhanced-for-tsuku/fldngcbchlbfgbccilklplmhljilhfch) - manabaの課題を色分けしたり、外部リンクのポップアップを消したり、コースのフィルタリングが行える。
- [irodoku manaba (Chrome)](https://chrome.google.com/webstore/detail/gpelakcpamkmpebmgnfdnpkcahckmijc) - manabaの課題ページに期限に応じた背景色を付ける。
- [Manaba Report Integration by Twin:te (Chrome)](https://chrome.google.com/webstore/detail/manaba-report-integration/gbcijpgbppbphpikpdohpgmpcgdemnai?hl=ja) - manabaの課題をGoogle TasksやTrelloと同期できる。
- [manaba2kdb (Chrome)](https://chrome.google.com/webstore/detail/manaba2kdb/ladninjcfokoplngpcmlfkijickcoanc) - manabaの科目番号をシラバス（KdB）へのリンクにする。
- [Tsukuba-syllabus (Chrome)](https://chrome.google.com/webstore/detail/tsukuba-syllabus/jplphmfnjbhjiibolbkbadnnjmoipjeb) - manabaのコースページにシラバス（KdB）へのリンクを追加する。
- [modern-manaba (Chrome)](https://chrome.google.com/webstore/detail/modern-manaba/oimcohooopcpjnmdgijjicdhkifopbli) - manabaのUIを変更し、使いやすさを向上させる。
- [Hide unsubmitted reports on Manaba (Chrome)](https://chrome.google.com/webstore/detail/hide-unsubmitted-reports/mgacphidgkikglalmfcfhebhppokoeim) - manaba上の'未提出課題'から任意の課題を隠す拡張機能。
- [manaba未提出課題を隠す (Chrome)](https://chrome.google.com/webstore/detail/manaba%E6%9C%AA%E6%8F%90%E5%87%BA%E8%AA%B2%E9%A1%8C%E3%82%92%E9%9A%A0%E3%81%99/jaenngkigiiphcijdfeamkfnpclopfbi) - 未提出課題一覧の任意の課題を隠す
- [Manaba Local Time (Userscript)](https://github.com/onokatio/manaba-local-time) - manabaにJSTと共にブラウザの現地時刻を併記します。
- [M TimeTable](https://github.com/slimalized/M-TimeTable) - 筑波大学のmanabaの各コースへのリンクを時間割形式に配置するブラウザ拡張。[Chrome拡張](https://chrome.google.com/webstore/detail/m-timetable/jmfoeljnikfibijlkhmjgpjkdendagab)。
- [Manaba24 for Tsukuba (Chrome)](https://chromewebstore.google.com/detail/lclihomnbcnjabamalgdeelhlkgjdcgf) - Manabaの締切時間表示を0:00ではなく前日の24:00に変更します。
- [Manabaedge for Tsukuba (Chrome)](https://chromewebstore.google.com/detail/manabadge-for-tsukuba/llngngnaoofnfekodekfgobkabdlfmbp) - Manabaの未提出課題の数を表示します。
- <s>[self-esteem (Chrome)](https://web.archive.org/web/20220509165748/https://github.com/yudukikun5120/self-esteem)</s> - manabaの成績ページで相対位置をパーセントで表示する。manaba Enhancedに統合されたため開発は終了した。

### PaperCut MF

#### CLI

- <s>[Papercut-Submit (終了)](https://github.com/kajyuuen/Papercut-Submit)</s> - 全学計算機のプリンタにファイルをアップロードするスクリプト。
- <s>[utprint (終了)](https://github.com/qqpann/utprint)</s> - 全学計算機PaperCut Printのコマンドラインツール、Node.js版。
- <s>[tsukuba-me](https://github.com/qqpann/tsukuba-me)</s> - Univ. of Tsukuba utils: Manama attend, and Zengaku Printer Upload (PaperCut). [npm](https://www.npmjs.com/package/tsukuba-me)

### TWINS

#### CLI

- <s>[twins2mkdir (終了)](https://web.archive.org/web/20221229111915/https://github.com/yudukikun5120/twins2mkdir)</s> - TWINS の履修科目を表す CSV ファイルから，科目ごとにディレクトリを作成するシェルスクリプト。
- [gpa_klis.py](https://gist.github.com/eniehack/f3aff92cff4ee86a7c1ba337073b8869) -  TWINSで生成されたCSVからGPAを計算するツール。klis用。
- <s>[twins (長期間未更新)](https://github.com/coins13/twins)</s> -  Command-line interface to TWINS。

#### Webサービス・Webサイト

- [twins-notification](https://github.com/shuuji3/twins-notification) - 筑波大学のTwinsの掲示板のお知らせをSlackに通知してくれるプログラム。

#### ブラウザ拡張

- [Put kdb link to twins subjects (Chrome)](https://chrome.google.com/webstore/detail/put-kdb-link-to-twins-sub/ddamljpbkecmjljapdkpepibancdiljd) - twinsの科目番号をシラバス（KdB）へのリンクにする。
- [TWINS Enhanced (Userscript)](https://github.com/mkobayashime/twins-enhanced) - しばらく操作しないときにtwinsから自動ログインされるのを防ぐ。
- [userscript-twins-insert-article-url-button (Userscript)](https://github.com/shuuji3/userscript-twins-insert-article-url-button) - 筑波大学のtwinsに「個別のお知らせページを開くボタン」と「他人と共有できるURLをコピーするボタン」を追加するスクリプト。
- [Advanced-Twins (Userscript)](https://github.com/chihiro-univ/Advanced-Twins) - Twinsの機能を拡張し、履修登録・削除、科目検索、シラバス確認などを改善するスクリプト。

### Tulips

#### ブラウザ拡張

- [tulips2calil](https://github.com/eniehack/tulips2calil) - 大学附属図書館の蔵書検索ページにcalilへのリンクを追加する。

## シチュエーション別

### 履修スケジュール確認

#### アプリ

- [Twin:te (iOS, Android)](https://www.twinte.net/) - 筑波大生専用時間割アプリ。PCからログインも行える。
- [つくぷら (iOS, Android)](https://newnet.jp/tsukuba-plus/) - 時間割、manabaの課題の締切、循環バスの次の便を確認できる筑波大生向けのアプリ。日本語、英語、中国語、韓国語に対応。

#### Webサービス・Webサイト

- <s>[Twinkle](https://twinkle.nandenjin.com/)</s> - 履修している授業を登録すると、Googleカレンダーと連携し授業の予定を自動登録してくれる。
- <s>[TwinCal(終了)](https://cal.tsukuba.io/)</s> - 履修している授業を登録すると、カレンダーファイル（.ics）を出力でき、GoogleカレンダーやAppleカレンダーなどにインポートできる。
- [TwinC](https://mimori256.github.io/twinc/#/) - 履修している授業を登録すると、カレンダーファイル（.ics）を出力でき、GoogleカレンダーやAppleカレンダーなどにインポートできる。

### CLI

- <s>[twinc-cli (終了)](https://web.archive.org/web/20230112145433/https://github.com/yudukikun5120/twinc-cli)</s> - TwinCのcommand-lineバージョン。

### 卒業要件、移行要件確認

#### Webサービス・Webサイト

- [筑波大学 総合学域群 移行要件チェックツール](https://boke.itsu.dev/scs-migration-checker/) - 総合学域群から他学科への移行要件をチェックできるツール。
- [そつぎょうできるかな](https://oshamashama.github.io/g-checker-for-itf/) - twinsからエクスポートしたcsvを読み込み、卒業や進級の履修要件に沿って単位修得ができているか確認できるツール。
- [卒業要件チェッカー](https://mimori256.github.io/Graduation-Checker/) - TWINS の成績データから、筑波大学の卒業要件を満たしているかどうか確認するツール。
- <s>[卒業要件を満たしたい(終了)](https://hiroto7.github.io/credits/)</s> - 卒業要件を満たしているかどうか確認するツール。

#### アプリ

- <s>[EscapeGoat(終了)](https://github.com/makky3939/EscapeGoat)</s> - 知識情報・図書館学類生向けの卒業判定アプリ。

#### CLI

- [klis-unicalc](https://github.com/Gild-shogi/klis-unicalc) - Klis用の他主専攻科目の残り単位数を計算するプログラム。

### 学内地図、交通

#### Webサービス・Webサイト

- [筑波大学 自販機 Map](https://vendmap.tsukuba.dev/) - 筑波大学構内の自動販売機の場所を一覧できるサイト。
- <s>[BusVis(終了)](https://web.archive.org/web/20220616063545/https://busvis.herokuapp.com/)</s> - 大学循環バスの現在位置や時刻表がわかるサイト。
- <s>[Campus GIS (アクセス不能)](https://web.archive.org/web/20250916124227/https://land.geo.tsukuba.ac.jp/campusgis/CampusGIS_jpn_big.aspx)</s> - 筑波大学構内の施設（レストランから非常電話まで）を航空写真や主題図上から確認できるサイト。

#### アプリ

- [えりたんBot (iOS, Android)](https://eritanbot.net/) - キャンパスマップや循環バスの時刻表や授業の教室検索が行えるアプリ。
- <s>[筑波大学 面積比較アプリ (Android, 終了)](https://web.archive.org/web/20220316115213/https://play.google.com/store/apps/details?id=info.nakajimadevnakajima.tsukubaunivcompare)</s> - 筑波大学の面積をGoogle Map上で体感できるアプリ。
- <s>[つくばモデルアプリ(終了)](https://www.newforestar.com/tsukubamodelapp/)</s> - 大学循環バスの現在位置や時刻表がわかるアプリ。
- <s>[iTsukuba(終了)](https://web.archive.org/web/20240417065533/https://app-liv.jp/1399122/)</s> - 時間割の管理やバスの時刻表がわかるアプリ。
- <s>[つくポン(終了)](https://iphone.308413110.com/ranking/detail/828517891/)</s> - 大学の時刻表や当日の天気、授業開始時刻のカウントダウンができるアプリ。

### 生活

- <s>[tsukuba-gc (長期間未更新)](https://github.com/ysakasin/tsukuba-gc)</s> - つくば市のゴミ収集カレンダーをJSONで出力する
- <s>[tsukuba-gc-lite (長期間未更新)](https://github.com/ysakasin/tsukuba-gc-lite)</s> - つくば市のゴミ収集カレンダーをicalで出力する
- [つくば市ゴミ出しカレンダー](https://garbage-calendar.tsukuba.page/) - つくば市のゴミ収集カレンダーをiCalendar形式で出力する

### その他

#### Webサービス・Webサイト

- [A+つくば](https://www.aplus-tsukuba.net/) - 講義に関するわからない点を匿名で質問でき、他の学生に回答してもらえるサービス。
- [Klis Statistics](https://argonism.github.io/KlisStatistics/) - klisの成績分布・授業評価がグラフィカルに表示できるサイト。
- <s>[Welcoins (長期間未更新)](https://github.com/coins13/welcoins)</s> - 新歓合宿および懇親会の出欠確認、出欠統計が行える簡易登録フォーム。
- <s>[self-esteem Grade Millefeuille (終了)](https://web.archive.org/web/20220902161724/https://yudukikun5120.github.io/self-esteem-millefeuille/)</s> - twins からエクスポートした CSV を読み込み、自分の成績分布を視覚化する。
- [筑波大学新歓Web](https://www.stb.tsukuba.ac.jp/~shinkan-web/) -  筑波大学のサークル等の団体の情報をまとめたポータルサイト。 [ソース](https://github.com/tsukuba-shinkan)
- <s>[桐の葉(終了)](https://github.com/himkt/kirinoha)</s> - 科目検索サービス。

#### アプリケーション

- <s>[Tsukuba mate(終了)](https://github.com/MuShare/Tsukuba-iOS)</s> - 筑波大生向けのフリマアプリ。
- [@tsukuba-neu/sawagani](https://github.com/tsukuba-neu/sawagani/blob/dev/README.md) - 課外活動団体が提出する収支計算書を、表計算ソフトのデータから生成することができる。

## ライブラリ・モジュール・パッケージ

### KdB

- [twinte-parser (npm)](https://www.npmjs.com/package/twinte-parser) - Twinte内部で利用するために開発された KdB のパーサー。
- [twinkle-parser (npm)](https://www.npmjs.com/package/twinkle-parser) - KdB のダウンロードデータを JSON に変換するためのパーサー。[Twinkle](https://twinkle.nandenjin.com/) のメンテナンスに利用されているツールを公開したもの。

### その他

- [ITF-Dic](https://github.com/nandenjin/itfdic) - MeCabで利用できる、筑波大学の独自語を自然言語解析辞書にまとめたもの。
- <s>[twins-core (npm, 終了)](https://www.npmjs.com/package/twins-core)</s> - TWINSをプログラムで読み取るためのライブラリ。
- [klis-b-thesis](https://github.com/mpkato/klis-b-thesis) - 知識情報・図書館学類の卒業論文・抄録用のLaTeX用スタイルパッケージ。参考文献をSIST-02で表記できるBeast言語テンプレートも入っている。
- [KLIS Thesis](https://ja.overleaf.com/latex/templates/klis-thesis/hvbfzckzcnck) - 知識情報・図書館学類の卒業論文用Overleafテンプレート。LaTeX Project Public License 1.3cでライセンスされている。

## SNS

- Misskeyインスタンス
  - <s>[misskey.until.tsukuba.one](https://misskey.until.tsukuba.one)</s>
  - <s>[tsukubaskey.com](https://tsukubaskey.com)</s>
  - [mi.tsukuba.dev](https://mi.tsukuba.dev)

## イベント

### アドベントカレンダー

#### 2025

##### 学群・学類

- [klis Advent Calendar 2025](https://adventar.org/calendars/11538)
- [mast Advent Calendar 2025](https://adventar.org/calendars/11736)
- [coins Advent Calendar 2025](https://adventar.org/calendars/11747)
- [比文アドカレ Advent Calendar 2025](https://adventar.org/calendars/12136)
- [2025_Tsukuba_biol Advent Calendar 2025](https://adventar.org/calendars/12205)
- [coens Advent Calendar 2025](https://adventar.org/calendars/11784)
- [esys Advent Calendar 2025](https://adventar.org/calendars/12376)

##### サークル・学生団体

- [jsys Advent Calendar 2025](https://adventar.org/calendars/11933)
- [吹団アドカレ〜去年の分も埋まってないけどやってもいいいよねスペシャル〜 Advent Calendar 2025](https://adventar.org/calendars/12575)
- [ねおぽりすアドベントカレンダー部2025🎵 Advent Calendar 2025](https://adventar.org/calendars/11745)
- [げんしけんアドカレ Advent Calendar 2025](https://adventar.org/calendars/12194)

##### その他

- [かふぇおれ Advent Calendar 2025](https://adventar.org/calendars/11752)
- [298production Advent Calendar 2025](https://adventar.org/calendars/12321)

#### 2024

##### 学群・学類

- [biol2024 Advent Calendar 2024](https://adventar.org/calendars/10900)
- [esys Advent Calendar 2024](https://adventar.org/calendars/10873)
- [mast Advent Calendar 2024](https://adventar.org/calendars/10425)
- [coins Advent Calendar 2024](https://adventar.org/calendars/10367)
- [klis Advent Calendar 2024](https://adventar.org/calendars/10419)

##### サークル・学生団体

- [2024年度筑波大学文芸部【新】 Advent Calendar 2024](https://adventar.org/calendars/11177)
- [jsys Advent Calendar 2024](https://adventar.org/calendars/10646)
- [筑波大学吹奏楽団Advent Calendar 2024 Advent Calendar 2024](https://adventar.org/calendars/10432)

##### その他

- [かふぇおれ Advent Calendar 2024](https://adventar.org/calendars/9930)
- [筑波大学AC入試 Advent Calendar 2024](https://adventar.org/calendars/10969)
- [人・文 Advent Calendar 2024](https://adventar.org/calendars/10697)
- [298 production Advent Calendar 2024](https://adventar.org/calendars/10509)

#### 2023

参考: [筑波大関連アドベントカレンダーまとめ2023](https://hackmd.io/@fcBHSyQ9RWyzkonRCnIVTQ/ByAVvxG4p)

##### 学群・学類

- [筑波大学人文・文化学群 Advent Calendar 2023](https://adventar.org/calendars/9196)
- [比文のひとびと Advent Calendar 2023](https://adventar.org/calendars/9220)
- [（主に）生物学類生の群れ Advent Calendar 2023](https://adventar.org/calendars/9248)
- [理工学群など Advent Calendar 2023](https://adventar.org/calendars/9251)
- [coins Advent Calendar 2023](https://adventar.org/calendars/9226)
- [mast Advent Calendar 2023](https://adventar.org/calendars/9098)
- [klis（筑波大学情報学群知識情報・図書館学類） Advent Calendar 2023](https://adventar.org/calendars/8957)
- [芸専の思想 Advent Calendar 2023](https://adventar.org/calendars/9282)

##### サークル（学生団体）

- [ねおぽりすアドベントカレンダー部2023 Advent Calendar 2023](https://adventar.org/calendars/9201)
- [吹団あどべんとかれんだー Advent Calendar 2023](https://adventar.org/calendars/9221)
- [TKBGSK（筑波大学現代視覚文化研究会） Advent Calendar 2023](https://adventar.org/calendars/9312)
- [つくばフォーク村アドベントカレンダー2023 Advent Calendar 2023](https://adventar.org/calendars/9317)

##### その他

- [298production Advent Calendar 2023](https://adventar.org/calendars/9079)
- [筑波NSミライラボ Advent Calendar 2023](https://qiita.com/advent-calendar/2023/tsukuba-ns-mirailabo)
- [天久保 Advent Calendar 2023](https://adventar.org/calendars/8938)
- [ITF.20生クソツイ集 Advent Calendar 2023](https://adventar.org/calendars/9230)
- [かふぇおれ Advent Calendar 2023](https://adventar.org/calendars/9211)

#### 2022

- [mast Advent Calendar 2022](https://adventar.org/calendars/8006)
- [klis Advent Calendar 2022](https://adventar.org/calendars/8181)

#### 2021

- [筑波大学 Advent Calendar 2021](https://adventar.org/calendars/6472)
- [mast Advent Calendar 2021](https://adventar.org/calendars/6614)
- [klis Advent Calendar 2021](https://adventar.org/calendars/6617)

#### 2020

- [coins20 Advent Calendar 2020](https://adventar.org/calendars/6010)

### トークイベント・LT会

#### mastLT

- [mastLT #2](https://togetter.com/li/296599)
- [mastLT #5](https://web.archive.org/web/20220521121833/https://ko31.github.io/atnd-archive/event/49644.html)
- [mastLT #6](https://togetter.com/li/818833)
- [mastLT #7](https://twipla.jp/events/211202)

#### coinsLT

- [ホームページ](https://coinslt.org/)
- [coinsLT 0](https://web.archive.org/web/20191212052908/https://atnd.org/events/51236)
- [coinsLT 1](https://connpass.com/event/10073/)
- [coinsLT 10](https://connpass.com/event/10782/)
- [coinsLT 11](https://coinslt.connpass.com/event/17415/)
- [coinsLT 110](https://connpass.com/event/152289/)
- [coinsLT 111](https://connpass.com/event/173974/)
- [coinsLT 1000](https://amakubo.connpass.com/event/288675/)

#### esysLT

- [esysLT #1](https://togetter.com/li/661516)
- [esysLT #2](https://togetter.com/li/730719)
- [esysLT #3](https://togetter.com/li/822356)

#### ITF.競プロCTF勉強会

- [第二回](https://web.archive.org/web/20191216050015/https://atnd.org/events/73804)

#### その他

- [情つくば](https://twitter.com/inftsukuba) [Youtube](https://www.youtube.com/channel/UCgNjwsxZCf4EInQuu06ZuUA)
- [春日LT](https://web.archive.org/web/20201104133833/https://ko31.github.io/atnd-archive/event/87734.html) [Youtube](https://www.youtube.com/watch?v=oF6cuDEdlPY)

## 情報収集

### Twitter Bot

- [えりたんBOT @eritanbot](https://twitter.com/eritanbot) - 循環バスの時刻表や授業の教室検索が行えるbotアカウント。スマホアプリも存在する。
- [筑波大学 学生お役立ち情報(自動向け投稿アカウント) @Utsukuba_auto](https://twitter.com/Utsukuba_auto) - 学内のセンターやサイトの新着情報を自動投稿する。
- [筑波大学附属図書館 / 新着資料非公式Bot @tulipsnewbooks](https://twitter.com/tulipsnewbooks) - 図書館の新着資料を自動投稿する。[ソース](https://github.com/eggplants/nowlibcraw)
- <s>[ITF.授業通知bot @itf_notify (更新停止)](https://github.com/himkt/bulletin_bot)</s> - 筑波大学・大学院の授業に関する掲示をTwitterでお知らせするBot。[ソース](https://github.com/himkt/bulletin_bot)

### フィード・RSS

#### 全学生向け

- [Twins掲示板 在学生へのお知らせ](https://mkobayashime.github.io/twins-announcements/twins-announcements-atom1.xml)
- [筑波大学 公式サイト ニュース](https://www.tsukuba.ac.jp/news/rss)
- [筑波大学 情報環境機構 学術情報メディアセンター](https://www.cc.tsukuba.ac.jp/wp/feed/)
- [筑波大学保健管理センター](https://www.hokekan.tsukuba.ac.jp/feed)
- [筑波大学厚生会 福利厚生施設案内](https://kosei.sec.tsukuba.ac.jp/feed/)
- [筑波大学体育センター](https://www.sapec.tsukuba.ac.jp/?feed=rss2)
- [全学計算機システム](https://www.u.tsukuba.ac.jp/feed/)

#### イベント

- [筑波大学 スポーツデー](https://www.stb.tsukuba.ac.jp/~spoday/?feed=rss2)
- [中央アジア・日本人材育成プロジェクト](https://centralasia.jinsha.tsukuba.ac.jp/feed)
- [筑波大学スチューデントサポートセンター](https://ssc.sec.tsukuba.ac.jp/feed)

#### その他

- <s>[筑波大学基金 (終了)](https://web.archive.org/web/20240224064022/https://futureship.sec.tsukuba.ac.jp/news/rss)</s>
- [筑波大学学生相談室](https://soudan.sec.tsukuba.ac.jp/feed)
- [筑波大学　オープンファシリティー推進機構](https://openfacility.sec.tsukuba.ac.jp/public/feed/)
- [筑波大学 春日地区クラス代表者会議](https://www.stb.tsukuba.ac.jp/~kasuga-campus/feed)

## 学生団体・サークル・有志など

大学内に存在するソフトウェア開発を行う団体や、プログラマーっぽい人が集まる団体、授業などについて。

- [筑波大学を便利にする会](https://github.com/Make-IT-TSUKUBA)
- <s>[open-coins (終了)](https://web.archive.org/web/20220805130150/https://www.open.coins.tsukuba.ac.jp/)</s> - 学類の使わなくなった古い計算資源を用いてサービスを提供する団体。学類共同マシンの起動中OSをオンラインで確認できるサービスなどがある。
- [全代会 総務委員会 情報部門](https://www.stb.tsukuba.ac.jp/~zdk/committee-general-affairs)
- [全代会 情報処理推進特別委員会](https://www.stb.tsukuba.ac.jp/~zdk/ipc)
  - UNTIL
- [筑波大学学園祭実行委員会 情報メディアシステム局](https://sohosai.com/committee)
- [筑波大学情報科学類誌 WORD編集部](https://www.word-ac.net/)
- [情つくば](https://twitter.com/inftsukuba)
- [OpenEsys](https://ayu.open.esys.tsukuba.ac.jp/)
- [AC部屋](http://www.ac-room.org/)
- Tsukuba System Programming Enthusiasts - システムプログラミングに関するコミュニティ。筑波大学のDiscord Student Hubから参加できる。
- <s>[COINS Project(終了)](https://web.archive.org/web/20170910061122/http://coins-p.cs.tsukuba.ac.jp/)</s> - coins学生によるサービス開発グループのサイト。

## 講義

- [情報特別演習I](https://kdb.tsukuba.ac.jp/syllabi/2022/GB13312/jpn/0/)
- [情報特別演習II](https://kdb.tsukuba.ac.jp/syllabi/2022/GB13322/jpn/0/)
- [情報科学特別演習](https://kdb.tsukuba.ac.jp/syllabi/2022/GB13332/jpn/0/)
- [COJT](http://www.cojt.or.jp/tkb/)
- [enPiT](https://enpit.coins.tsukuba.ac.jp/about/)
