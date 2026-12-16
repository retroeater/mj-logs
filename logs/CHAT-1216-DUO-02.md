# CHAT-1216-DUO-02

- 着手日時: 2026-12-16 09:29 JST
- 対象issue: なし（#492 は参照）
- ブランチ: work/1216-duo（CHAT-1216-DUO-01 の後、cloudflare へ fast-forward）
- 着手時HEAD: 7b4dc7c407

## 指示

【Claude作成】Claude Code 向け指示：申送りの2本目。chat-side-operations.md「場面ごとに読む文書」の表に「平野さんに改善案・活用案を出す」場面を足し、chat-routines.md の活用案の行に重なりの確かめを足す（判断待ちで止まる）
Chat-Ref: CHAT-1216-DUO-02
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1216-DUO-01 はマージ済み。チャット側がログの「## 報告」で確かめた）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1216-duo を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-duo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1216-duo を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「Duolingo の知見からの改善案」のチャットの振り返りの申送り（2本目）。改善案・活用案を平野さんに出すときの決まり（対象の数を実物で数えて添える）が、指示文を作らない相談のチャットから引けなかった。チャット側が場面から文書を引く表に場面を足して、引けるようにする。ガイド文書の規則を足す指示なので、マージせず判断待ちで止まり、チャット側が差分を平野さんに見せてからマージの指示を別に出す。

### 決定（2026-12-16、平野さん）
- docs/notes/chat-side-operations.md の「場面ごとに読む文書」の表に、場面「記事・外の事例から改善案・活用案を平野さんに出す」を足す。読む文書は docs/notes/chat-routines.md の該当の行と docs/decisions の検索（案A。足さずに「次の振り返りで確かめる約束」だけにする案B は採らない）
- ガイド文書の規則を足す指示なので、判断待ちで止め、差分を見てからマージする（チャット側の説明に対して案A を選んだ）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 表に新しい行は作らず、docs/notes/chat-routines.md「指示の種類ごとの確かめ」を指す既存の行（場面が「最初の指示・マージ・クローズ・…・長い待機」の行）の場面の並びに「平野さんに改善案・活用案を出す（指示文を作らない相談を含む）」を足す形が最小と考えた。実物に合わせて、別の行にしたほうが引きやすければ変えてよい（選んだ形と理由を報告に書く）
- チャット側の判断: docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「外の記事・新しい機能の活用案を平野さんに出すとき」の行は、消さずに次を足す。(a) 対象を「外の記事・新しい機能の活用案」から「改善案・活用案」に広げ、指示文を作らない相談でも当たると分かるようにする (b) 案ごとに、既にある機能・作業・却下済みの決定との重なりを docs/decisions と docs/notes の主題の語の検索で確かめて添える（docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の「選択肢を出す前に docs/decisions/ の分野のファイルを読み、主題の語で docs/decisions 全体も検索」と同じ趣旨。重ねて書かず、参照でよい）。文面は実物に合わせて整えてよい。規則と理由の一句だけにし、事例は docs/notes/handover-archive-2026.md へ書く
- 事例（archive に書く分。2026-12-15〜16 のチャット）: 20案を出したとき、対象の数を付けず、既にある機能・却下済みの決定との重なりも確かめなかった。採用の後で「PWA 化は却下済み」と分かった案が1つ、既にある機能・作業と重なって不採用・取り下げになった案が5つあった（docs/decisions/operations.md の `## 2026-12-16（CHAT-1216-DUO-01）` の節の (i)〜(iii)）
- 2026-12-16 08:50 ごろ、mj の cloudflare（7b4dc7c407）で確かめた事実:
  - docs/notes/chat-side-operations.md は 23,458 バイト。`.github/workflows/check-assets.yml` の検査は警告域 25,600・上限 27,648、純増の検知のしきい値（`FLOOR`）は 23,552
  - 足すと 23,552 を超えて純増になり、純増の検知が警告する見込み。chat-side-operations.md の冒頭の決まり（純増の検知が警告したら、足した分と同じ量を docs/notes/ の各文書へ移す、#492）に当たる
  - docs/notes/chat-routines.md は 47,362 バイト（上限の検査の対象ではない、とチャット側は読んだ。要確認）
  - docs/notes/handover-archive-2026.md に「chat-routines.md の活用案の対象の数・確かめに使う素材の事例（2026-12-08 の申送り〈MAP〉、CHAT-1208-MAP-08）」の節がある
  - docs/notes/handover-archive-2026.md の「外した記録」で、「場面ごとに読む文書」の表から外した行に今回足す場面と同じものがあるかは、語「活用案」「改善案」の検索では見つからなかった（別の言い方で外していないかは要確認）
- 同じ論点の open issue は、チャット側の REST の検索（「場面ごとに読む文書」）では見つからなかった（#492 はガイド文書の事後処理の検討順の issue で、関係はあるが同じ論点ではないと読んだ。要確認）

知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 改善案・活用案を出すときの決まり（対象の数を数えて添える）が docs/notes/chat-routines.md「指示の種類ごとの確かめ」にあり、指示文を作らない相談のチャットは開くきっかけが無かった。docs/notes/chat-side-operations.md「場面ごとに読む文書」の表にも当たる場面が無い | ガイド文（chat-side-operations.md の表の場面に足す） | 計算的センサー（テスト・hook・ワークフロー）は、チャット側（claude.ai）が平野さんに案を出す振る舞いに届かない。推論的センサー（Code の着手前の確認）も、指示文が Code に渡る前の段階なので届かない。チャット側が場面から文書を引く入口はこの表だけなので、表から引けるようにする。決まりそのものは既にあり、守られなかった原因は置き場所（書き方）にある |
| 案を出す前に、既にある機能・作業・却下済みの決定との重なりを確かめなかった（採用の後で却下済みと分かった案が1つ、重なりで消えた案が5つ） | ガイド文（chat-routines.md の既存の行に足す。新しい行は作らない） | 上と同じ理由でセンサーは届かない。docs/decisions の検索の決まりは chat-side-operations.md にあるが「選択肢を出す前」の項で、案を並べる場面では思い出されなかった。活用案の行に参照を足して、同じ場面で1か所を読めば足りるようにする |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。あわせて、docs/notes/chat-side-operations.md の冒頭と「場面ごとに読む文書」の表、docs/notes/chat-routines.md「指示の種類ごとの確かめ」の活用案の行、docs/notes/handover-archive-2026.md の「外した記録」（chat-side-operations.md から外した記述の節）の今の内容を読み、上の「前提」と食い違えば止まる。前に意図して外した行を足し戻すことになるなら止まる
2. docs/notes/chat-side-operations.md の表に場面を足し、docs/notes/chat-routines.md の活用案の行に上の (a)(b) を足す（規則と理由の一句だけ）。事例は docs/notes/handover-archive-2026.md の該当の節（無ければ新しい節）に書く。CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md に、この2か所を指す記述・同じ趣旨の記述があれば、食い違わないように直す（洗い出しの結果を、見た場所と当たった行の表でログの経過に書く）
3. 作業ブランチの上で docs/notes/chat-side-operations.md のバイト数を測り、前（origin/cloudflare との merge-base）と後の値を報告に書く。純増の検知のしきい値（値の正は `.github/workflows/check-assets.yml`）を超えて純増になるなら、足した分以上を docs/notes/ の各文書へ移す（括弧内の事例・経緯は docs/notes/handover-archive-2026.md、場面限定の手順は docs/notes/ の各文書。規則そのもの・issue 番号・止まる条件・決定の内容は消さない）。移した記述と移した先の対応表を報告に書く。マージ前の check-assets の手動実行で、4文書の上限と純増の検知の結果を確かめ、結果を報告に書く

## 止まる条件
- 手順1で同じ論点の open issue がある、または追記先の今の内容が上の「前提」と矛盾していて、どちらが正か平野さんかチャット側の判断が要る。同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい（処理を報告に書く）
- 足す場面・足す記述が、前に意図して外した行（docs/notes/handover-archive-2026.md の「外した記録」）を足し戻すことになる
- 純増を打ち消すために、規則そのもの・issue 番号・止まる条件・決定の内容を消すか縮めるしかない（移す候補と量を報告の「判断が必要なこと」に書いて止まる。上限は上げない）
- 範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・docs/logs/。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書く
- 未マージの work/ ブランチが docs/notes/chat-side-operations.md の「場面ごとに読む文書」の表、または docs/notes/chat-routines.md「指示の種類ごとの確かめ」の活用案の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- この指示はマージしない。手順1〜3 が済んだら、判断待ちで止まる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告に、足した・変えた行の前と後の全文（表の行、chat-routines.md の行、archive に足した事例、移した記述があればその対応表）と、chat-side-operations.md のバイト数の前後、check-assets の結果を書く（チャット側はこの節だけを読んで平野さんに差分を見せる）
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる。マージの指示は別に出る）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-DUO-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 247f0daa）: https://github.com/retroeater/mj-logs/tree/main/guide/247f0daa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/247f0daa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0f44813d.md
