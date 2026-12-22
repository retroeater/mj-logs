# CHAT-1222-SRV-86

- 着手日時: 2026-12-22
- 対象issue: #734
- ブランチ: work/1222-srv-handover
- 着手時HEAD: 896e36c34c

## 指示

【Claude作成】Claude Code 向け指示：SRV のチャット（2026-12-18〜22）の申送りを、規則と記録に書く（Safari の確かめ・check-assets の時機・チャット側の手順）

Chat-Ref: CHAT-1222-SRV-86

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-srv-handover を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SRV のチャット（CHAT-1218-SRV-65〜CHAT-1222-SRV-85）の振り返りとレビュー（同じチャットの Fable 5.2 による読み直し）で出た知見のうち、手順に落とせるものを規則に書き、平野さんの決定を記録する。コード・生成物・ワークフローは変えない。

### 決定（2026-12-22、平野さん）
- Safari の確かめ: 段1（Code のセッションに WebKitGTK を入れて撮る。CHAT-1221-SRV-80 の方法）を導入し、全セッションに周知する。段2（Actions の Linux で Playwright の WebKit）・段3（Actions の macOS で Safari）は案として保留し、段1で見つからない問題が起きたときに再検討する。段2・3の調べも今はしない
- 平野さんの手作業の自動化の1つ目を採る: 平野さんが「開始済み」と伝えた後は、チャット側が時間を置いて mj-logs を自分で読みに行く（最終報告の URL を平野さんが送らなくても進む。送ってもよい）
- 4つ目（プレビューの画像をチャット側が先に見る）: 進めてよい。開発中の画面がいつでも見られる状態は望ましくないので、確かめが済んだら速やかに消す。遅くとも週次のログの片付けで消える形にする
- Bootstrap への依存を完全に無くす作業（2026-12-11 の決定の案A。クレジットの行と MIT の表示を消すまで）を、段4の最後から、次の SRV の最初の作業に前倒しする。最初は調べの指示（残りの数と、TOP の古いナビの片付け②が済んだか）から始める（2026-12-11 の決定の「段4の最後に」を置き換える）
- 未決（記録だけ）: 2つ目（伝言をプロジェクトの文書で渡す）と3つ目（属性を足すだけの差分の、ほかの系列への確かめの省き方）は、平野さんがチャット側に問い返していて、まだ決まっていない

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由（docs/notes/chat-routines.md「申送り」の順で検討した）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| K1: 写真に重ねる印など、位置で見せる変更を Chromium だけで撮り比べ、WebKit だけの不具合（SVG の高さが 150px になる）が本番に出た（SRV-78） | 推論的センサー（Code の手順）＋手順の文書 | 計算的センサー（CI で WebKit・Safari）は平野さんの決定で保留。Code が手順で確かめる形にする |
| K2: 調べの指示（SRV-79）で、WebKit が無い環境の Code が「入れられない」と止まり、次の指示（SRV-80）で apt の `webkit2gtk-driver` を入れて再現できた（1往復の無駄） | 推論的センサー（K1 と同じ手順に「無ければ入れる」を書く）＋ガイド文（チャット側が指示に書く1行） | 入れてよい道具と入れ方が docs に無いと、Code は毎回止まる。チャット側の指示の書き方は機械で確かめられない |
| K3: 新しい最上位のファイル（`favicon.svg`）を足した指示（SRV-71・74）が「マージしない」ため check-assets を流さず、マージの指示（SRV-82）で初めて落ちた | 推論的センサー（Code の手順）| 計算的センサー（check-assets）は既にある。足りないのは流す時機で、作業ブランチでの手動実行を Code の手順にする |
| K4: 平野さんが最終報告の URL を毎回送っていた | ガイド文（チャット側の手順） | チャット側の動きで、リポジトリの仕組みでは確かめられない |
| K5: プレビューの見た目を、平野さんが毎回すべて開いて確かめていた | ガイド文（チャット側の手順）。置き場所と片付けは既にある仕組みを使う | docs/notes/cloudflare.md に「Code が撮った画像は作業ブランチの `docs/logs/<Chat-Ref>/` に置いてよい（`cleanup-logs.yml` が消す、#585。mj-logs には写らない）」がある（要確認）。公開の場所に置かずに済み、週次で消える |

- K1・K2 の手順の出どころ: CHAT-1221-SRV-80 のログの経過（Ubuntu の `webkit2gtk-driver`〈WebKitWebDriver と MiniBrowser〉と Xvfb を apt でコンテナにだけ入れ、WebDriver の REST を python の requests で操作。リポジトリの依存は足さない。暗い配色は撮れていない）。`playwright install` は禁止のまま（SRV-79 のログ）
- 追記先の案（Code が残り容量と主題で決め、決めた理由を書く）:
  - K1〜K3 の Code 向けの規則: `.claude/rules/` に、触るファイルで読み込まれる規則として置く案（K1・K2 は `style.css`・`assets/**/*.css`・写真や印を描く JS、K3 は最上位にファイルを足すとき）。`.claude/rules/` の `paths` で当てにくいとき（最上位に新しいファイルを足す、は変えるファイルが決まらない）は、CLAUDE.md か docs/notes/ の当たる文書に書く。上限のある文書（CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md）に足すときは、今の bytes・上限・警告域との差を測ってから
  - WebKitGTK の入れ方と操作の手順そのもの: docs/notes/ の当たる文書に節を1つ（候補: cloud-sessions.md か self-review.md「検証の証跡」）。規則からはその節を指す
  - K1・K2・K4・K5 のチャット側の規則: docs/notes/chat-routines.md の当たる節に、規則と理由の一句で1行ずつ（事例は docs/notes/handover-archive-2026.md へ）
- チャット側の規則の文面の案（Code が今の文書の言い回しにそろえて直してよい）:
  - 位置で見せる変更（重ねる・絶対配置・SVG や画像を足す・行の高さに関わる）の指示: 撮り比べに WebKit（WebKitGTK）の 390px を入れ、「無ければ手順の節のとおり入れて試す」と書く。平野さんの実機だけで起きる不具合の調べの指示も同じ
  - 最上位にファイルを足す指示: マージしない指示でも、作業ブランチで check-assets を流すことを手順に入れる
  - 平野さんが「開始済み」と伝えた指示: チャット側は予約（同じチャットに届くもの）で時間を置いて mj-logs を読みに行き、報告があれば読んで進める。無ければもう一度予約する（回数の上限は Code が案を書く。平野さんが URL を送ったら、それを先に読む）
  - プレビューで止まる指示: 直した所の画像を `docs/logs/<Chat-Ref>/` に置かせ、チャット側が先に見てから、平野さんには実機でしか分からない所だけを頼む。マージの指示の手順に、その画像を消すことを入れる
- プロジェクトの指示（claude.ai の側）の「平野さんは…最終報告の公開ログの URL（1行）を送る」は、平野さんが直す（リポジトリの外。この指示では扱わない）

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。追記先の候補の文書の bytes を測り、上限のある文書は上限・警告域との差を表にする。`.claude/rules/` の今のファイルと `paths` の書き方、docs/notes/cloudflare.md の画像の置き場所の行、`cleanup-logs.yml` が `docs/logs/<Chat-Ref>/` の画像も消すか、docs/notes/handover-archive-2026.md の「外した記述」の節に今回足す行と同じ趣旨が無いかを読む。`git branch -r --no-merged origin/cloudflare` で、追記先の同じ節を変えている未マージの work/ が無いかを確かめる
2. 上の表の K1〜K5 を、決めた追記先に書く（規則と理由の一句。事例は archive へ）。WebKitGTK の手順は、SRV-80 のログの経過を読み、実際にこのセッションで1回入れて 390px の画面を1枚撮れることを確かめてから書く（撮れなければ、撮れた所までと詰まった所を書く）。上の「決定」を docs/decisions の当たるファイルに記録する（Safari の段・手作業の自動化は operations.md、Bootstrap の前倒しは site-review.md。同じ趣旨があれば置き換え・拡張してよい）
3. docs/decisions/operations.md に、申送りの節（2026-12-22、SRV）を書く: 振り返りの事実（下の「事実」）と、次に SRV を継ぐチャットの振り返りで確かめる約束（下の「約束」）。足した・変えた文書ごとに、変えた後の全文（長い文書は変えた節の全文）をログに貼り、前後の bytes を表にして、判断待ちで止まる

事実（チャット側の振り返りから。記録に写すもの）:
- CHAT-1218-SRV-65〜CHAT-1222-SRV-85 で、ケーキと輪（#775、閉じた）・画像3点の置き換え・サイトのアイコン・404 の「もしかして」と入口4つが本番に入った。#754 は閉じた。#734 は開いたまま
- 往復が増えた所: SRV-78 の後に Safari だけの不具合が本番に出て SRV-79〜81 の3本を足した。SRV-82 が check-assets で止まり SRV-83 を足した。SRV-65 の指示に日数の数え誤り（4日分と書いたが5日分）があった
- 前回（2026-12-09 の申送り〈SRV〉）の約束 (a)〜(d) のうち、(d)「選択肢を出す前に、その案が実物の仕組みで成り立つかを確かめる」を1件守れなかった（アイコンの案で check-assets の許可リストを確かめなかった）。(a)(c) は守れた。(b) は当たる場面が無かった

約束（次の振り返りで確かめる）:
- (a) 位置で見せる変更の指示に、WebKit の撮り比べを入れたか
- (b) 最上位にファイルを足す指示で、マージの前に check-assets を流させたか
- (c) 「開始済み」の後に、チャット側が自分でログを読みに行ったか
- (d) プレビューで止まる指示で、チャット側が先に画像を見たか

## 止まる条件
- #734 が閉じている、他セッションの着手中コメントがある
- 未マージの work/ ブランチが、追記先の同じ節を変えている
- 上限のある文書に足すと警告域に入る（足さずに、別の置き場所の案を書いて止まる）
- archive の「外した記述」に、今回足す行と同じ趣旨の行がある（足さずに、その行を引用して止まる）
- docs/notes/cloudflare.md の画像の置き場所の決まりが、上の前提と違う（K5 は書かずに、実物を引用して報告する。ほかは進める）
- コード・生成物・ワークフロー・テストの変更が要る（`.claude/rules/`・docs のほかは変えない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SRV-86.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`SRV` の重複は続きの番号で該当しない。#734 は open、他セッションの着手中コメントなし（最後は SRV-85 の結果）。指示欄の末尾は指示文の最後の行と一致。雛形の行は揃っている。work/1222-srv-handover はリモートに無く、origin/cloudflare から切った
- ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表は前提にある（#492 の条件を満たす）
- 手順1: #734 に着手のコメント（7933050698）

### 追記先の候補の読み込み（手順1）

上限のある文書（値は `check-assets.yml` の「ガイド文書の大きさ」。純増の検知は警告域の 2KB 下〈23552 bytes〉を超えて増えたとき）:

| 文書 | 今の bytes | 警告域 | 上限 | 警告域との差 |
|---|---|---|---|---|
| CLAUDE.md | 21827 | 25600 | 27648 | 3773 |
| docs/handover.md | 22336 | 25600 | 27648 | 3264 |
| docs/notes/chat-side-operations.md | 22308 | 25600 | 27648 | 3292 |
| docs/instruction-template.md | 10595 | 12288 | 14336 | 1693 |
| `.claude/rules/*.md` の合計（guide-docs.md 1585・workflows.md 1779） | 3364 | 8192 | 10240 | 4828 |

上限の無い候補: docs/notes/chat-routines.md 54455、docs/notes/cloud-sessions.md 26275、docs/notes/self-review.md 6430、docs/notes/handover-archive-2026.md 176998、docs/decisions/operations.md 794888、docs/decisions/site-review.md 180482

- `.claude/rules/` は guide-docs.md（4文書）と workflows.md（`.github/workflows/**`）の2つ。どちらも先頭の `paths:` に引用符つきの glob を並べる形
- docs/notes/cloudflare.md の画像の置き場所の行（「work/ ブランチのプレビュー」の節）: 「Code が撮った画像は URL と別で、作業ブランチの `docs/logs/<Chat-Ref>/` に置いてよい（ログの `.md` と一緒に `cleanup-logs.yml` が消す、#585。mj-logs には写らないので、チャット側は REST で読む。docs/notes/chat-side-operations.md から移した）」。指示の前提（K5）と同じ
- `cleanup-logs.yml`（判定は scripts/cleanup_logs.py）は、消すと決めたログ `CHAT-….md` と同じ名前のフォルダ（`docs/logs/<Chat-Ref>/`）も `shutil.rmtree` で消す（`attachment_folder`・`remove_logs`）。ただし消すのは cloudflare 上の、最終コミットから7日以上たち、`## 報告` が完了で「判断が必要なこと」「エラー」が「なし」のログ（取り下げ・続き先が完了のものを含む）だけ。判断待ちのログと、未マージの作業ブランチの上の画像は消さない
- docs/notes/handover-archive-2026.md の「外した記述」の節（2026-09-28〜2026-11-13 の8節）と全体を、WebKit・Safari・開始済み・画像を先に見る・最上位と check-assets で検索し、今回足す行と同じ趣旨の行は無かった
- 未マージの work/ ブランチ（11本）のうち、追記先の候補のどれかを変えているのは work/1221-eks の docs/decisions/site-review.md だけで、末尾への節の追記（2026-12-21、CHAT-1221-EKS-15）。今回の追記先（2026-12-18 の節の Bootstrap の行・末尾への新しい節）とは同じ節でない
- 前回の SRV の申送りは docs/decisions/operations.md「2026-12-09（CHAT-1209-SRV-14）」。約束は (a)〜(d)。ほかの系列の約束は、operations.md で使われていない次の空きの記号を使う決まり（例: 2026-12-21 の CHAT-1221-AIC-154 の節が (cj)〜(cl)）。今回の約束の (a)〜(d) は、2026-12-09 の (a)〜(d) と同じ記号になるので、次の空きの (cm)〜(cp) にする（未マージの作業ブランチの operations.md にも (cm) 以降は無い）
- 手順2: WebKitGTK の手順を実物で確かめた（下の「WebKitGTK の確かめ」）。K1〜K5 を下の追記先に書き、決定を docs/decisions に記録した


### WebKitGTK の確かめ（手順2）

- このコンテナには SRV-80 で入れた `webkit2gtk-driver`（WebKitGTK 2.52.6）と Xvfb が残っていた。入れ方を確かめるため `apt-get install --reinstall -y webkit2gtk-driver` を流し、archive.ubuntu.com から取得して入った（562 kB、約4秒）
- SRV-80 の方法（WebKitWebDriver の REST を requests で操作し、MiniBrowser の窓を 390×844 にする）では、窓の幅を 390・300・200 のどれにしても `window/rect` の答えと `innerWidth` が 447 だった。MiniBrowser の道具の列のため、窓が 447px より狭くならない。**SRV-80 のログの「390px の窓」は実際は 447px だった**（SRV-80 の再現と直しの結論は変わらない。447px でも 480px 以下のブレークポイントに入る）
- 試して使わなかった形: Xvfb の画面を 390×844 にして `--full-screen`（窓が 1024×768 のままで、画面より大きくなった）、`GDK_DPI_SCALE=0.5`（`devicePixelRatio` が 0.5 になり、CSS の幅が 894px になった）。CSP の `frame-src`・`frame-ancestors` のため iframe で包む形も使えない
- 使った形: apt で `gir1.2-webkit2-4.1` と `python3-gi-cairo` を足し（コンテナにだけ）、`/usr/bin/python3.12` の GObject で WebView だけの窓を 390×844 で開く `wk390.py`（全文は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」）。`python3`（/usr/local/bin、別の版）は `gi` を読めない
- 結果（本番の `/`）: 明・暗とも `innerWidth` 390、`innerHeight` 844、`devicePixelRatio` 1、`(max-width: 480px)` が真、暗は `prefers-color-scheme: dark` が真、UA に `mj-internal`。PNG は 390×844 で、TOP の上の部分が明・暗で撮れた（画像は scratchpad に置き、コミットしていない。選手の名前が写るため）
- 不具合の再現: 本番の `/pro/?month=12` で、ケーキの SVG（今日が誕生日の行の1つ）の高さは 16px。marks.css に CSSOM で `.mj-mark-cake svg { position: static !important; inset: auto !important; }` を足して直しを打ち消すと 150px になった（SRV-78 の不具合の形）
- 文書に載せたスクリプトは、文書から抜き出して1回流し、390×844・暗で撮れることを確かめた（本番の存在しない URL、404 のページ）

### 追記先と理由（手順2）

| 知見 | 追記先 | 理由 |
|---|---|---|
| K1・K2（Code） | `.claude/rules/webkit.md`（新規、`paths`: `style.css`・`assets/**/*.css`・`assets/marks.js`） | 位置で見せる変更で触るファイルを開いたときだけ読み込まれる。写真や印を描く JS は `mj-mark` を使うのが `assets/marks.js` だけだった（`grep -rln mj-mark assets/*.js scripts/*.py`）。`.claude/rules/` の合計は 3364 → 4061 bytes（警告域 8192） |
| WebKitGTK の手順 | docs/notes/cloud-sessions.md に節「WebKit（Safari 相当）で撮る」 | コンテナに入れる道具の話で、「ローカル確認の代わりにプレビュー」の隣が読む場面に合う。self-review.md「検証の証跡」は証跡の書き方の節で、手順の置き場所に合わない |
| K3（Code） | CLAUDE.md「判断・作業の原則」の `.assetsignore` の行の続き（1行） | 「最上位にファイルを足す」は変えるファイルが決まらず、`paths` で当てられない。新しいファイルを足すときに読む既存の行に足した。CLAUDE.md は 21827 → 22040 bytes（警告域 25600、純増の検知 23552 より下） |
| K1・K2・K3・K5（チャット側） | docs/notes/chat-routines.md「指示の種類ごとの確かめ」に3行（「見た目の確かめをプレビューでさせる指示」の行の後） | 指示を書く場面で読む節。プレビュー・見た目の行の隣に置いた |
| K4（チャット側） | docs/notes/chat-routines.md「期日とカレンダー」に1行（予約の行の後）と、docs/notes/chat-side-operations.md「作業ログの読み方」の既存の行の括弧書き | 予約の決まりはこの節にある。chat-side-operations.md の「平野さんが送るのは…URL だけ」の行が、送らなくても進む決定と食い違って読めるので、同じ行に参照を足した（22308 → 22471 bytes、警告域 25600） |
| 事例 | docs/notes/handover-archive-2026.md に節「2026-12-22 の申送り〈SRV〉」 | 規則の行は規則と理由の一句にし、事例はここへ |

- K4 の予約の回数の上限（指示の「Code が案を書く」）: 最初は20分後、仕上がっていなければ20分おきに、3回（約1時間）で仕上がらなければ平野さんに Code の画面を確かめてもらう（既にある #454 の手順）。案で、平野さんの決定ではない
- K5 の片付け: 決定は「遅くとも週次のログの片付けで消える形」。`cleanup-logs.yml` が消すのは cloudflare の上で完了から7日たったログのフォルダだけで、判断待ちのログと未マージのブランチの画像は消えない。そこで規則は「続きの指示（マージ・取り下げ）の手順にフォルダを消すことを入れる」を主にし、週次の片付けは保険の扱いにした（下の「判断が必要なこと」）
- 決定の記録: Safari の段・手作業の自動化・未決の2つは docs/decisions/operations.md の新しい節。Bootstrap の前倒しは docs/decisions/site-review.md の新しい節と、2026-12-11 の決定の行（2026-12-18〈CHAT-1218-SRV-65〉の節）の「段4の最後に」の後ろに前倒しの括弧書き
- テスト: Python `OK (skipped=1)`、JS `pass 375 / fail 0`。check-assets: 作業ブランチ bedd4ecefe で run 50946903551 が success（ガイド文書の大きさの検査を含む。ジョブの注釈は0件で、警告は出ていない）
- 自己レビュー（サブエージェント）: docs と `.claude/rules/` だけの変更で、CLAUDE.md の対象（コード・生成物・ワークフロー・配信設定）に当たらないので行っていない

### 変えた後の本文（手順3）

前後の bytes（`wc -c`）:

| 文書 | 前 | 後 | 増減 |
|---|---|---|---|
| CLAUDE.md | 21827 | 22040 | +213 |
| docs/notes/chat-side-operations.md | 22308 | 22471 | +163 |
| docs/notes/chat-routines.md | 54455 | 56815 | +2360 |
| docs/notes/cloud-sessions.md | 26275 | 29799 | +3524 |
| docs/notes/handover-archive-2026.md | 176998 | 178431 | +1433 |
| docs/decisions/operations.md | 794888 | 801042 | +6154 |
| docs/decisions/site-review.md | 180482 | 181122 | +640 |
| .claude/rules/webkit.md | 0 | 697 | +697 |
| `.claude/rules/*.md` の合計 | 3364 | 4061 | +697 |


#### .claude/rules/webkit.md（全文）

````markdown
---
paths:
  - "style.css"
  - "assets/**/*.css"
  - "assets/marks.js"
---

# 位置で見せる変更を WebKit でも撮る

- 重ねる・絶対配置・SVG や画像を足す・行の高さに関わる変更は、Chromium の撮り比べに加えて、WebKit（WebKitGTK）の 390px で変えた所を撮る
  （Safari だけの崩れは Chromium では見えない。#775）。平野さんの実機だけで起きる不具合の調べも同じ
- WebKitGTK が無ければ止まらずに入れて試す（手順は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」）。入らない・撮れないときは、撮れた所までを書き、「未確認の項目」に回す
````


#### CLAUDE.md「判断・作業の原則」（節の全文）

````markdown
### 判断・作業の原則
- **セッションから到達できない領域（Cloudflareダッシュボード、ブラウザでの本番の見え方など）の状態を、到達できないことを根拠に「無い」と結論づけない。**
  確かめられる手段（check-runs、issueの検索など）を試し、残りは平野さんに確認する（#169）。平野さんの目視申告値は
  「申告値ではこうなっている。ここからは検証できない」と書く（#312）。文書の「できない」を実測の代わりにしない
- ガイド文（CLAUDE.md・docs/handover.md・docs/notes/）と既存のコードが食い違ったら、既存のコードの形に従う（動いているコードを記述に合わせて書き換えない）。
  見つけた食い違いは、同じ指示で直せる記述（docs のみ）は成果物と別のコミットで直し、残りは issue へ移すか、判断待ちにして `## 報告` の「判断が必要なこと」に列挙する（完了なら「なし（#NNN に移した）」。docs/logs/_template.md）。指示文の前提との食い違いは「Chat-Ref」節のとおり止まる
- check-runsの成功だけで「本番反映を確認した」と報告しない（確認できる範囲は docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）
- 修正の検証は、先に「修正前のコードでも通らないか」を確かめる（#310）。実データに依存する検証は、実施時点で前提を確かめる
- コード・生成物・ワークフロー・配信設定を変えた指示では、最終報告の前に新しい文脈のサブエージェントに差分をレビューさせる（往復は2回まで。対象・観点・結果と検証の証跡の書き方は docs/notes/self-review.md）
- 外部ドメインへの依存を増やさない（CSP〈`_headers`〉の許可を足すことになるため）
- 本番へまとめて要求を送るとき（一括取得・HEAD の確かめ・Playwright での巡回）は UA に `mj-internal` を含める（#568）
- `.assetsignore` に開発用ファイルを列挙。公開対象を増やさない。新しいディレクトリ・ファイルは公開してよいか確認し、公開しないものは追加する（#133）。
  最上位に足したら、マージしない指示でも作業ブランチで check-assets を手動実行する（最上位の許可リストで落ちる。マージの指示で初めて落ちた、#734）
- 外部の状態を待つ待機は上限15分（超えたら状態を書き「未確認の項目」に回して進む。自分のコマンドの実行は対象外）。共有の定数・関数を変えるときは参照を洗い出し、
  マージ前に全ページを再生成して差分を確かめる（docs/notes/github-actions.md「ワークフローを手動実行するとき」、docs/notes/static-generation.md「生成スクリプトの構成」）
- ビルド・lint の自動化コマンドはなし（描画・寸法などの見た目はブラウザで確かめる）。テストは`scripts/tests/`（標準ライブラリと requests）を`python3 -m unittest discover -s scripts/tests`、ページの JS の検査は`scripts/tests/js/`（DOM は依存なしの`fake_dom.js`）を`node --test scripts/tests/js/*.test.js`で回す（CI は docs/notes/github-actions.md「ワークフローの一覧」の check-assets.yml と「共通の部品」）。
  `workers/<名前>/test/`は check-assets（`workers/`を変えた作業ブランチのマージ前の手動実行）と毎朝の run-daily が回す（#713）
````


#### docs/notes/chat-side-operations.md「作業ログの読み方」（節の全文）

````markdown
### 作業ログの読み方

- **サンドボックスに `git clone --depth 1 https://github.com/retroeater/mj-logs.git` で取得して読める（読む前に毎回 `git pull`）。**
  最新のガイドは `guide/HISTORY` の最後の行の SHA の `guide/<SHA>/`、使用済みの識別子の一覧は `chat-ids/HISTORY` の最後の行の版。取得できるかはチャットごとに違う
- **平野さんが送るのは指示の完了報告（最終報告2行目の公開ログの URL）だけ**（送らなくてもよい。「開始済み」の後はチャット側が予約で読みに行く: `docs/notes/chat-routines.md`「期日とカレンダー」）。単発の確認でも作業ログに書かせる。
  **新しい会話の始めには送らない**: 取得できたチャットは `logs/`・`chat-ids/`・`guide/HISTORY` の最新を自分で読む（話題の前のログは Chat-Ref 系列〈メモリー等の控え〉か `logs/` の新しい順で探す）
- **取得できないチャットでは `docs/notes/chat-routines.md`「mj-logs を取得できないとき」に従う。ログ・ガイドを読めないまま指示文を書かない**
- **ログは push のたびに数分以内に写る**（`docs/notes/cloud-sessions.md`「作業ログ」、#298）。
  **最終報告が出ているはずなのに `## 報告` が仕上がっていない・404 なら、再開の指示を作る前に、Claude Code の画面の最後に最終報告が出ているかを平野さんに確かめてもらう**（#454）。
  出ていれば写しの漏れ（`## 報告` を貼ってもらう）、出ていなければセッションが止まっている
- **申告をそのまま信じない。** ログ・ブランチ・issue に実行の痕跡があるかを先に確かめる
- **ガイド文書は、ログを読んだその場で必要なもの（マージを伴う指示なら CLAUDE.md「ブランチ運用」）を読む**。
  **ガイドの版（`guide/<SHA>`）が前に読んだ版と違えば、指示文を作る前に `docs/instruction-template.md` を読み直す**
- **ブランチ名は `## 報告` の「ブランチ:」か比較 URL から取り、推測で組み立てない（指示文でも）。** mj-logs に無いログ（写し漏れ）は mj の
  `blob/<作業ブランチ、マージ後は cloudflare>/docs/logs/<Chat-Ref>.md`。開けなければ Code に `git log --all --grep=<Chat-Ref> --oneline` で確かめさせる
- 貼られた `## 報告` は「ログ:」の URL の Chat-Ref で見分け、見分けられなければ読む前に平野さんに確かめる
- **ログは `## 報告` だけで足りる。** 全体を貼ってもらうのは「報告だけでは判断できない」と明示して頼んだときに限る
- ログの「指示」欄の末尾が、送った指示文の末尾と一致しているかを確かめる
````


#### docs/notes/chat-routines.md「指示の種類ごとの確かめ」（足した3行だけ）

節は 36536 bytes あるので、足した3行だけを貼る（位置は「見た目の確かめをプレビューでさせる指示」の行の直後、「レビュー・前の報告の提案を指示に入れるとき」の行の前）。

````markdown
- 位置で見せる変更（重ねる・絶対配置・SVG や画像を足す・行の高さに関わる）の指示と、平野さんの実機だけで起きる不具合の調べの指示: 撮り比べに WebKit（WebKitGTK）の 390px を入れ、「無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す」と書く（Chromium だけで撮り比べ、Safari だけの崩れが本番に出た。入れ方が書かれていないと Code は「入れられない」と止まる。事例は handover-archive-2026.md「2026-12-22 の申送り〈SRV〉」）
- 最上位にファイルを足す指示: マージしない指示でも、作業ブランチで check-assets を手動実行することを手順に入れる（最上位の許可リストで落ちるのが、マージの指示で初めて分かった）
- プレビューで止まる指示: 直した所の画像を作業ブランチの `docs/logs/<Chat-Ref>/` に置かせ（置き場所と読み方は docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、チャット側が先に見てから、平野さんには実機でしか分からない所だけを頼む。続きの指示（マージ・取り下げ）の手順に、そのフォルダを消すことを入れる（開発中の画面を長く置かない、2026-12-22 の決定。週次の `cleanup-logs.yml` が消すのは cloudflare の完了から7日たったログだけで、判断待ちや未マージのブランチの画像は残る）。人の名前と属性（誕生日の印など）が並ぶ画像は置かせない（CLAUDE.md「作業ログ」）
````


#### docs/notes/chat-routines.md「期日とカレンダー」（節の全文）

````markdown
## 期日とカレンダー

- **issue に期日を書かせたら・平野さんに日付つきの手作業を頼むときは、同時に（その返信の中で）カレンダー「ryoei.pro」に予定を作る**（頼んだ後に作ると抜ける）。件名は「【R#番号】…」、説明の冒頭に issue のリンク、色は指定しない。
  番号の無い予定も同じ。個人の予定表には書かない（コネクタは ryoei.pro だけを共有した別アカウント）
- **平野さんの決定を予定の説明に書いたときは、その決定を docs/decisions に記録する指示を同じ日のうちに出す**（次の指示の「決定」に入れてよい。カレンダーは Code から読めず、決定がそこにだけあると Code は未決と判定する。事例は handover-archive-2026.md の 2026-12-05 の申送り〈WKP〉の節）
- **期日を過ぎた繰り返しの予定は、その回を済むまで翌日へ繰り越す**（別の予定は作らない）。繰越しは開いた時にまとめてよい
- **予定が済んだら、消さずに件名の冒頭に【済】を付けてグラファイトにし、通知（リマインダー）が残っていればオフにする。** 説明欄の残課題は行き先の予定へ移す（issue を閉じると、閉じた日までの【R#番号】の予定は自動で【済】になり、説明が issue のコメントに写る。#496）
- **予定を【済】にする前・済んだかを答える前に、予定の説明の項目を1行ずつログの「未確認の項目」と突き合わせ、確かめた跡の無い項目は行き先の予定へ移す**（突き合わせる前に「完了」と答えた例: 2026-11-11 の予定の「現女流桜花は？」の from・to）
- **予約・朝一の確認の予定は、待つ対象（ジョブ・期限）が済む可能な限り早い時刻に置く。待つ対象が無いものは 6:00 JST**（例: 週次の運行〈月曜 03:00〉の結果を見る予約は 03:30。2026-11-16 の 6:00 の決定を 2026-12-01 に広げた、平野さんの決定。朝起きてすぐにその日のタスクを把握するため）
- **動きを変える指示では、通知先の常設 issue（種類: 常設）の本文も文書更新の対象に入れる**
- **時機を待つものは、すべてそのチャットに届く予約（send_later）を入れる**（指示文の「貼る時機」・後での確認・後で伺う問い。数分後でも数週間後でも同じ。例: 12/1 10:00 以降に貼る CHAT-1201-SEO-26 を 11/14 に予約した）。
  返答に予約の時刻を書く。届いたら**ほかの作業より先に、最新のガイド（`guide/HISTORY` の最後の行の版の chat-side-operations.md とこの文書）とメモリーの preferences と、その予約に対応するカレンダーの予定の説明を読み直し**（予約を入れた後に決まりが変わっている。予定の説明には、予約を入れた後にほかのチャットが項目を足していることがある〈2026-12-01、月次の回でパンくずリストの確認を見落とした〉。日をまたいで再開した会話も同じ）、mj-logs・REST などで状態を確かめてから、平野さんに何を貼る・何を見るかを伝え、結果に合わせて次の指示文まで用意する（平野さんに時機を覚えておいてもらわないため。ワークフローの定期実行〈docs/notes/glossary.md〉とは別物）。
  **予約の文面は、1行目に「最初に、最新のガイド（chat-side-operations.md・chat-routines.md）・メモリーの preferences・対応するカレンダーの予定の説明を読み直す」と書いてから、確かめること・伝えることを書く**（届いたチャットが実際に読むのは文面で、文面の手順から始めて読み直しを飛ばした。2026-12-01、SEO 系列）。
  **予約の文面は後から直せないことがある**（平野さんの PC で動く設定の予約は、文面の変更に PC 側の承認が要る。名前と時刻は直せる。2026-12-15、#376・#758 を #769 に移した後、2件の予約の文面に古い issue の番号が残った）。issue の番号など後で変わりうる値は文面に書かず、対応するカレンダーの予定の説明に書く。
  **時機を待つ指示文は前もって作らず、予約が届いたときに最新の雛形で作る。** 引継ぎ文には、まだ貼られていない指示を「発行済み」と書かず、作り直す前提で目的・決定・前提の要点を書く（前もって作った指示文が12/1 にどこにも無く、作り直した）
- **平野さんが指示を「開始済み」と伝えたら、最終報告の URL を待たずに予約を入れ、届いたらチャット側が mj-logs の `logs/<Chat-Ref>.md` を読む**（2026-12-22 の決定。平野さんに URL を毎回送らせないため）。最初の予約は20分後。`## 報告` が仕上がっていれば読んで次へ進み、無ければ20分後にもう一度入れる（3回〈約1時間〉で仕上がらなければ、`docs/notes/chat-side-operations.md`「作業ログの読み方」のとおり平野さんに Code の画面を確かめてもらう）。平野さんが URL を送ったら、予約より先にそれを読み、残りの予約は取り消す
- **翌日以降の確認は、カレンダーにも予定を作り、説明に予約の日時を書く**（期日の正はカレンダー。片方だけで抜けたり重なったりしないように）。当日中の確認はカレンダーに作らなくてよい
- **予約に加えてカレンダーでも扱うもの**: 平野さんの手作業、Chrome でしか見られない確認、ほかの系列のチャットが担当する確認（届くのは予約したチャットだけで、文脈が途切れる。担当の系列のチャットに予約を入れるか、カレンダーに書く）
- **要らなくなった予約は取り消す**（チャット側のツールの delete_trigger）
- **返答の最後の「未完了の指示」の一覧（`docs/notes/chat-side-operations.md`「Claude Code とのやり取り」）の日付つきの行は、カレンダーの予定の件名（【R#番号】…）のまま書く。** その日が来たら、前後の月まで範囲を広げて予定を読んでから答える（予定は移されていることがある。2026-12-08 に chat-side-operations.md から移した）
````


#### docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」（新しい節の全文）

````markdown
## WebKit（Safari 相当）で撮る

Safari（iPhone）だけで崩れる不具合は Chromium の撮り比べでは見えない（例: 絶対配置で高さ % の包みの中の SVG が、WebKit だけ 150px になった。#775）。
Playwright の WebKit はこの環境に無く、`playwright install` は使わない。代わりに Ubuntu の WebKitGTK を apt で**コンテナにだけ**入れる
（リポジトリの依存は足さない。いつ使うかは `.claude/rules/webkit.md`）。

- 入れる: `apt-get update` が要るときは先に流し、`apt-get install -y libwebkit2gtk-4.1-0 gir1.2-webkit2-4.1 python3-gi-cairo xvfb`（2026-12-22 は WebKitGTK 2.52.6）
- 動かす: `Xvfb :99 -screen 0 1280x1024x24 &` の後、`DISPLAY=:99 /usr/bin/python3.12 wk390.py <URL> <probe.js> <out.png> [dark] [幅]`。
  使う python は apt の `python3-gi` が入っている `/usr/bin/python3.12`（`python3` は別の版で `gi` を読めない）。終わったら自分で起こした Xvfb だけを止める
- 下の `wk390.py` は scratchpad に写して使う。WebView だけの窓を幅 390px（既定）で開き、読み込みの5秒後に probe の JS（`return` で値を返す本体）の結果を出し、見えている範囲を PNG にする。
  `dark` を付けると `prefers-color-scheme: dark` になる。UA に `mj-internal` を足す
- WebDriver（`webkit2gtk-driver` の WebKitWebDriver と MiniBrowser）は窓が 447px より狭くならず、390px にならない（CHAT-1221-SRV-80 の「390px の窓」は実際は 447px だった）。390px で撮るときは使わない
- CSP（`_headers`）は `<style>` の差し込みを止める。規則を試すときは CSSOM（`document.styleSheets[…].insertRule`）で足す
- 2026-12-22 に、本番の `/pro/?month=12` で marks.css の直し（`position: absolute; inset: 0`）を insertRule で打ち消すと、ケーキの SVG の高さが 16px から 150px になり、不具合を再現できた（CHAT-1222-SRV-86）

```python
````


#### docs/notes/handover-archive-2026.md「2026-12-22 の申送り〈SRV〉」（新しい節の全文）

````markdown
## 2026-12-22 の申送り〈SRV〉

- 写真に重ねる印（ケーキ）を Chromium だけで撮り比べてマージし、iPhone の Safari だけで絵が1つ下の行へずれる不具合が本番に出た（CHAT-1220-SRV-78 の後。絶対配置で高さ % の包みの中の SVG を、WebKit は 150px にした。#775）。調べの指示（CHAT-1221-SRV-79）では WebKit の無い環境の Code が「入れられない」と止まり、次の指示（CHAT-1221-SRV-80）で apt の WebKitGTK を入れて再現し、直した（続きの指示が3本増えた）
- 最上位に足した `favicon.svg` を、マージしない指示（CHAT-1219-SRV-71・74）では check-assets を流さず、マージの指示（CHAT-1221-SRV-82）で最上位の許可リストに無いと落ちて止まった（CHAT-1222-SRV-83 を足した）
- CHAT-1221-SRV-80 のログの「390px の窓」は、WebDriver の MiniBrowser の窓が 447px より狭くならないため、実際は 447px だった（CHAT-1222-SRV-86 で分かった。不具合の再現と直しの確かめの結論は変わらない）
- 規則は .claude/rules/webkit.md、CLAUDE.md「判断・作業の原則」の `.assetsignore` の行、docs/notes/chat-routines.md「指示の種類ごとの確かめ」の3行と「期日とカレンダー」の1行。手順は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」（CHAT-1222-SRV-86）
````


#### docs/decisions/operations.md「2026-12-22（CHAT-1222-SRV-86、#734）」（新しい節の全文）

````markdown
## 2026-12-22（CHAT-1222-SRV-86、#734）

SRV のチャット（2026-12-18〜22、CHAT-1218-SRV-65〜CHAT-1222-SRV-85）の振り返りとレビュー（同じチャットの Fable 5.2 による読み直し）の申送り。

- 決定（平野さん）:
  - Safari の確かめ: 段1（Code のセッションに WebKitGTK を入れて撮る。CHAT-1221-SRV-80 の方法）を導入し、全セッションに周知する。段2（Actions の Linux で Playwright の WebKit）・段3（Actions の macOS で Safari）は案として保留し、段1で見つからない問題が起きたときに再検討する。段2・3の調べも今はしない
  - 平野さんの手作業の自動化の1つ目を採る: 平野さんが「開始済み」と伝えた後は、チャット側が時間を置いて mj-logs を自分で読みに行く（最終報告の URL を平野さんが送らなくても進む。送ってもよい）
  - 4つ目（プレビューの画像をチャット側が先に見る）: 進めてよい。開発中の画面がいつでも見られる状態は望ましくないので、確かめが済んだら速やかに消す。遅くとも週次のログの片付けで消える形にする
  - Bootstrap への依存を完全に無くす作業の前倒しは docs/decisions/site-review.md の同じ日付の節
  - 未決（記録だけ）: 2つ目（伝言をプロジェクトの文書で渡す）と3つ目（属性を足すだけの差分の、ほかの系列への確かめの省き方）は、平野さんがチャット側に問い返していて、まだ決まっていない
- 知見 → 選んだ層 → 理由（チャット側の案。CHAT-1222-SRV-86 の指示の表から写し、追記先は Code が決めた）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| K1: 位置で見せる変更を Chromium だけで撮り比べ、WebKit だけの不具合が本番に出た（SRV-78） | 推論的センサー: `.claude/rules/webkit.md`（style.css・assets の CSS・marks.js を開くと読み込まれる）＋手順: docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」 | CI で WebKit・Safari（計算的センサー）は保留の決定。触るファイルで読み込まれる規則にすれば、当たる変更でだけ効く |
| K2: WebKit の無い環境の Code が「入れられない」と止まった（SRV-79） | K1 と同じ規則に「無ければ入れる」＋ガイド文: docs/notes/chat-routines.md「指示の種類ごとの確かめ」の1行 | 入れてよい道具と入れ方を docs に書けば止まらない。チャット側の指示の書き方は機械で確かめられない |
| K3: 最上位に足したファイルで、マージの指示で初めて check-assets が落ちた（SRV-82） | 推論的センサー: CLAUDE.md「判断・作業の原則」の `.assetsignore` の行の続き＋ガイド文: chat-routines.md の1行 | 「最上位にファイルを足す」は変えるファイルが決まらず、`.claude/rules/` の `paths` で当てられない。新しいファイルを足すときに読む既存の行に足した |
| K4: 平野さんが最終報告の URL を毎回送っていた | ガイド文: chat-routines.md「期日とカレンダー」の1行（予約の上限つき）と、chat-side-operations.md「作業ログの読み方」の既存の行の括弧書き | チャット側の動きで、リポジトリの仕組みでは確かめられない。既存の「送るのは URL だけ」の行と食い違わないよう、同じ行に参照を足した |
| K5: プレビューの見た目を、平野さんが毎回すべて開いて確かめていた | ガイド文: chat-routines.md「指示の種類ごとの確かめ」の1行 | 置き場所（docs/logs/<Chat-Ref>/）と週次の片付け（cleanup-logs.yml）は既にある。片付けが消すのは完了から7日たったログだけなので、続きの指示で消すことを規則に入れた |

- 振り返りの記録（チャット側の振り返りから。平野さんが1件ずつ承認したものではない）:
  - 事実: CHAT-1218-SRV-65〜CHAT-1222-SRV-85 で、ケーキと輪（#775、閉じた）・画像3点の置き換え・サイトのアイコン・404 の「もしかして」と入口4つが本番に入った。#754 は閉じた。#734 は開いたまま
  - 往復が増えた所: SRV-78 の後に Safari だけの不具合が本番に出て SRV-79〜81 の3本を足した。SRV-82 が check-assets で止まり SRV-83 を足した。SRV-65 の指示に日数の数え誤り（4日分と書いたが5日分）があった
  - 前回の約束（2026-12-09〈CHAT-1209-SRV-14〉の節の (a)〜(d)）: (d)「選択肢を出す前に、その案が実物の仕組みで成り立つかを確かめる」を1件守れなかった（アイコンの案で check-assets の許可リストを確かめなかった）。(a)(c) は守れた。(b) は当たる場面が無かった
  - Code が手順の確かめで見つけたこと: CHAT-1221-SRV-80 の WebDriver（MiniBrowser）の「390px の窓」は、窓が 447px より狭くならず実際は 447px だった。WebView だけの窓を python（apt の `gir1.2-webkit2-4.1`）で開く形に替え、390px で撮れた（明・暗）。結論（不具合の再現と直し）は変わらない
  - 事例は docs/notes/handover-archive-2026.md「2026-12-22 の申送り〈SRV〉」
- 次に SRV を継ぐチャットの振り返りで確かめる約束（今までの約束は置き換えず、次を足す。指示文の記号 (a)〜(d) は 2026-12-09 の SRV の節で使われているので、operations.md で使われていない次の空きの (cm)〜(cp) にした）:
  - (cm) 位置で見せる変更の指示に、WebKit の撮り比べを入れたか
  - (cn) 最上位にファイルを足す指示で、マージの前に check-assets を流させたか
  - (co) 「開始済み」の後に、チャット側が自分でログを読みに行ったか
  - (cp) プレビューで止まる指示で、チャット側が先に画像を見たか
- 作業中の回答: なし
````


#### docs/decisions/site-review.md（変えた行と新しい節の全文）

````markdown
- 決定（平野さん、2026-12-11。チャット側の控えから写した）: Bootstrap への依存は完全に無くす（案A）。TOP の古いナビの片付けの後、段4の最後に（2026-12-22 に「次の SRV の最初の作業」へ前倒し。下の CHAT-1222-SRV-86 の節）`--bs-*` を `--mj-*` に替え、Reboot から写した規則を自前の基本の規則に書き直し、クレジットの行と MIT の表示を消す。TOP の片付けだけで止める案B・今のままの案C は採らない。段4の最後の時点で、上の「2026-12-10（CHAT-1210-SRV-24）」の「このサイトについて」のクレジットの Bootstrap の行は残す、を置き換える

## 2026-12-22（CHAT-1222-SRV-86）

- 決定（平野さん）: Bootstrap への依存を完全に無くす作業（2026-12-11 の決定の案A。クレジットの行と MIT の表示を消すまで）を、段4の最後から、次の SRV の最初の作業に前倒しする。最初は調べの指示（残りの数と、TOP の古いナビの片付け②が済んだか）から始める。2026-12-11 の決定（上の 2026-12-18〈CHAT-1218-SRV-65〉の節）の「段4の最後に」を置き換える
- 作業中の回答: なし
````


## 報告

- 状態: 判断待ち / 続き: CHAT-1222-SRV-88
- ブランチ: work/1222-srv-handover
- ログ: https://github.com/retroeater/mj/blob/work/1222-srv-handover/docs/logs/CHAT-1222-SRV-86.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1222-srv-handover
- 確認用URL: なし（docs と `.claude/rules/` だけの変更）
- マージ: 未（指示の「マージ: 判断待ちで止まる」のとおり）
- issue: #734（着手のコメントのみ。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - マージしてよいか（変えた後の本文は経過の「変えた後の本文（手順3）」。docs と `.claude/rules/` だけ）
  - K5 の片付けの形: 週次の `cleanup-logs.yml` が消すのは、cloudflare の上で完了から7日たったログのフォルダだけで、判断待ちのログ・未マージのブランチの画像は残る（mj は private なので、見られるのはリポジトリに入れる人だけ）。決定の「遅くとも週次の片付けで消える」をそのままは満たさないので、規則は「続きの指示（マージ・取り下げ）の手順でフォルダを消す」を主にし、週次の片付けは保険にした。この形でよいか（判断待ちのまま残る画像も週次で消すには、cleanup_logs.py の変更が要る。この指示の範囲外）
  - K4 の予約の上限は Code の案（20分後、20分おきに3回、約1時間で仕上がらなければ平野さんに Code の画面を確かめてもらう）。この数でよいか
  - CHAT-1221-SRV-80 のログの「390px の窓」は実際は 447px だった。SRV-80 のログは直さず、archive と operations.md の今回の節に事実として書いた。この扱いでよいか
- 未確認の項目:
  - WebKitGTK（Linux）と iPhone の Safari の違い（フォント・スクロールバーなど）は確かめていない。段1の手順で見つからない問題が出たら、決定のとおり段2・3を再検討する
  - 新しいコンテナで `apt-get update` から入れ直したときの所要時間（このコンテナには入っていて、`--reinstall` で取得と入れ直しだけを確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1d61e55d）: https://github.com/retroeater/mj-logs/tree/main/guide/1d61e55d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d61e55d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
