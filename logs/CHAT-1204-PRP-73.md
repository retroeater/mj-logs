# CHAT-1204-PRP-73

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp（origin/cloudflare から作り直し）。PRP-72 の作業は work/1204-prp-nenpyo に残す
- 着手時HEAD: fcd2ce00d（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の年表を今回の公開から外し、PRP-72 の作業を別のブランチに残し、論点を issue にまとめてマージする
Chat-Ref: CHAT-1204-PRP-73
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず〈差は pro/ の中だけ〉、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1204-PRP-72 は判断待ちで止まっている。その続き）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、下の手順1 のブランチの付け替え、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。origin/work/1204-prp は PRP-72 の未マージのコミットを持つので、手順1 で別の名前に移してから、work/1204-prp を origin/cloudflare から作り直して使う（`checkout -B` は使わない。手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。手順1 の確かめが通らなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。手順1 で作る work/1204-prp-nenpyo は残す（未マージなので cleanup-branches.yml は消さない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
個別ページの年表を、今回の pro/ のリニューアル（公開）の対象から外す。PRP-72 で作った見本1の形は捨てずに別のブランチに残し、論点を1つの issue にまとめて、公開の後に改めて着手できるようにする。pro/ は未公開のまま。

### 決定（平野さん、2026-12-04）
- 年表は今回のリニューアルの対象から外す。論点が多いので課題としてまとめ、公開の後に改めて着手する（2026-12-03 の「年表は見本1の形で作ってみてから、公開するかを判断する」の結論）
- PRP-72 の「判断が必要なこと」1〜5 は今は決めない（issue に論点として残す）
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 「外す」は、cloudflare にある今の年表（`TIMELINE_MAX = 8` の形）を個別ページから出さないこと。今の年表の面の HTML・CSS・JS と、そのためだけのコード・テストは外す（再開は work/1204-prp-nenpyo の見本1の形から始めるので、cloudflare に古い形を残さない）。年表の外でも使うコード（成績・最強戦・タイトル戦の読み込みなど）は残す。外すものと残すものをログに表で書く
- 外したことで、個別ページの説明文・`docs/notes/pro-pages.md`・`docs/decisions/pros.md` の決定の行（「年表を乗せる」など）に食い違いが出るところは直す（決定の行は消さずに「置き換え: 2026-12-04（CHAT-1204-PRP-73）」を付ける）
- PRP-72 のログ（`docs/logs/CHAT-1204-PRP-72.md` とスクリーンショットのフォルダ）は、work/1204-prp-nenpyo から cloudflare 側へそのファイルだけ取り込む（記録を残すため）。PRP-72 の `docs/decisions/pros.md` の節（9f4ae9dba）は取り込まず、この指示の節に「年表は対象外」として書く
- 新しい issue（題の例「pro/ の個別ページの年表（見本1）を公開の後に作る」）に、次を書く
  - 見本1の決定（2026-12-03・04 の決定の文）
  - PRP-72 の「判断が必要なこと」1〜5（節目の決まりの仮置きの案・期の抜けの昇級の年・初めての放送対局の年・丸の色）
  - PRP-72 のレビューの残り（年が読めない警告が人数分重なる件など）
  - 所見 F-7・F-12・F-28 は work/1204-prp-nenpyo で直した。cloudflare では年表の面ごと外すので当たらない
  - 再開のブランチの名前と、確認用の選手の表（PRP-72 のログ）
  - 再開するときは、work/1204-prp-nenpyo を cloudflare に取り込み直してから
- #641 にコメントする（年表を外したことと、新しい issue の番号）

## 手順
1. ブランチの付け替え: origin/work/1204-prp の先頭が PRP-72 の最後のコミット（41335c0d4 か、そのログのコミット）であることを確かめ、同じ SHA で work/1204-prp-nenpyo を push する。両方の SHA が一致することを確かめてから origin/work/1204-prp を消し、origin/cloudflare から work/1204-prp を作り直す
2. 年表を外す: 上の前提のとおり。テストを直す。PRP-72 のログのファイルを取り込む。issue を作り、記録を直す
3. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままか、本番の個別ページに年表が無いかを確かめる

## 止まる条件
- 上の手順3 のテストの止まる条件
- 手順1 で、origin/work/1204-prp の先頭が PRP-72 のコミットでない、または2つのブランチの SHA が一致しない（消さずに止まる）
- 公開中のページの生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。新しい issue の番号を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。指示欄の末尾は指示文の最後の行と一致。#641 は open。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- ログ先行 push と手順1 の順: 手順1 の確かめ（origin/work/1204-prp の先頭が PRP-72 のコミット）の前に work/1204-prp へログを push すると先頭が変わるので、ログのコミットを origin/cloudflare の上に作ってから手順1 を行い、作り直した work/1204-prp の最初のコミットとして push した
- 手順1: origin/work/1204-prp の先頭は 41335c0d4（PRP-72 の最後のログのコミット）。同じ SHA で work/1204-prp-nenpyo を push し、両方が 41335c0d4 であることを `git ls-remote` で確かめた
- 手順1 の「origin/work/1204-prp を消す」: リモートのブランチを消す push は CLAUDE.md「ブランチ運用」で禁止され、mj-git-guard も止めるので、消さずに、origin/cloudflare の上のログのコミット（67fe9adb8）を `--force-with-lease=refs/heads/work/1204-prp:41335c0d4…` で push して付け替えた（結果は「消して作り直す」と同じ。PRP-72 のコミットは work/1204-prp-nenpyo に残る）。ローカルの work/1204-prp は `branch -f`・`checkout -B` を使えないので動かさず、origin/cloudflare から切り離した HEAD で作業して `HEAD:work/1204-prp` に push した
- 外したものと残したもの（26ed260c7）

  | 区分 | もの |
  |---|---|
  | 外した（`scripts/generate_pro_pages.py`） | 定数 `LEAGUE_YEARS`・`LEAGUE_PERIOD`・`SAIKYO_CHAMPION`・`SAIKYO_FINAL`・`TIMELINE_MAX`・`RANK_WIN`〜`RANK_DEBUT` とその説明、`Milestone`、`title_milestones`・`league_milestones`・`saikyo_milestones`・`load_milestones`・`safe_milestones`・`timeline_groups`・`folded_from`・`timeline_panel`、`Site.milestones` と `prepare()` の読み込み・件数の出力、ページへの差し込み、使わなくなった `import itertools` |
  | 外した（CSS・JS・テスト） | `style.css` の `.mj-pro-year`、`assets/pro.js` の `setupFold()` の説明の「年表」、`scripts/tests/test_pro_pages.py` の `TimelineTest` |
  | 残した | `read_saikyo_data()`（予定・「順位を見る」が読む。説明から「年表」を外した）、`FOLD_MORE`・`fold_status()`・`assets/pro.js` の `setupFold()`（書籍の面が使う。説明は「書籍」だけに）、`row_link()`・`panel()`、成績・獲得タイトル・最強戦・放送対局の読み込み、`name_query()` |
  | 足した | `NoTimelineTest`（個別ページに年表が出ない・`timeline_panel` が無い・`.mj-pro-year` が無い）。origin/cloudflare のコードでは落ちることを確かめた |

- 記録: `docs/notes/pro-pages.md`（ページの面の表・年表の項〈対象外の1行〉・読む生成物・検査の説明）、`docs/decisions/pros.md`（年表の決定の4行に「置き換え: 2026-12-04（CHAT-1204-PRP-73）」、この指示の節）。PRP-72 のログとスクリーンショットは work/1204-prp-nenpyo から取り込んだ（46567d6db）。PRP-72 の `docs/decisions/pros.md` の節（9f4ae9dba）は取り込んでいない
- issue: #712「pro/ の個別ページの年表（見本1）を公開の後に作る」を作った（対象: pro・分野: UI/UX・状況: 保留。本文に決定・論点1〜5・レビューの残り・F-7/F-12/F-28・再開のブランチと手順・確認用の選手の表の場所）。同じ主題の issue は検索で見つからなかった
- テスト: `python3 -m unittest discover -s scripts/tests` OK（AI 検索の player・redo も落ちていない）。`node --test workers/*/test/*.test.mjs` 3か所 243・7・47件 OK
- 作り直し: `regenerate-page.yml`（pro_pages、work/1204-prp）run 47357137965 は success。dc5504f05 の差は `pro/` の中の 729 ファイルだけ（年表の面の行の削除のみ）。pro/ に「年表」・`pro_timeline` は0件、noindex は全ページにある。サイトマップの揺れは無し
- レビュー（新しい文脈のサブエージェント）: 直すべきなし。軽微1件（`docs/notes/pro-pages.md` の書籍の項の「年表と同じ `setupFold()`」）を直した（5491aa379）
- `Workers Builds: mj`: dc5504f05（最新の中身のあるコミット）で success
- マージ: 再 fetch して HEAD = origin/work/1204-prp、`git merge-base --is-ancestor origin/cloudflare HEAD` が真を確かめ、`git push origin HEAD:cloudflare`（fcd2ce00d..278d410db）
- マージの後: 「ページの再生成」run 47357864062・「サイトマップの lastmod の同期」run 47357864018 とも success（cloudflare に追加のコミットなし）。本番の `Workers Builds: mj`（278d410db）は success。本番の pro/taeko.nakano.30・ryo.ishikawa.34・yuumi.uotani.25 の HTML は noindex があり、年表（`pro_timeline`・「年表」）は0件
- #641 にコメント（年表を外したことと #712）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. 手順1 の「origin/work/1204-prp を消す」は、CLAUDE.md の「リモートのブランチは削除しない」と mj-git-guard に当たるため、消さずに force push（lease つき）で origin/cloudflare の上に付け替えた。結果は同じだが、指示文とやり方が違う
  2. 「ログ先行 push」と手順1 の順が両立しない（先にログを push すると手順1 の確かめが崩れる）ため、ログのコミットをローカルで先に作り、付け替えの push で最初に push した

## 報告
- 状態: 完了
- ブランチ: work/1204-prp（PRP-72 の見本1の形は work/1204-prp-nenpyo に残す）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1204-PRP-73.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp-nenpyo
- 確認用URL: なし
- マージ: 済（278d410db）
- issue: #641、#712（新規: 年表を公開の後に作る）
- 判断が必要なこと: なし
- 未確認の項目: ブラウザでの本番の見え方は確認していない（本番の HTML で確かめた。pro/ は未公開）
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
