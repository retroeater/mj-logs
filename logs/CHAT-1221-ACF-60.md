# CHAT-1221-ACF-60

- 着手日時: 2026-12-20
- 対象issue: #357
- ブランチ: work/1221-acf
- 着手時HEAD: 2e6591c00b

## 指示

【Claude作成】Claude Code 向け指示：完了のログでも「判断が必要なこと」へ書かせているガイド文書の記述を、_template.md の「完了なら『なし』だけ」にそろえる

Chat-Ref: CHAT-1221-ACF-60

マージ: 承認済み（チャットで。条件は下の「止まる条件」）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-acf を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-acf の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-acf を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#357 の 2026-12-21 の週次の通知で、②（完了なのに「判断が必要なこと」か「エラー」が「なし」でない）が 21件から 101件に増え、14 の系列にまたがった。ガイド文書の中に、完了のログでも「判断が必要なこと」へ書くよう求める記述があり、docs/logs/_template.md の「完了なら『なし』だけ。書きたいことは `## 経過` に書く」と食い違っている。食い違いを直し、新しく書かれるログで違反が出ないようにする。

### 決定（2026-12-21、平野さん）
- ②の約100件は、各系列の issue へ渡す前に、ガイド文書の食い違いを先に直す（チャットで示した案 B）。2026-11-23 の「判断待ちで終わる続きの列は担当の系列に渡す。ACF がまとめて棚卸しすることはしない」（docs/decisions/operations.md の CHAT-1123-ACF-55 の節）を、②（書き方の違反）について置き換える。①（判断待ち・中断）の扱いはこれまでどおり
- この指示のマージは、下の「止まる条件」を満たす限り承認済み（ほかの問いと分けてチャットで確かめた）

### 前提（チャット側。平野さんの決定ではない）
- チャット側が 2026-12-21 に mj-logs の guide/05a6269d で見た、食い違う記述（行番号は目安。実物で確かめ、食い違えば実物に従う）:
  - CLAUDE.md 44行目付近: 見つけた食い違いの残りを `## 報告` の「判断が必要なこと」に列挙する
  - CLAUDE.md 94行目付近: 指示文の冒頭の雛形の行の欠けを、止まらずに「判断が必要なこと」に書く
  - docs/notes/branch-operations.md 39行目付近: 続きの指示が4本目以降なら、本数と列を「判断が必要なこと」に書く
- チャット側の案（実物に合わせて変えてよい）: 完了のログでは、これらの書き先を `## 経過` にし、平野さんの判断が本当に要るものは判断待ちにするか issue へ移して「なし（#NNN に移した）」と書く。判断待ちのログでは今の書き方のままでよい
- チャット側が 2026-12-21 に読んだ②のログ（LVP-128、AIC-104、SRV-18、WKP-59、TOP-75）では、作業が済んだ後の報告・後回しにしたレビューの提案・解決済みのエラーを、「判断が必要なこと」「エラー」に書いていた
- 今ある②のログをどう直すか（まとめて直すか、待つか）は、この指示の後で平野さんに伺う。この指示では既存のログを直さない
- #357 の 2026-12-14 のコメントの候補 (1)（通知②で「先頭が『なし』＋子の行」を別に数える）は、この直しの後で入れるかを考え直す。この指示では cleanup_logs.py を変えない

## 手順
1. 同じ論点の open issue を検索する（クローズ済みも含めて確かめる。検索語の例: 「判断が必要なこと」「書き方の違反」「作業ログの寿命」）。#357 と #176 のほかに同じ論点の issue があれば止まって報告する。#357 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 範囲（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md）を「判断が必要なこと」「エラー」で洗い出し、完了のログでもこれらの欄へ書くよう求める記述を全部直して、_template.md の規則にそろえる（上の3か所のほかに見つけた分も含む）。直した箇所は、ファイル・節・直す前と後の文を表に全件で書く。CLAUDE.md・handover.md の上限は CLAUDE.md「CLAUDE.md / handover.md の更新ルール」に従う
3. 決定を docs/decisions/operations.md に記録し（置き換える 2026-11-23 の決定の節を添える）、#357 に、直したことと「既存の②のログの扱いは平野さんに伺う」をコメントする

## 止まる条件
- 手順1で、#357・#176 のほかに同じ論点の open issue がある
- 他のセッションの着手中のコメントが #357 にある
- 直す先の記述が _template.md の規則と矛盾していて、どちらが正かを平野さんかチャット側が決める必要がある（同じ趣旨の記述が重なっているだけなら止めずに、置き換え・統合してよい。処理を報告に書く）
- 範囲の外（scripts/・hook・ワークフロー）の食い違いは直さずに、報告か issue に書く。範囲の中の直しはマージしてよい。範囲の外のファイルを変える必要が出たら、マージせずに止まる
- 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-ACF-60.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0: 「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…この行が指示文の最後の行です。」）と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: すべてある
- 同じ Chat-Ref: `git log --all --grep="CHAT-1221-ACF-60"` は0件。ACF は既存の系列（60本目）なので `XXX` の重複の確認は対象外
- 0章ゲート: docs のみの指示で実装を含まない。CLAUDE.md は 21667 bytes（警告域 25600）
- issue の state: #357 open、#176 open
- 「マージ:」の行は「承認済み（チャットで。条件は止まる条件）」で、「承認済み（条件つき）」の例外の形ではない。docs のみの変更でもある
- 作業ブランチ: `origin/work/1221-acf` もローカルも無かったので `git checkout -b work/1221-acf origin/cloudflare`（着手時 HEAD 2e6591c00b）

### 手順1: 同じ論点の issue と着手中のコメント

- `search/issues`（`is:issue`）で「"判断が必要なこと"」「"書き方の違反"」「"作業ログの寿命"」「"報告" "なし" 完了 ログ」を検索。同じ論点（完了のログの「判断が必要なこと」への書き込みを求める記述）の open issue は #357 のほかに無い。近い open の #492（センサー化したルールの削除の検討順）・#790（朝の報告の「未報告」の判定）・#419（ブランチの切り方）は論点が違う。クローズ済みの #513・#631・#716 は作業ログの自動削除の見直しで、この食い違いは扱っていない
- #357 の最後の着手中のコメントは CHAT-1214-ACF-59（完了の申送りのコメントが後にある）。他セッションの着手中は無い
- #357 に着手中のコメントを書いた（本文・状態・ラベルは変えていない）

### 手順2: 洗い出しと直し

範囲（CLAUDE.md・docs/handover.md・docs/notes/〈handover-archive-2026.md は事例の退避先なので除いた〉・docs/instruction-template.md・docs/logs/_template.md）を「判断が必要なこと」「エラー」で grep した（`grep -rn "判断が必要なこと"`、`grep -rn "「エラー」\|報告.*エラー\|エラー.*報告"`）。当たった行の扱い:

| ファイル・行 | 記述の要点 | 扱い |
|---|---|---|
| CLAUDE.md「判断・作業の原則」（44行目） | 残った食い違いを「判断が必要なこと」に列挙 | 直した（下の表） |
| CLAUDE.md「Chat-Ref」（94行目） | 雛形の行の欠けを止まらずに「判断が必要なこと」に書く | 直した |
| branch-operations.md「続きの指示の本数（止まらない）」（39・41行目） | 4本目以降なら本数と列を「判断が必要なこと」に書く | 直した（41行目は39行目の書き先に合わせた） |
| self-review.md「収束」（51行目） | 同じ種類の指摘が別の指示でも出たら層の候補を「判断が必要なこと」に書く（止まるとは書いていない） | 直した（指示文の3か所のほかに見つけた分） |
| chat-routines.md（129行目） | 平野さんの実機の確かめの「正しいときに見える形」を「判断が必要なこと」に書かせる（マージの後の確かめでも） | 直した（同上） |
| self-review.md「収束」（48・49行目） | 2回で収まらない指摘・未レビューの直しを「判断が必要なこと」に書いて止まる | 直さない（判断待ちで止まる場面で、_template.md と合う） |
| chat-side-operations.md（106行目） | 調査だけの指示で判断の要る点を「判断が必要なこと」に書かせる | 直さない（判断の要る点なので状態は判断待ち。_template.md と合う） |
| chat-routines.md（130行目） | チャット側が「判断が必要なこと」を1件ずつ質問にする | 直さない（読む側の規則） |
| instruction-template.md（23行目） | 判断待ちに答えたら前のログを「なし（回答: …）」に直す | 直さない（「なし」＋括弧の1行で、子の行を続けない形） |
| branch-operations.md（205・206・218・234行目）、static-generation.md（488行目） | 完了のログは「なし」だけ／削除の条件／通知②の定義 | 直さない（_template.md と同じ規則の言い換え） |
| cloud-sessions.md「作業ブランチの用意」（40行目）、branch-operations.md「マージするとき」（149行目） | 拒否・push の失敗を「エラー」に書いて止まる | 直さない（止まる場面。「作業を止めた未解決のもの」に当たる） |
| _template.md（43行目） | 「判断が必要なこと・エラーを含め、詳細はログの `## 報告` に書く」（ターミナルの最終報告の節） | 直さない（ターミナルとログの書き分けの文で、完了のログに書かせる記述ではない。「詳細は `## 経過`」とやや食い違って読めるが、範囲を広げないため触らない） |

直した箇所（全件。コミット d22a9a2740）:

| ファイル | 節 | 直す前 | 直した後 |
|---|---|---|---|
| CLAUDE.md | 方針「判断・作業の原則」 | …残りは `## 報告` の「判断が必要なこと」に列挙する。 | …残りは issue へ移すか、判断待ちにして `## 報告` の「判断が必要なこと」に列挙する（完了なら「なし（#NNN に移した）」。docs/logs/_template.md）。 |
| CLAUDE.md | Chat-Ref（受け取る側） | …欠けた行の名前を止まらずにログの経過と `## 報告` の「判断が必要なこと」に書く | …欠けた行の名前を止まらずにログの経過と `## 報告` の「未確認の項目」に書く（これだけで判断待ちにしない） |
| docs/notes/branch-operations.md | Chat-Ref の着手前の確認「続きの指示の本数（止まらない）」1段落目 | …Chat-Ref の列を `## 報告` の「判断が必要なこと」に書く（チャット側の… | …Chat-Ref の列を `## 報告` の「未確認の項目」に書く（これだけを理由に状態を判断待ちにしない。チャット側の… |
| docs/notes/branch-operations.md | 同 3段落目 | …本数と列は `## 経過` に書けば足り、「判断が必要なこと」には書かない（チャット側が先に答えているので、平野さんの判断を待つものが無い）。 | …本数と列は `## 経過` に書けば足り、「未確認の項目」には書かない（チャット側が先に答えているので、知らせるものが無い）。 |
| docs/notes/self-review.md | 収束 | 同じ種類の指摘が別の指示でも出たら、`## 報告` の「判断が必要なこと」に層（文書・テスト・hook）の候補を書く。 | 同じ種類の指摘が別の指示でも出たら、層（文書・テスト・hook）の候補を issue へ移す（完了のログの「判断が必要なこと」は「なし（#NNN に移した）」。判断待ちのログなら「判断が必要なこと」に書いてよい。docs/logs/_template.md）。 |
| docs/notes/chat-routines.md | （平野さんに実機・画面での確かめを頼む指示・依頼） | …を、Code の報告の「判断が必要なこと」に書かせ、チャット側は依頼にそのまま写す。 | …を、Code の報告に書かせ（マージの前の確かめなら判断待ちにして「判断が必要なこと」に、マージの後の確かめなら完了のまま「未確認の項目」に。docs/logs/_template.md）、チャット側は依頼にそのまま写す。 |

書き先の選び方（チャット側の案「`## 経過` にする」から変えた点）:

- 判断の要らない知らせ（雛形の行の欠け・続きの指示の本数）は、`## 経過` だけではチャット側が読まない（チャット側は `## 報告` だけを読む）。同じ型の既にある規則「指示文の『決定』の欄（止まらない）」（branch-operations.md）が「未確認の項目」に書き「これだけを理由に状態を判断待ちにしない」としているので、それに合わせた。「未確認の項目」は完了でも書いてよく、削除の判定は中身を見ない（_template.md、#631）
- 平野さんの判断が要るもの（残った食い違い・層の候補・マージ前の実機の確かめ）は、issue へ移すか判断待ちにする（チャット側の案のとおり）
- どれも _template.md の規則と矛盾はしない（書き先を寄せただけ）ので、止まる条件には当たらないと判断した

その他:

- 未マージの work/ ブランチ（9本）で、変えたファイル（CLAUDE.md・branch-operations.md・self-review.md・chat-routines.md・docs/decisions/operations.md）を変えているものは無い（`git diff --name-only origin/cloudflare...<branch> -- <ファイル>` が全ブランチで空）
- 範囲の外（scripts/・hook・ワークフロー）の食い違い: 見つけていない（cleanup_logs.py は変えない）
- CLAUDE.md は 21667 → 21827 bytes（警告域 25600）。handover.md・instruction-template.md・chat-side-operations.md は変えていない
- `python3 -m unittest discover -s scripts/tests`: 3626件 OK（skipped=1）
- 差分レビュー（サブエージェント）: docs のみの指示で、コード・生成物・ワークフロー・配信設定を変えていないので行わない（CLAUDE.md「判断・作業の原則」）

### 手順3: 決定

- docs/decisions/operations.md の末尾に「2026-12-21（CHAT-1221-ACF-60、#357）」を足し、2026-11-23（CHAT-1123-ACF-55）の該当行に「→ 置き換え（②について）」を付けた。2026-12-14（CHAT-1214-ACF-57）の「12/14 の通知の42件は ACF-55 と同じ形で渡す」は、その週の通知に限った一度きりの扱いなので印を付けていない
- 指示文の「決定」欄の行はどちらも平野さんの判断と読める

### マージとコメント

- 検査: `gh workflow run check-assets.yml --ref work/1221-acf` → run 50690028608（ac3ea45fd7）が success。CLAUDE.md 21827 bytes（警告域 25600）
- push 直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` が真
- `git push origin work/1221-acf:cloudflare` の範囲: `2e6591c00b..ac3ea45fd7`
- docs のみの push なので本番のビルドは走らない（check-runs は見ていない）
- #357 に、直した5か所と「既存の②のログの扱いは平野さんに伺う」をコメントした（https://github.com/retroeater/mj/issues/357#issuecomment-7896030513 ）

## 報告

- 状態: 完了
- ブランチ: work/1221-acf
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-ACF-60.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-acf
- 確認用URL: なし
- マージ: 済（ac3ea45fd7。fast-forward）
- issue: #357（着手中と完了のコメント）
- 判断が必要なこと: なし（#357 に移した）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
