# CHAT-1208-MAP-08

- 着手日時: 2026-12-08
- 対象issue: なし（MAP のチャットの振り返りの申送り）
- ブランチ: work/1208-map-okuri
- 着手時HEAD: ade225777b

## 指示

【Claude作成】Claude Code 向け指示：MAP のチャットの振り返りの申送り（活用案の対象の数・確かめに使う素材の規則を chat-routines.md に足し、振り返りを記録する）
Chat-Ref: CHAT-1208-MAP-08
マージ: ドキュメントのみ（docs/notes・docs/decisions・ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-map-okuri を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-map-okuri の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-map-okuri を使う（work/1208-map ほか MAP の作業ブランチはマージ済みのため、別の名前にする）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
MAP のチャット（2026-12-07 19:17〜12-08 09:44 JST、CHAT-1207-MAP-01〜CHAT-1208-MAP-07）の振り返りの知見のうち、手順に落とせる2点をチャット側の文書に足し、振り返り（うまくいかなかったこと・前回の約束の結果・次の約束）を docs/decisions に記録する。コード・ワークフローは変えない。

### 決定（2026-12-08、平野さん）
- 振り返りを受けて「申送り」を指示した（中身と層は、下の「前提」のチャット側の案）

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| (1) 外の記事・新しい機能の活用案を10件出したとき、対象のデータの数を見ずに出し、3件の見立てが外れた（案1 は対象0行、案3 は今の仕組みと同じ SKU、案5 は無料の対象外）。入ったのは1件で指示は7本 | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1項目） | 案を出すのはチャット側の会話の中で、Code もテストも通らない。計算的センサー・受け手の手順では拾えない。「案ごとに対象の数を添えるか、未確認と付ける」は、返信を読めば守れたかが分かる |
| (2) マージの条件に、Code が自分で用意できない素材（スマホの共有リンク）での確かめを入れ、素材の取り方を（要確認）のまま出して止まり、指示が1本増えた（MAP-03 → MAP-04） | ガイド文（同じ節に1項目） | 素材が要るかはチャット側が指示を書く時点でしか分からない。受け手は止まることしかできない（実際に止まった）。「指示の前に平野さんからもらって指示文に書く」は、指示文を読めば守れたかが分かる |
| (3) docs/decisions の行末の印に、README の例に無い「→ 見送り:」を使った（CHAT-1208-MAP-06 の報告の「判断が必要なこと」） | ガイド文（docs/decisions/README.md の書き方の行に語を1つ足す） | 「→ 置き換え」「→ 取り下げ」「→ 済」と同じ並びの語で、例に足せば次から迷わない。検査で拾う量ではない |

- 足す文の案（実物の節の書き方に合わせて直してよい。規則と理由の一句だけにし、事例は archive に書く）
  - (1): 「外の記事・新しい機能の活用案を出すとき: 案ごとに、対象のデータの数（何件に効くか）を実物（本番のデータ・docs・ログ）で数えて添える。数えていない案には「対象の数は未確認」と付ける（docs の記述だけを根拠にしない。数えずに出すと、採否の後で対象が0件と分かり、調べの指示が増える）」
  - (2): 「マージの条件・止まる条件に、Code が自分で用意できない素材（スマホの共有リンク・平野さんの画面でしか取れない値など）での確かめを入れるとき: 指示を書く前に平野さんから素材をもらい、指示文の「決定」か「前提」に書く（（要確認）のまま出すと、受け手は素材が無い時点で止まるしかなく、続きの指示が1本増える）」
  - (3): README の「→ 置き換え」「→ 取り下げ」の行に「→ 見送り: …」（採否を後で判断するとした決定を、採らないと決めたとき）を足す
- 事例の置き場所: docs/notes/handover-archive-2026.md に、ほかの申送りの事例の節と同じ形で節を足す（題の案「chat-routines.md の活用案の対象の数・確かめに使う素材の事例（2026-12-08 の申送り〈MAP〉、CHAT-1208-MAP-08）」）
- 振り返りの記録（docs/decisions/operations.md の見出し `## 2026-12-08（CHAT-1208-MAP-08）` に、直近の申送りの節〈CHAT-1208-WKP-41 など〉と同じ形で書く。下は平野さんが1件ずつ承認したものではなく、チャット側の振り返り）
  - うまくいかなかったこと
    - (i) 上の知見 (1)。案1 は docs/notes/log-page.md の「旧共有リンクは【2】に残る分だけ」をそのまま信じた（実物は0行。記述は CHAT-1208-MAP-03 で直した）
    - (ii) 上の知見 (2)
    - (iii) 数を記憶から書いた: Resolution の呼び出しを平野さんへの返信で「7リクエスト」と書き、ログでは6だった（次の返信で訂正）
    - (iv) 「決定（平野さん）」の欄に、平野さんが明示していないことを3か所書いた: MAP-02 の「チャット側は鍵の編集の画面の写真で…見た」、MAP-04 の「マージの条件…は…のまま（変えない）」、MAP-06 の「公式の見本…を見たうえで決めた」
    - (v) 平野さんの手作業の手順に、直接のリンクを1つ付けられなかった（Credentials のページの URL を公式の文書で確かめられず、#723 の本文のリンクに頼った。その旨は伝えた）
  - 前回の約束（CHAT-1207-AIC-86 の節の、どの系列にも当たるもの）の MAP での結果
    - (bd) マージの可否の単独の問い: 守れた（MAP-03 は単独の問いで承認を受けた。MAP-04 は同じ条件として聞き直さずに使い、その旨を「マージ:」の行と「決定」に書いた）。「決定」の欄にチャット側の判断を書かないこと: 守れなかった（上の (iv)）
    - (ba) 一問ずつ聞く: おおむね守れた（依頼と問いを同じ返信に並べた回が2回）
    - (bb) 記憶の事実を断定しない: 守れなかった（上の (iii)）
  - 次の MAP（またはこのチャットを継ぐ系列）の振り返りで確かめる約束: (a) 活用案に対象の数を添えたか、未確認と付けたか (b) Code が用意できない素材での確かめを入れる前に、平野さんから素材をもらったか (c) 「決定」の欄に、チャット側が確かめた事実・平野さんが明示していないことを書かなかったか
  - 事実として残る点: 入ったのは `convert-x-posts.yml` の mode resolve だけ（#723）。#725 は見送り。案8 は AIC の系列（#726、CHAT-1208-AIC-87 の節）。チャット側のメモリーの控えは 2026-12-08 に縮めた（決定の正は docs/decisions）
- chat-routines.md・README.md は容量の上限のある4文書（CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md）ではない見込み（要確認）。足す前後のサイズを測ってログに書く

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。検索語「活用案」「対象の数」「素材」「見送り」「#492」）、あれば止まって報告する。docs/notes/handover-archive-2026.md の「〜から外した記述」の節に、足そうとしている行と同じ趣旨の、前に意図して外した行が無いかを確かめる（あれば足さずに報告する）
2. 追記先（docs/notes/chat-routines.md「指示の種類ごとの確かめ」、docs/decisions/README.md の書き方の行）の今の内容を読み、足す前のサイズを測ってから、上の (1)(2)(3) を足す。同じ趣旨の記述があるだけなら、足さずに既存の記述を置き換え・拡張する（処理を報告に書く）。事例を archive に書く
3. docs/decisions/operations.md に振り返りの記録を書く（「決定」と、チャット側の振り返りを分ける）。足した後のサイズをログに書く

## 止まる条件
- 同じ論点の open issue がある、他セッションの着手中コメントがある
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止まらない）
- 範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/。この指示で変えるのは docs/notes/chat-routines.md・docs/notes/handover-archive-2026.md・docs/decisions/README.md・docs/decisions/operations.md・docs/logs/ の見込みで、範囲の内のほかの文書に同じ規則の重なり・食い違いがあれば直してよい（処理を報告に書く）。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが上の文書の同じ節を変えている、または取り込みで衝突する（両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる〈docs/notes/branch-operations.md が解き方を決めている衝突は除く〉）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MAP-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確かめ・手順1

- 0: このログの `## 指示` 欄の末尾は、指示文の最後の行と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない。同じ Chat-Ref のコミットは無い
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも work/1208-map-okuri は無かったので `git checkout -b work/1208-map-okuri origin/cloudflare`（ade225777b）
- issue の検索（REST の search/issues、`is:issue`、open・closed）: 「活用案」「対象の数」「素材」「見送り」「#492」で出た issue に、チャット側の活用案の対象の数・確かめに使う素材・decisions の印を論点にするものは無い（#492〈ガイド文書の事後処理〉は上位の論点で、同じ論点ではない）。止まる条件に当たらない
- docs/notes/handover-archive-2026.md の「〜から外した記述」の節（2026-09-28〜2026-12-08 の11節）に、足す3つと同じ趣旨の、前に意図して外した行は無い。近い記述は「2026-11-13 の申送り（SEO）」の事例の「件数を当てはめない案」（規則は chat-routines.md の「枠・上限・優先順位を決める案」）で、外した行ではない
- 未マージの work/ ブランチで、変える4文書を変えているのは work/1208-gdv-rules（docs/decisions/operations.md の末尾に `## 2026-12-08（CHAT-1208-GDV-05）` を足す）だけ。同じ節ではない

### 手順2・3: 足したもの

- 追記先が上限のある4文書でないこと: `check-assets.yml` が大きさを見るのは CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md（「会話開始時に必ず読まれる4つ」の段）。chat-routines.md・docs/decisions/README.md は対象外（前提の見込みどおり）
- docs/notes/chat-routines.md「指示の種類ごとの確かめ」:
  - (1) を「枠・上限・優先順位を決める案」の次に足した（件数を当てはめる近い項目と並べた）。同じ趣旨の既存の項目は無い（「枠・上限・優先順位を決める案」は平野さんに出す枠の案に件数を当てはめる項目で、活用案の対象の数とは場面が違う）ので、置き換えず新しい項目にした。案の文の「実物（本番のデータ・docs・ログ）」は、同じ文の「docs の記述だけを根拠にしない」と合わないので「実物（本番のデータ・シート・ログ）」にした。事例への参照を足した
  - (2) を「マージ・クローズの指示」の次に足した（文は案のまま。事例への参照「事例は同じ節」を足した）
- docs/decisions/README.md の書き方の行: 「→ 取り下げ: …」の後に「（採否を後で判断するとした決定を、採らないと決めたときは「→ 見送り: …」）」を足した
- docs/notes/handover-archive-2026.md: 直近の申送りの事例の節（CHAT-1208-WKP-41）の後に、題の案どおりの節を足した（活用案の対象の数・確かめに使う素材・決定の印の3件）
- 範囲の内のほかの文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md）を「素材」「活用案」「→ 見送り」「→ 取り下げ」で検索し、同じ規則の重なり・食い違いは無かった
- docs/decisions/operations.md に `## 2026-12-08（CHAT-1208-MAP-08）` を、直近の申送りの節（CHAT-1208-WKP-40・41）と同じ形（決定・直したもの・事例・うまくいかなかったこと・前回の約束の結果・次の約束・作業中の回答）で足した。前回の約束の記号 (bd)(ba)(bb) は CHAT-1207-AIC-86 の節にあることを確かめた

| ファイル | 足す前（bytes） | 足した後（bytes） | 増減 |
|---|---|---|---|
| docs/notes/chat-routines.md | 36,279 | 37,254 | +975 |
| docs/decisions/README.md | 6,472 | 6,583 | +111 |
| docs/notes/handover-archive-2026.md | 164,222 | 165,936 | +1,714 |
| docs/decisions/operations.md | 490,512 | 494,640 | +4,128 |

## 報告

- 状態: 完了
- ブランチ: work/1208-map-okuri
- ログ: https://github.com/retroeater/mj/blob/work/1208-map-okuri/docs/logs/CHAT-1208-MAP-08.md
- 比較URL: https://github.com/retroeater/mj/compare/ade225777b...090f6f0c22
- 確認用URL: なし（ページは変えていない）
- マージ: 済（`ade225777b..090f6f0c22`。ドキュメントのみ〈docs/notes・docs/decisions・docs/logs〉の変更。push の直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が通った。最終ログは docs/logs のみの追いの push で入れる）
- issue: なし
- 判断が必要なこと: なし（足す文の (1) の「実物（本番のデータ・docs・ログ）」を、同じ文の「docs の記述だけを根拠にしない」と合わせて「実物（本番のデータ・シート・ログ）」にした。ほかは案のまま。経過の「手順2・3: 足したもの」）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3a50530f）: https://github.com/retroeater/mj-logs/tree/main/guide/3a50530f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3a50530f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md
