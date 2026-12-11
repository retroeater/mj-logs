# CHAT-1211-SRV-34

- 着手日時: 2026-12-11
- 対象issue: #734（新しい issue を起こす）
- ブランチ: work/1211-srv
- 着手時HEAD: d18ed48569（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：SRV-31〜33 への答えを記録し、防ぐ案 P2・P6 をガイド文書に足し、直せない粗さの代替を検討する issue を起こす
Chat-Ref: CHAT-1211-SRV-34
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。

## 目的

CHAT-1211-SRV-31・32・33 の「判断が必要なこと」に平野さんがすべて答えたので、答えを記録して3つのログを完了にする。防ぐ案のうち文書で入れるもの（P2・P6）をガイド文書に足す。直しようのない画像の粗さについて、代替を検討する issue を起こす。コード・ページは変えない（P1・P3 と候補の見た目の直しは別の指示で行う）。

### 決定（2026-12-11、平野さん）

CHAT-1211-SRV-31 への答え（番号は SRV-31 の報告の「判断が必要なこと」の順）:
1. 直す順: 案A（候補の見た目 → live/ の 0件と重さ → 動画の一覧の `srcset` → X の写真の `srcset` → 残り）
2. 候補の見た目を誰が直すか: 案A（SRV が `style.css` で直す）
3. LVP への伝言: 案A（4点を伝える。チャット側が伝言済み。「押せない」の件はその後 LVP の確かめで不具合ではなかったと分かった）
4. 動画の一覧の画像: 案A（`srcset`〈mq 320w・sd 640w・maxres 1280w〉。WebP は A の後に足せる）。段4で SRV が直す
5. PRP・TOP への伝言（X `_80x80` を 40px に出す所）: 案A（`srcset` で 2x に `_200x200`、1x が読めないときの処理つき。急がない）
6. TRP への伝言（title/ の大会ページの hqdefault）: 案A（段4で動画の一覧を直した後に、同じ直し方を伝える）
7. 直せない粗さ（最強戦の卓の写真〈元 110px〉・title/ の入口の写真〈元 298px〉・動画のヒーロー〈maxres を縦長に切り抜く〉）: 案A（このままにして記録を残す）。あわせて、それぞれ代替がないかを後で平野さんが検討するので、issue を起こす
8. Esc と ↑↓ の動きを揃えるか: SRV-32 の判断9 と同じ件として扱った（案A、#752）

CHAT-1211-SRV-32 への答え（番号は SRV-32 の報告の「判断が必要なこと」の順）:
1. 候補の見た目の CSS: 案A（(b)1〜4 を SRV が1本の指示で直し、5 は撮って確かめる。目標は「候補の枠・絞り込みの行・結果のカード」の3つが見分けられること）
2. LVP への伝言: 案A（(b)7・14・19 の直し方の案と原因を足す。(b)24 と見立て (a)(d)(e) は下の3のとおり外す）
3. iPhone の実機の切り分け: 外す。前提が違っていた（LVP の確かめ、2026-12-11 13:52: 平野さんが押したのは候補の行ではなく、検索欄の下の絞り込みの行だった。「押せない」不具合の報告は無い）。見立て (a) は #752 の確かめの観点にとどめる
4. title/: 案A（TRP に伝言し、(b)16〈絞り込みを見ない〉を先に）
5. pro/: 案B（(b)21・15 の両方を PRO に伝言）
6. 最強戦: 案B（(b)8・32 を最強戦の系列に伝言。(b)4 は1の SRV の直しに含む、(b)26 は #752）
7. 動画の一覧と log/: 案B（伝言する）
8. ナビの AI 検索と houou 系（(b)13・25・29・32）: 3 が外れたので待たず、#752 の中で扱う
9. 写した差（(b)30・31・33）: 案A（#752 の中で消す。系列ごとには直さない）
10. 防ぐ案: 案A（P1・P2・P3 を入れる。P4 は基準の数を決めてから。P5 は #752。P6 はチャット側の文書に入れる）

CHAT-1211-SRV-33 への答え: 判断の書き足しは、チャット側の番号の取り違えだった（チャット側が「判断7」と書いたのは実物の判断9）。この指示で SRV-32 のログを上の答えのとおりに直すことで片付ける（案A に当たる）

### 前提（チャット側。平野さんの決定ではない）

- 知見 → 選んだ層 → 理由（docs/decisions/operations.md に、この指示の節として書く）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 入力の部品の確かめが、マウスのクリックと漢字・合成のかなだけで、ひらがな・変換中・指・絞り込みとの組み合わせ・遅い端末を試していなかった（SRV-32 の不具合2・3・5） | ガイド文: docs/instruction-template.md の書き方の箇条に1つ（P2） | 確かめ方は指示ごとにチャット側が書くので、書く場所が雛形の書き方なら毎回目に入る。実機は Code では確かめられないので、平野さんに頼む段取りを書かせる |
| チャット側が、レビューの指摘を「意図どおり」で閉じ、症状（0件の文）を隠す決定を書いて、原因（索引に読みが無い）の側の案を並べなかった（SRV-32 の不具合2） | ガイド文: docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」に1行（P6） | 決定の書き方と選択肢の出し方は、チャット側の文書の受け持ち |

- 足す文の案（実物の書き方に合わせて直してよい）:
  - instruction-template.md: 「入力の部品（検索欄・候補・絞り込み）を作る・変える指示の確かめ方には、ひらがな・変換中・指（touch）・絞り込みとの組み合わせ・遅い端末（CPU を落とした計測）を入れる。iPhone の実機の確かめは Code ではできないので、平野さんに見てもらうページと操作を報告に書かせる」
  - chat-side-operations.md: 「レビューの指摘を『意図どおり』で閉じる決定や、症状を隠す案（文を出さない・件数を隠すなど）を選択肢に出すときは、原因の側を直す案も並べる」
- 新しい issue の本文の案: 題「直しようのない画像の粗さの代替を検討する」。3件（最強戦の卓の選手の写真〈元 110px、SNS ブックの写真〉・title/ の入口の選手の写真〈元 298px〉・動画のヒーロー〈YouTube の maxres を縦長に切り抜いて拡大〉）を、SRV-31 の表の値（元の大きさ・足りる割合）とページの例を添えて書く。代替の案の例（写真の差し替え元・ヒーローの枠の形）は書いてよいが、決めない。「状況:」は「保留」（平野さんが後で検討する）。#734 にコメントでつなぐ
- 3つのログ（SRV-31・32・33）は、続きの指示が無いので、雛形の決まり（#631）のとおり、状態を「完了」に、「判断が必要なこと」を「なし（回答: …）」に直す。回答は上の「決定」の番号ごとの答えを短く書く

## 手順

1. 同じ論点の open issue（入力の部品の確かめ方・決定の選択肢の出し方・画像の粗さの代替）を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先（instruction-template.md の書き方の箇条、chat-side-operations.md「平野さんの判断とマージの許可」）の今の内容を読む。同じ趣旨の記述があれば、止めずに置き換え・拡張してよい（処理を報告に書く）。追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要るときは止まる。
2. 前提の案のとおりに2行を足す。新しい issue を起こし、#734 に番号をコメントする（#734 の本文・状態・ラベルは変えない）。docs/logs/CHAT-1211-SRV-31.md・32.md・33.md の `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: …）」に直す（`## 指示` の欄は変えない）。
3. docs/decisions/site-review.md に `## 2026-12-11（CHAT-1211-SRV-34）` の節で「決定」を、docs/decisions/operations.md に上の表を書く。CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。新しい issue の番号を `## 報告` に書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 同じ論点の open issue がある
- 追記先と矛盾していて、どちらが正か判断が要る
- 範囲（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/logs・docs/decisions と issue）の外を変える必要が出た。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した2行の文面と、新しい issue の番号と題を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-34.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 9576420c）: https://github.com/retroeater/mj-logs/tree/main/guide/9576420c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/9576420c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md
