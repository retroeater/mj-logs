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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 896e36c3）: https://github.com/retroeater/mj-logs/tree/main/guide/896e36c3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
