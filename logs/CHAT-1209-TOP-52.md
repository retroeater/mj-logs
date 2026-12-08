# CHAT-1209-TOP-52

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top
- 着手時HEAD: c9a722b780

## 指示

【Claude作成】Claude Code 向け指示：TOP のチャット（CHAT-1206-TOP-36〜CHAT-1209-TOP-51）の振り返りの申送りを書き残す（#101）
Chat-Ref: CHAT-1209-TOP-52
マージ: 承認済み（チャットで）。条件: (1) 差分（`git diff --name-only origin/cloudflare...HEAD`）が下の「範囲」の文書と docs/logs・docs/decisions だけ (2) `check-assets.yml` の上限・警告域・純増の検知の検査が作業ブランチの上で通る（警告が出たら、足した分と同じ量を docs/notes/ の各文書へ移してから通す）。1つでも満たさなければマージせずに止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。
   CHAT-1209-TOP-51 のログの `## 報告` の「判断が必要なこと」を「なし（回答: 2026-12-09、平野さんが本番の log/ で『ラーメンの店は？』を送り、答え〈件数と新しい投稿5件〉・データの日付・出典のリンクが出ることを画面で確かめた。もう1問は送らない）」に、「未確認の項目」の同じ件を「なし（平野さんが画面で確かめた）」に直す（状態は「完了」のまま）。

## 目的

TOP のチャット（2026-12-06〜12-09、CHAT-1206-TOP-36〜CHAT-1209-TOP-51。AI 検索のカードの写真・トップの面の作り直し・log/ の AI 検索の画面）の振り返りのうち、手順に落とせる知見をチャット側のガイド文に書き残し、振り返りと未記録の決定を docs/decisions に記録する。

### 決定（2026-12-09、平野さん。TOP 系列のチャットで）

- 振り返り（チャット側）と Fable 5.2 のレビューを受けて「申送り」を指示した（中身と層はチャット側の案）
- 規則を足すこの指示を cloudflare へマージしてよい（マージの可否は単独で聞いた。条件は冒頭の「マージ:」の行）
- 2026-12-08: サイトのトップの「はじめての方へ」の入口は右上の「?」のアイコンにするが、60秒のアニメーションを見てから決め直す（入口と「初めての方へ」のページは、それまで作らない）
- 2026-12-08: 60秒程度のアニメーションは、トップの並びが決まってから Fable に切り替えて作る。操作の説明や画面のスクショではなく、SNS にそのまま投稿できるプロダクトピッチ寄りにし、文章の説明は少なく、事実の数字と世界観・何ができるかを伝える（世界観: 成績・SNS・動画・書籍・放送対局・プロフィール・道場ゲストなどが整理されてつながり、推しをあらゆる角度から楽しめ、打つ・観るを行き来できる。この言葉は使わなくてもよい）

### 知見 → 選んだ層 → 理由

| 知見（うまくいかなかったこと） | 選んだ層 | 理由 |
|---|---|---|
| (i) 「直してからマージ」の指示（TOP-42）で、最後の直しのレビューを決めておらず、止まる・要修正・直しで指示が2本増えた（TOP-43・44） | ガイド文（chat-side-operations.md「平野さんの判断とマージの許可」のマージ用の指示文の項） | 指示文の形の問題で、Code の側のテスト・hook では拾えない（CLAUDE.md は自己レビューをすでに課していて、Code はそのとおり止まった）。チャット側が指示を書くときの規則にするしかない |
| (ii) 取得の道具（WebFetch）が返した要約の文を、原文を確かめないまま指示文に「引用」として書き、位置を移す根拠にした（TOP-46、楽天のクレジット） | ガイド文（同「書く前に実物で確かめる」の既存の項への統合） | チャット側の書き方の問題。指示文は自由な文で、機械では「引用か要約か」を見分けられない |
| (iii) 止まる条件に数の閾値（1年の半分）を書いたが、直前のログ（TOP-41）の表の数字で外した後の数を先に見ておらず、当然に止まって1往復増えた（TOP-45） | ガイド文（同「止まる条件と検証の指定」の既存の項への統合） | 同上。Code は条件のとおり正しく止まっている |

落とさないもの（心得なので書かない）: 指示文の前提の「今の形」を確かめてから書く（既存の「事実は実物で確かめたものだけを断定する」に含まれる）・隣のページと範囲をそろえる。

### 前提（チャット側。平野さんの決定ではない）

- 範囲: docs/notes/chat-side-operations.md・docs/decisions/operations.md・docs/decisions/top.md・docs/logs。規則の重なりを確かめるために CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md を読み、同じ趣旨の記述があれば置き換え・統合する（その文書も範囲に入る）
- 足す規則の文面の案（規則と理由の一句だけ。既存の項に統合し、事例は書かない。事例を残すなら docs/notes/handover-archive-2026.md へ）:
  - (i) 「直しを含むマージの指示（『直してからマージ』）には、その直しのレビューを1回入れ、要修正が出たら直さずに止まる、と最初から書く（最後の直しがレビューを受けないまま止まるのを防ぐ）」
  - (ii) 「取得の道具が返した要約を『引用』と書かない。原文を確かめられないときは要約と明記し、原文の確かめを手順か平野さんへの依頼に入れる」
  - (iii) 「止まる条件に数の閾値を書くときは、直前のログの数字で先に当たりを付け、当たりそうなら指示を出す前に平野さんに聞く」
- docs/decisions/operations.md に、既存の申送りの節（MWG・GDV の節）と同じ形で「TOP のチャット（2026-12-06〜12-09、CHAT-1206-TOP-36〜CHAT-1209-TOP-51）の振り返りの申送り」の節を足す。うまくいかなかったこと（チャット側の振り返り。平野さんが1件ずつ承認したものではない）は上の表の3件と次の2件:
  - (iv) 新しい面を作る指示（TOP-41）で、書籍を在籍者の本だけにする条件を書かず、プレビューの後の直しになった
  - (v) マージの後の本番の確かめ（TOP-51）で、Code はスクリプトの待ち方の誤りで答えの表示を読めず、チャット側は Chrome につながらず、平野さんの画面の確認に頼った
- 同じ節に書く、次の TOP（またはこのチャットを継ぐ系列）の振り返りで確かめる約束: (a) 直しを含むマージの指示に、直しのレビューの段を入れたか (b) 外部の資料を根拠にした指示で、原文と要約を書き分けたか (c) 数の閾値を止まる条件に書く前に、直前のログの数字を見たか (d) マージの承認を、前の答えから推さずに単独で聞いたか（TOP-51 は「仕組みを直してから」の答えのまま出した）
- 楽天のクレジットの案内（https://webservice.rakuten.co.jp/guide/credit ）は、チャット側が 2026-12-09 に取得の道具の保存された写し（2026-10-24 取得）で原文を読み直した: "When using text or an image to give credit you may place them anywhere on your site or app." "However please do not display them in a way that would prevent the user from understanding that the site or app was supported Rakuten Web Services." TOP-46 の指示文の引用は前半と一致する。写しは10月のものなので、今のページでの確かめは平野さんが後日行う（2026-12-09 はページが 503 だった。平野さんの申告）。この事実を docs/decisions/top.md の TOP-46 の節（あれば）に1行足す
- 上の「決定」の 2026-12-08 の2件は、プロジェクトのメモリーにだけあり docs/decisions に無い（チャット側が 2026-12-09 に cloudflare の docs/decisions/top.md を読んでいない。要確認）。無ければ docs/decisions/top.md に足し、あれば重ねない

## 手順

1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#101 に着手中コメント。追記先（chat-side-operations.md の3つの項・docs/decisions/operations.md の末尾・docs/decisions/top.md）の今の内容を読み、chat-side-operations.md の今の大きさと上限・警告域との差を測ってログに書く
2. 上の3つの規則を既存の項に統合して足し（足した文と、置き換え・統合した既存の文をログに書く。足した後の大きさも）、docs/decisions/operations.md に申送りの節を、docs/decisions/top.md に未記録の決定と楽天の原文の件を足す
3. `check-assets.yml` の検査を作業ブランチの上で確かめ、マージの条件を満たせば `git push origin work/1209-top:cloudflare` でマージする（push 直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD`。偽なら取り込み直す。3回まで）。#101 にコメントし、着手中を解除する

## 止まる条件

- 同じ論点の open issue がある、または #101 に他セッションの着手中コメントがある
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- chat-side-operations.md が上限を超える、または警告が出て、同じ量を移しても収まらない（測った値を書いて止まる。上限は上げない）
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが chat-side-operations.md の同じ項を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。docs/decisions の末尾の追記どうしは両方を残して解いてよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章
  - 「指示」欄の末尾は指示文の最後の行と一致した。同じ Chat-Ref のコミットは無かった。
  - CHAT-1209-TOP-51 のログの「判断が必要なこと」と「未確認の項目」を、指示の文面のとおりに直した。状態は「完了」のまま。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無かった。
- 作業ブランチ: work/1209-top はリモートにもローカルにも無かった。`git fetch --prune origin` の後、`git checkout -b work/1209-top origin/cloudflare` で作った（c9a722b780）。

### 1. 確かめ

- 同じ論点の issue を検索した（`gh api search/issues`、`is:issue`。語は「申送り」「振り返り TOP」「直してからマージ」「引用 要約」「閾値 止まる条件」「chat-side-operations」。クローズ済みを含む）。同じ論点（チャット側の申送り・この3つの規則）の issue は無かった。
- #101 に他セッションの着手中は無かった（最後は TOP-51 の解除）。着手中をコメントした。
- 未マージの work/ ブランチで `docs/notes/chat-side-operations.md` を変えているものは無かった。
- 追記先の今の内容
  - chat-side-operations.md「書く前に実物で確かめる」の1つ目の項（事実の断定）
  - 同「平野さんの判断とマージの許可」の「『判断待ち』で止めた報告を確認した返答に、マージ用の指示文を添える」の項
  - 同「止まる条件と検証の指定」の1つ目の項（「差分が N 行ならマージ」）
  - docs/decisions/operations.md の末尾（2026-12-09 の AIC-101 の節。申送りの形は MWG-06・GDV の節）
  - docs/decisions/top.md（TOP-46 の節・TOP-51 の節）
- 同じ趣旨の記述: 3つの規則と同じ趣旨の記述は、chat-side-operations.md・instruction-template.md・chat-routines.md・handover.md・CLAUDE.md・self-review.md・_template.md に無かった。置き換え・統合した既存の文は無く、どれも既存の項の末尾に一句足した。
- 大きさ（足す前、作業ブランチの上）
  - chat-side-operations.md は 22105 bytes。警告域 25600 まで 3495、上限 27648 まで 5543、純増の検知のしきい値 23552 まで 1447
- 決定の記録の有無: 「60秒のアニメーションを作ってから決め直す」は docs/decisions/top.md の TOP-41 の節にあった。
  - 入口を右上の「?」のアイコンにすること、アニメーションの作り方（Fable に切り替える・プロダクトピッチ寄り・世界観）は無かった。
  - 新しい節に2件を足し、TOP-41 の項に入口の形を足したものだと書いた（TOP-41 の行は残した）。

### 2. 足した文

- 「書く前に実物で確かめる」の1つ目の項: 「確かめた場所を正しく書き、見ていない出典を書かない。解釈を事実として書かせない。」の後に、次を足した。
  - 「取得の道具が返した要約を「引用」と書かない（原文を確かめられないときは要約と明記し、原文の確かめを手順か平野さんへの依頼に入れる）。」
- 「平野さんの判断とマージの許可」のマージ用の指示文の項: 「満たさなければチャットで「よい」をもらってから書く。」の次の行に、次を足した。
  - 「直しを含むマージの指示（「直してからマージ」）には、その直しのレビューを1回入れ、要修正が出たら直さずに止まる、と最初から書く（最後の直しがレビューを受けないまま止まるのを防ぐ）。」
- 「止まる条件と検証の指定」の1つ目の項: 「（容量の増減も実測を報告させる）」の後に、次を足した。
  - 「数の閾値を書くときは、直前のログの数字で先に当たりを付け、当たりそうなら指示を出す前に平野さんに聞く」
- 足した後の chat-side-operations.md は 22727 bytes（+622）。純増の検知のしきい値（23552）を超えないので、警告は出ない。docs/notes/ への移し替えはしていない。
- docs/decisions/operations.md: 末尾に「2026-12-09（CHAT-1209-TOP-52）」の申送りの節を足した（MWG・GDV の節と同じ形）。
  - 決定、直したもの、うまくいかなかったこと (i)〜(v)、書かないもの、次の振り返りで確かめる約束 (a)〜(d)
- docs/decisions/top.md
  - TOP-46 の節に、楽天の案内の原文（10月の写し）の件を1行足した
  - 末尾に「2026-12-08〜09（CHAT-1209-TOP-52）」の節を足した。入口の形とアニメーションの決定、申送りの指示、TOP-51 の答えの表示を平野さんが確かめたこと
- コミット: 866df1b9d2（ガイド文）・1dae76ae64（決定）。

### 3. マージの確かめ

- (1) `git diff --name-only origin/cloudflare...HEAD` は次の5件で、範囲の文書と docs/logs・docs/decisions だけ。
  - `docs/notes/chat-side-operations.md`・`docs/decisions/operations.md`・`docs/decisions/top.md`・`docs/logs/CHAT-1209-TOP-51.md`・`docs/logs/CHAT-1209-TOP-52.md`
- (2) `check-assets.yml`（作業ブランチへの push の run 48121992296、1dae76ae64）は success。警告・失敗は無い。
  - CLAUDE.md 21655 / handover.md 22478 / chat-side-operations.md 22727 / instruction-template.md 10737 / rules の合計 3409 bytes
  - 純増の確認は「比較元 397108a37 の 22105 bytes → 22727 bytes（警告は 23552 bytes 超で純増のとき）」で、警告なし
- 全テスト（`python3 -m unittest discover -s scripts/tests`）OK。
- (3) push 直前に再 fetch し、ancestor を確かめた。`git push origin work/1209-top:cloudflare` で c9a722b780..b1fec0b661。
- #101 にマージをコメントし、着手中を解除した。

## 報告

- 状態: 完了
- ブランチ: work/1209-top
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-TOP-52.md
- 比較URL: https://github.com/retroeater/mj/compare/c9a722b780...b1fec0b661
- 確認用URL: なし（文書だけ）
- マージ: 済み（cloudflare b1fec0b661。条件 (1)(2) は満たした。取り込み直しは無し）
- issue: #101（マージをコメントし、着手中を解除。開いたまま）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9683a873）: https://github.com/retroeater/mj-logs/tree/main/guide/9683a873

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9683a873/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/465e5cd5.md
