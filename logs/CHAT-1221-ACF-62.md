# CHAT-1221-ACF-62

- 着手日時: 2026-12-20
- 対象issue: #357（起票する新しい issue と、1行コメントを付ける #734・#641・#654・#564・#769・#754）
- ブランチ: work/1221-acf-issue
- 着手時HEAD: b682d2e5cc

## 指示

【Claude作成】Claude Code 向け指示：完了のログから移した「答え待ちかもしれない行」155件を、新しい issue 1つに系列ごとの節でまとめて起票する
Chat-Ref: CHAT-1221-ACF-62
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1221-ACF-61 のマージ〈67b0b984d4〉は済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-acf-issue を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-acf-issue の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-acf-issue を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-ACF-61 で完了のログ100件の「判断が必要なこと」「エラー」を `## 経過` へ移し、平野さんの判断・手作業を待っていそうな行155件を、そのログの `## 経過`「手順3」の表に書き出した。この155件を1つの issue にまとめ、後で平野さんが要否をまとめて決められるようにする。
決定（2026-12-21、平野さん）

* 155件は、新しい issue を1つ起票し、系列ごとの節にまとめる（チャットで示した案 A）。担当の issue がはっきりしている系列には、その issue に「新しい issue の自分の節を見る」1行のコメントを付ける。系列ごとに行き先の issue を選んでコメントする形（2026-12-14 の CHAT-1214-ACF-57 の形）は、今回は採らない

前提（チャット側。平野さんの決定ではない）

* 元の表: CHAT-1221-ACF-61 のログ（origin/cloudflare の docs/logs/CHAT-1221-ACF-61.md）の `## 経過`「手順3: 平野さんの判断・手作業を待っていそうな行」の表（155件）。チャット側が数えた系列ごとの件数: SRV 28・PRP 28・LVP 25・AIC 20・RSC 12・FLT 11・WKP 10・FCS 6・BKS 6・SNU 5・MAP 2・TOP 1・SNB 1
* 1行コメントを付ける issue（チャット側が 2026-12-21 に REST で state を引き、すべて open）: SRV → #734、PRP → #641、AIC → #654、WKP → #564、FCS → #769、SNU → #754。ほかの7系列（LVP・RSC・FLT・BKS・MAP・TOP・SNB）にはコメントを付けない
* 新しい issue の案（実物に合わせて変えてよい）: 題「完了のログから移した、答え待ちかもしれない行（2026-12-21、155件）」。本文の冒頭に、経緯（#357 の通知②・CHAT-1221-ACF-60・61）と使い方（各系列が次に動くとき自分の節を見て、要るものは自分の issue へ移すか、やらないと決める。全部が片付いたら閉じる）を数行で書き、系列ごとの節に「#・ログ・欄・元の文」の表を件数の多い順に置く。元の文は ACF-61 の表のまま写す。ラベルは docs/notes/ の起票の決まりに従う（要確認）
* 本文が GitHub の上限を超えるときは、本文に経緯・使い方・目次を置き、系列ごとの表をコメントに分けてよい

手順

1. 同じ論点の open issue を検索する（クローズ済みも含めて確かめる。検索語の例: 「答え待ち」「完了のログから移した」「レビューの提案」）。#357 のほかに同じ論点の issue があれば止まって報告する。#357 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. ACF-61 の表から155件を読み、系列ごとの件数を数えて上の数と照らす。新しい issue を起票し、系列ごとの節に表を置く。起票した issue の番号・題・節ごとの件数を報告に表で書く
3. 上の6つの issue の state を引き直し、open なら1行コメント（新しい issue の番号と、その系列の節の件数）を書く。#357 に、起票した issue の番号を1行でコメントする。決定を docs/decisions/operations.md に記録する

止まる条件

* 手順1で、#357 のほかに同じ論点の open issue がある
* 他のセッションの着手中のコメントが #357 にある
* ACF-61 の表の件数が155件でない、または系列ごとの件数が上の数と1件でも違う（違う系列と数を書いて止まる）
* 1行コメントを付ける issue のどれかが閉じていた（その issue にはコメントせず、系列と番号を報告に書く。全体は止めない）
* docs/logs/・docs/decisions/ の外のファイルを変える必要が出た（マージせずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-ACF-62.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: すべてある
- 同じ Chat-Ref: `git log --all --grep="CHAT-1221-ACF-62"` は0件。ACF は既存の系列なので `XXX` の重複の確認は対象外
- 0章ゲート: 実装を含まない（issue の起票・コメントと docs/logs・docs/decisions だけ）
- issue の state: #357 open
- 作業ブランチ: `work/1221-acf-issue` はローカル・リモートとも無かったので `git checkout -b work/1221-acf-issue origin/cloudflare`（着手時 HEAD b682d2e5cc）

### 手順1: 同じ論点の issue と着手中のコメント

- `search/issues`（`is:issue`）で「"答え待ち"」「"完了のログから移した"」「"報告から移した"」「"レビューの提案" ログ 一覧」を検索。同じ論点（完了のログから移した行の一覧）の issue は #357 のほかに無い（当たった #230・#654・#734・#564・#279 は論点が違う。クローズ済みの #631・#716 などは作業ログの自動削除の見直しで、この一覧を扱っていない）
- #357 の最後のコメントは CHAT-1221-ACF-61 の完了のコメントで、他セッションの着手中は無い
- #357 に着手中のコメントを書いた（https://github.com/retroeater/mj/issues/357#issuecomment-7897054922 ）

### 手順2: 件数の照らし合わせと起票

- origin/cloudflare の docs/logs/CHAT-1221-ACF-61.md の「待っていそうな行（155件）」の表の行を数えた: **155件**。系列ごと: PRP 28・SRV 28・LVP 25・AIC 20・RSC 12・FLT 11・WKP 10・BKS 6・FCS 6・SNU 5・MAP 2・SNB 1・TOP 1。前提の数とすべて一致
- ラベル: docs/handover.md「タスク管理」の3系統（`状況:`・`分野:`・`対象:`）から、未着手なので `状況:` は付けず、ページをまたぐ残件の棚卸しなので `分野: 整理・保守` だけを付けた。`対象:` はページが13系列にまたがるので付けていない
- 本文は 31,666 文字（GitHub の上限 65,536 の下）なので、コメントに分けず本文に全部を置いた。構成: 経緯・使い方・目次（件数の多い順）・系列ごとの節（「#・ログ・欄・元の文」の表。「#」は ACF-61 の表の番号）
- 元の文は ACF-61 の表のまま写した。例外は1か所: CHAT-1209-SRV-13 の行の「X の @retroeater」を「X の `@retroeater`」にした（本文で GitHub の利用者への通知を出さないため。本文の「使い方」にその旨を書いた）
- 起票した後、本文の表の行を REST で数え直して155行あることを確かめた

| issue | 題 | ラベル |
|---|---|---|
| #793 | 完了のログから移した、答え待ちかもしれない行（2026-12-21、155件） | 分野: 整理・保守 |

| 節 | 件数 |
|---|---|
| PRP | 28 |
| SRV | 28 |
| LVP | 25 |
| AIC | 20 |
| RSC | 12 |
| FLT | 11 |
| WKP | 10 |
| BKS | 6 |
| FCS | 6 |
| SNU | 5 |
| MAP | 2 |
| SNB | 1 |
| TOP | 1 |

### 手順3: 1行コメントと決定

- state を引き直した: #734・#641・#654・#564・#769・#754 はすべて open
- 1行コメント（新しい issue の番号と、その系列の節の件数）:

| 系列 | issue | 節の件数 | コメント |
|---|---|---|---|
| SRV | #734 | 28 | https://github.com/retroeater/mj/issues/734#issuecomment-7897068683 |
| PRP | #641 | 28 | https://github.com/retroeater/mj/issues/641#issuecomment-7897068872 |
| AIC | #654 | 20 | https://github.com/retroeater/mj/issues/654#issuecomment-7897069041 |
| WKP | #564 | 10 | https://github.com/retroeater/mj/issues/564#issuecomment-7897069278 |
| FCS | #769 | 6 | https://github.com/retroeater/mj/issues/769#issuecomment-7897069461 |
| SNU | #754 | 5 | https://github.com/retroeater/mj/issues/754#issuecomment-7897069628 |

- ほかの7系列（LVP・RSC・FLT・BKS・MAP・TOP・SNB）にはコメントを付けていない（前提のとおり）
- #357 に #793 の番号を1行でコメントした（https://github.com/retroeater/mj/issues/357#issuecomment-7897071482 ）
- 決定を docs/decisions/operations.md の末尾「2026-12-21（CHAT-1221-ACF-62、#357・#793）」に足した

### マージ

- 送る分は docs/logs と docs/decisions だけ（検査の要らないパスなので check-assets の手動実行はしない）
- push 直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真
- `git push origin work/1221-acf-issue:cloudflare` の範囲: `b682d2e5cc..e565656a95`

## 報告

- 状態: 完了
- ブランチ: work/1221-acf-issue
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-ACF-62.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-acf-issue
- 確認用URL: なし
- マージ: 済（e565656a95。fast-forward。docs/logs と docs/decisions だけ）
- issue: #793（起票）、#357（着手中・完了のコメント）、#734・#641・#654・#564・#769・#754（1行コメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 65528ae1）: https://github.com/retroeater/mj-logs/tree/main/guide/65528ae1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/65528ae1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0fc3f95f.md
