# CHAT-1204-PRP-68

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（マージ済みのローカルを origin/cloudflare に合わせた。差なし）
- 着手時HEAD: 66d85d4ab（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の末尾「/」の 301 を `_redirects` に戻し、役職をシートの値のまま出し、「順位を見る」を表に載る選手だけにしてマージする
Chat-Ref: CHAT-1204-PRP-68
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず、`_redirects` の差が `/pro/` の行だけで、プレビューで `/pro/<slug>` が `/pro/<slug>/` へ 301 を返し、`/pro/search.json`・`/pro/<slug>/plans.ics` などのファイルには当たらず、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: CHAT-1204-PRP-67 が完了・マージ済みになった後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる（PRP-67 がまだ終わっていない）。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
pro/ の公開の前に入れると決めていた残りのうち、3つを入れる（2026-12-04 の平野さんの決定の順の1つ目）。pro/ は未公開のまま。

### 決定（平野さん）
- 末尾「/」の無い個別ページの URL（`/pro/<slug>`）は、`_redirects` の 301 で `/pro/<slug>/` へ返す。Worker の分岐は外す（2026-12-03、CHAT-1203-PRP-49 への回答。docs/decisions/pros.md の CHAT-1203-PRP-50 の節）。search.json などのファイルに当たらない規則で（2026-12-03）
- 役職は「R_選手」ブックの「役職」シート（列: 登録名・役職・出典）の値をそのまま出す。出典は画面に出さない。1人に2つ以上の役職は「・」でつないで1行に出す（2026-12-03）
- 成績の行の「順位を見る」は、ランキングの表に載っている選手にだけ出す（2026-12-03）
- このマージは承認済み（上の条件つき。2026-12-04）

### 前提（チャット側。平野さんの決定ではない）
- 301 の作業で、CHAT-1203-PRP-53 の「マージ前に直す」2件も直す: (F-1) 比較ページ `pro/compare/` が 301 の行から漏れる件、(F-2) 作り直しのときに `_redirects` が書き出されない件。F-3・F-39 も 301 に関わるなら一緒に直す（PRP-53 のログの所見の表が正。今の cloudflare で該当の行を探し直す）。Worker に残っている pro/ の末尾「/」の分岐があれば外す（無ければ無いとログに書く）
- 役職のシートは、生成と同じ経路で読み、行数・空の行・在籍者に当たらない登録名の数（数だけ）をログに書く。選手の名前と役職を結び付けた一覧はログに書かない。当たらない登録名があれば、名前だけを書いて止まらずに進め、報告に書く（在籍者でない役員などがありうるため）。「役職」シートにフィルタ・非表示の行があれば止める（F-5 の形が既にあるはず）
- 「順位を見る」の「ランキングの表に載っている」の判定は、各大会のランキングのページの生成と同じデータで行う（推測の条件を足さない）
- 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-68）の節を足す（実装したことの記録。決定そのものは CHAT-1203-PRP-50 の節にある）。`docs/notes/pro-pages.md`・`docs/notes/redirects.md` を直す

## 手順
1. 301: `_redirects` に `/pro/<slug>` → `/pro/<slug>/` の 301 を、ファイルに当たらない規則で足す（F-1・F-2〈・F-3・F-39〉を含む）。テストを足す
2. 役職と「順位を見る」: 役職を上の決定のとおりに出す。「順位を見る」を表に載る選手だけにする。テストを直す・足す
3. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ を作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。プレビューで 301 と、ファイルに当たらないことを `curl -I` で確かめる（UA に mj-internal）。条件を満たせば cloudflare へマージし、本番で同じ 301 と pro/ の noindex、役職の出る選手の数（数だけ）を確かめる

## 止まる条件
- 上の手順3 のテストの止まる条件
- 公開中のページの生成物に差が出た、または `_redirects` に `/pro/` のほかの行の差が出た
- 301 の規則が `/pro/` の下のファイル（search.json・plans.ics・画像など）に当たる
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-68.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-68.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 66d85d4a）: https://github.com/retroeater/mj-logs/tree/main/guide/66d85d4a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/66d85d4a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md
