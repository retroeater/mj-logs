# CHAT-1222-WKP-77

- 着手日時: 2026-12-21
- 対象issue: #789
- ブランチ: work/1222-wkp
- 着手時HEAD: 36e7df2e42

## 指示

【Claude作成】Claude Code 向け指示：#789 の番号1・24（選手別 OGP の字体・Pillow の段、fetch-x-posts の dry-run）を、最後に失敗で終わるように直す

Chat-Ref: CHAT-1222-WKP-77

マージ: 承認済み（チャットで）。ただし下の「マージの条件」をすべて満たすときだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1219-WKP-69 で外した #789 の番号1・24 を、CHAT-1219-WKP-68 の決定どおりに直す。処理・生成は続けて、最後に終了コード1で終える。直した後に #789 を閉じる。

### 決定
- （2026-12-19、平野さん。docs/decisions/automation.md の CHAT-1219-WKP-69 の節）番号1・24 は「失敗で終わらせる」。処理・生成は続け、最後に終了コード1で終える。未マージの変更のマージの後に、別の指示で直す。
- （2026-12-22、平野さん）上の「マージの後に」を置き換える。重なる未マージのブランチ（work/1204-prp-nenpyo・work/1103-ryo5）のマージを待たずに直す。それらのブランチでマージのときに衝突が出たら、それぞれの担当が直す。
- （2026-12-22、平野さん）この指示は、下の「マージの条件」をすべて満たせばマージしてよい。

### 前提（チャット側。平野さんの決定ではない）
- 2026-12-22 06:0x JST に、チャット側が mj を履歴ごと fetch して確かめた。`git branch -r --no-merged origin/cloudflare` は11本あった。cloudflare との差（三点の diff）に2ファイルがあるのは次の2本だけ。
  - generate_pro_pages.py: work/1204-prp-nenpyo（最後のコミットは 2026-12-04。+95/-38 行）
  - fetch-x-posts.yml: work/1103-ryo5（最後のコミットは 2026-11-03。+63 行）
- WKP-69 のログでは、work/1204-prp-nenpyo が変えるのは年表の関数・prepare・close_button・render_player だった。番号1 の ogp_renderer・warn_missing_ogp とは別の箇所の見込み（要確認）。
- 番号24 の直しの本体は fetch_x_posts.py（preflight・main）の見込み。fetch-x-posts.yml を変えずに済むかもしれない（要確認）。
- 番号・関数・行は WKP-68 の表の目安。実物と違えば実物に合わせ、ログに書く。
- WKP-69 で足した検査「後で outcome を見ない continue-on-error」には、理由つきで許す一覧がある。番号1 の段（pro_ogp）がそこに入っている見込み（要確認）。番号1 を直して outcome を見るようになったら、一覧から外す。
- 番号1 の段を作業ブランチで動かせるか（cloudflare だけで動く条件か）は（要確認）。

## 手順
1. #789 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、この指示で変えるファイルがあるかを見て、ログに書く（重なっても止まらない。上の決定のとおり）。`.claude/rules/workflows.md` と、WKP-68 の表の番号1・24 の行を読む。
2. 決定どおりに直す。
   - 番号1: 字体・Pillow の取得に失敗しても生成は続け、同じジョブの楽天・note の取得と同じく、最後の段で失敗にする。
   - 番号24: dry-run でも、書き込み先のブックを開けない（403・404）なら終了コード1にする。
   - 直す前の形で落ち、直した後に通るテストを残す（CLAUDE.md「修正の検証は、先に修正前のコードでも通らないか」）。許す一覧を変えたら、検査も通ること。
   - 振る舞いを書いた文書（docs/notes/github-actions.md など）に食い違いが出れば、同じ指示で直す（成果物と別のコミット）。
   - 新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 変えたワークフローを、作業ブランチで書き込まない入力で手動実行する（regenerate-page は dry_run、fetch-x-posts は dry-run）。作業ブランチでは番号1 の段が動かない作りなら、その旨と理由をログに書き、テストの結果で代える。マージの条件をすべて満たしたらマージする。そのあと #789 に、直した番号と手動実行の run をコメントし、残りが無ければ #789 を閉じる（「状況:」ラベルを外す）。

## マージの条件（すべて満たすときだけマージする。1つでも満たさなければ、マージせずに判断待ちで止まる）
1. `python3 -m unittest discover -s scripts/tests` が通る
2. 変えたワークフローを作業ブランチで手動実行し、すべて success になる。外のサイト・API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら満たす。
3. レビュー（往復は2回まで）で、直していない要修正の指摘が残らない
4. 差分が、番号1・24 の直し・テスト・許す一覧・それに伴う文書の直し・docs/logs/・docs/decisions/ の範囲だけ
5. `origin/cloudflare` を取り込んで衝突しない。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。

## 止まる条件
- #789 に他セッションの着手中コメントがある
- 実物が WKP-68 の表の「形」と違い、決定どおりに直すと決定の趣旨（処理は止めない・失敗が分かる）が変わる。その番号だけ外して進め、「判断が必要なこと」に書く。両方が当たるときだけ止まる。
- 新しい依存（パッケージ・ワークフロー・外部 API）が要る（足さずに止まる）
- cloudflare への push が権限判定で拒否された。別の手段を試さずに止まる。hook が検査の無いことを理由に止めたときは、理由の文のとおりに検査を1回実行してやり直してよい。

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。マージの条件1〜5の結果を1行ずつ書き、手動実行の run の URL と #789 のコメントの URL も書く。重なっていたブランチ（work/1204-prp-nenpyo・work/1103-ryo5）と、マージのときに衝突しそうな箇所も書く。
- 決定は docs/decisions/automation.md に足す。2026-12-19 の「マージの後に直す」を 2026-12-22 に置き換えたことも書く。
- マージは冒頭の「マージ:」の行とマージの条件のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-WKP-77.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 手順0・1

- 「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし。同じ Chat-Ref のコミット: なし。#789 は open
- 作業ブランチ: origin/work/1222-wkp もローカルも無かったので、`git checkout -b work/1222-wkp origin/cloudflare`（36e7df2e42）で作った
- #789 の他セッションの着手中コメント: なし（最後は CHAT-1219-WKP-70 の結果）。着手中: https://github.com/retroeater/mj/issues/789#issuecomment-7930846982
- 未マージのブランチ（`git branch -r --no-merged origin/cloudflare`、10本）と cloudflare の差（三点の diff）のうち、この指示で変えるファイルか、指示文が挙げたファイルと重なるもの:
  - origin/work/1103-ryo5: .github/workflows/fetch-x-posts.yml・docs/notes/github-actions.md（この指示は fetch-x-posts.yml を変えない。github-actions.md は変える）
  - origin/work/1204-prp-nenpyo: scripts/generate_pro_pages.py（この指示は変えない）
  - ほかの8本（1130-prp-pre・1209-aic-fail・1221-eks・1221-prp・1221-top・1222-lvp・1222-srv-404・1222-wkp）: なし
  - 前提の「11本」とは数が違う（この時点で10本。チャット側の確かめの後に消えたかマージされたものがある見込み）。重なる2本は前提のとおり
- `.claude/rules/workflows.md` を読んだ。regenerate-page.yml の履歴から、楽天（fetch_rakuten）・note（fetch_note）の「取得失敗を報告」の段（`!cancelled() && steps.<id>.outcome == 'failure'` で `::error::` と `exit 1`）を同じ形として使う
- WKP-68 の表の番号1・24 の行（WKP-68 のログの161・184行）:
  - 1: regenerate-page / regenerate / 段「選手別のOGP画像の字体とPillowを取る」と generate_pro_pages.py の ogp_renderer・warn_missing_ogp。今はログに警告だけ
  - 24: fetch-x-posts / fetch（dry-run）。fetch_x_posts.py の preflight・main。書き込み先のブックを開けない（403・404）とき、今は標準出力の1行だけ
- 実物と表の照らし:
  - 番号1: 段の形は表のとおり（id pro_ogp・continue-on-error: true、生成の段は `steps.pro_ogp.outputs.font` だけを見て、outcome を見ない）。許す一覧（scripts/tests/test_workflow_failures.py の `KEEP_GOING`）に入っていた（前提のとおり）。直しはワークフローの報告の段だけで足り、generate_pro_pages.py（ogp_renderer・warn_missing_ogp）は変えない（字体が空なら描かずに警告する今の形のまま、生成は続く）
  - 番号24: preflight は、ブックを開けない（例外）ときも「【1】元データ」タブが無いときも `sheets_session` を None で返す。main は `--apply` ではどちらも終了コード1で止まり、dry-run ではどちらも0だった。fetch-x-posts.yml の実行の段は `set -o pipefail` で `| tee summary.md` するので、スクリプトの終了コード1がそのまま段の失敗になる（前提のとおり、yml は変えずに済む）
- 番号1 の段は作業ブランチの dry_run でも動く（段の if は check でないことと、push・all・pro_pages のどれか。「dry_run でも取る〈描く段を作業ブランチで確かめるため〉」とコメントにある）

### 手順2（直したもの）

- d0206116f6（成果物）
  - .github/workflows/regenerate-page.yml: note の「取得失敗を報告」の段の後に、段「選手別のOGP画像の字体とPillowの取得失敗を報告」を足した（`if: ${{ !cancelled() && steps.pro_ogp.outcome == 'failure' }}`、`::error::` を出して `exit 1`）。取る段のコメントに「最後の段でジョブを失敗にする（#789 の番号1）」を足した
  - scripts/tests/test_workflow_failures.py: `KEEP_GOING` から番号1 の段を外した（残りは番号4・5 の2つ）。報告の段が1つあり、`!cancelled()` を持ち、「対象ページを再生成」より後にあり、動かすと `::error::` を出して1で終わることを確かめる検査（`ProOgpReportTest`）を足した
  - scripts/fetch_x_posts.py: dry-run で `sheets_session` が None なら、出力に「書き込み先のブックか「【1】元データ」を読めないため、本番なら止まる（dry-run も失敗にする）」を足して1を返す。タブが無いときも含めたのは、本番がそこで止まるのと同じ条件（`sheets_session is None`）にそろえるため（決定の理由「書く実行なら止まる状態を、確かめの実行で success にする理由が無い」に合う）
  - scripts/tests/test_fetch_x_posts.py: ブックを開けない（403）とき・タブが無いときに dry-run が1を返す検査を2本足した
- 17cb1854d2（文書）: docs/notes/github-actions.md の regenerate-page の説明（pro/ の選手別の OGP 画像）と fetch-x-posts の行（入力 dry_run）に、最後に失敗にすること・dry-run でも1になることを足した
- 直す前の形で落ちることの確かめ: origin/cloudflare を `git worktree add --detach` で出し、新しい2つのテストのファイルだけを写して回した。4件が落ちた（test_outcome_is_checked〈pro_ogp の outcome をどこでも見ない〉・test_failure_is_reported_after_regen・test_dry_run_fails_when_book_cannot_be_opened・test_dry_run_fails_without_tab）。直した後は通る
- テスト全体: `python3 scripts/run_tests_parallel.py` で 3,771件 OK（discover も 3,771件）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 58527901）: https://github.com/retroeater/mj-logs/tree/main/guide/58527901

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/58527901/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/58527901.md
