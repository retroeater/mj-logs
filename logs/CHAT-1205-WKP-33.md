# CHAT-1205-WKP-33

- 着手日時: 2026-12-05
- 対象issue: #564
- ブランチ: work/1205-wkp
- 着手時HEAD: 5001d2a10

## 指示

【Claude作成】Claude Code 向け指示：Worker のテスト（workers/*/test/）を check-assets と run-daily で回し、run-daily で落ちたら新しい常設 issue に知らせる
Chat-Ref: CHAT-1205-WKP-33
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-wkp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-wkp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Worker のテストはどのワークフローも回しておらず、2026-12-04 に毎日の作り直し（bot のコミット）で `workers/ask/data-wrcr.json` が進んで `workers/ask/test/week3.test.mjs` が落ちたのに気づけなかった（#564 の https://github.com/retroeater/mj/issues/564#issuecomment-7406954409 ）。人の変更はマージ前に、データの進みで落ちる型は翌朝に拾う。

### 決定（2026-12-05、平野さん）
- Worker のテストは両方で回す: (1) check-assets.yml（work/** への push）、(2) run-daily.yml の最後のほうに足すジョブ
- check-assets では、今の検査と同じくジョブの失敗で止める
- run-daily で落ちたときは、ジョブを失敗にせず、新しい常設 issue にコメントで知らせる（ほかの常設 issue と同じく目的は1つ）
- コメントは落ちた朝ごとに1件（落ちたテストの名前と run の URL）。通った朝は書かない
- マージは判断待ちで止める（run-daily の組み方を変えるので、マージ前に平野さんが作業ブランチで run-daily を手動実行する）

### 前提（チャット側。平野さんの決定ではない）
- Worker のテストは workers/ask・workers/pros-redirect・workers/scheduler の test/ にあり、31件の .mjs（2026-12-05 に cloudflare のツリーで数えた）。workers/ の下に package.json は無い。依存なしの `node --test` で回る（要確認。実物で回して確かめる）。workers/ask は 2026-12-04 に 243 件・約5秒（上のコメント）
- check-assets.yml には既に「共通の部品のテスト」の段（`node --test .github/actions/upsert-issue/test/*.test.js scripts/tests/js/*.test.js`、2026-12-05 の 190〜192行）があり、そこに足すか段を分けるかは実物に合わせてよい。check-assets は work/** への push で docs/ だけの push では動かない（ファイル冒頭のコメント）
- run-daily のジョブ: 新しいジョブは、`workers/` のデータを書くジョブ（例: live〈update-live-channel.yml。workers/ask/data-schedule.json を書く〉ほか。要確認、`git grep -n 'workers/ask/data'` で洗う）の後に置き、テストはそれらが push した後の cloudflare の最新（github.sha ではない）を checkout して回す。ほかのジョブの失敗で飛ばない形（`if: always()` など）にする。置き場所の手本は builds（check-build-failure.yml の patrol、logs の前）
- 知らせ方の手本: #572（`DETECT_ISSUE` で番号を持つ常設 issue。本文に「何が・いつ知らせるか」。ラベル「分野: 自動化」「種類: 常設」）と `.github/actions/upsert-issue`。手動実行では知らせず実行サマリに出すだけにする（#572 と同じ）
- 新しい常設 issue の題の案:「Worker のテストの失敗（毎朝の運行）」。親は #564
- 古くなる記述: CLAUDE.md の「`workers/<名前>/`…（CI では回っていない）」の行、docs/notes/github-actions.md のワークフローの一覧と run-daily の項、check-assets.yml の冒頭のコメント（要確認。手順1で洗う）
- 本番に書き込む段（issue へのコメント）を試すときは chat-routines.md の規則に合わせ、書き込みを止めた形で落ちる道筋を確かめ、戻すコミットの差分がその分だけであることを確かめる

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、#564 以外にあれば止まって報告する。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に run-daily.yml・check-assets.yml・CLAUDE.md・docs/notes/github-actions.md があるかを見てログに書く。`node --test` で workers/*/test/ を回し、Worker ごとの件数・所要・成否を表で書く。`workers/` を書くワークフローとジョブを `git grep` で全件洗い、表で書く。上の「前提」の行を実物と突き合わせ、違えば実物に従ってログに書く。docs/notes/github-actions.md「ワークフローを変更したとき」を読む
2. 新しい常設 issue を起票する（本文は #572 の形。ラベルは「分野: 自動化」「種類: 常設」。無いラベルは付けずに報告に書く）。決定のとおり check-assets と run-daily に足し、知らせの段を作る。古くなる記述を直し、決定を docs/decisions/automation.md に記録する。Python・node のテストを全部回す
3. 確かめ: (a) 作業ブランチへの push で check-assets が動き、Worker のテストの段が success（run の URL）(b) 足したワークフローを単体で手動実行して success (c) 落ちる道筋: 一時的にテストを1つ落とすコミットで、check-assets が失敗すること・知らせの段が書き込みを止めた形で本文を実行サマリに出すことを確かめ、戻すコミットの差分がその分だけであることを確かめる (d) Actions の使用量の見込み（1日の分数・月の分数）を書く。#564 に、平野さんに頼む run-daily の手動実行（Actions の「Run workflow」、ブランチは work/1205-wkp、`scheduled` は付けない、起動のリンク https://github.com/retroeater/mj/actions/workflows/run-daily.yml ）と、そのとき確かめること（新しいジョブの結論、ほかのジョブとの順序）をコメントする（本文・状態・ラベルは変えない）。そこで判断待ちで止まる

## 止まる条件
- 同じ論点の open issue が #564 以外にある、他セッションの着手中コメントがある
- Worker のテストが cloudflare の今の状態で落ちる（落ちたテストの名前を書いて止まる。直さない）
- 未マージの work/ ブランチが run-daily.yml・check-assets.yml の同じジョブ・段を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 確かめ (a)〜(c) のどれかが通らない（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 差分に、手順1で洗った古い記述の箇所・足した・変えたワークフローとテスト・docs/decisions/automation.md・このログ以外が入った

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-WKP-33.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1205-wkp
- ログ: https://github.com/retroeater/mj/blob/work/1205-wkp/docs/logs/CHAT-1205-WKP-33.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-wkp
- 確認用URL: なし
- マージ: 未
- issue: #564
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 5001d2a1）: https://github.com/retroeater/mj-logs/tree/main/guide/5001d2a1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/5001d2a1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md
