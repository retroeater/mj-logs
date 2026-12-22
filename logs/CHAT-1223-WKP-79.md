# CHAT-1223-WKP-79

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-wkp
- 着手時HEAD: 183fb8427f

## 指示

【Claude作成】Claude Code 向け指示：軽いジョブ4つを `ubuntu-slim`（1コア）で試して所要を測り、移すジョブの一覧を作る

Chat-Ref: CHAT-1223-WKP-79

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-wkp を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Actions の費用を減らす（#564）。通知・同期などの軽いジョブを、単価が3分の1のランナー `ubuntu-slim` に移せるかを4つのジョブで確かめ、残りをどこまで移すかを決める材料を作る。

### 決定（2026-12-22、平野さん）
- 軽いジョブを `ubuntu-slim` に移す案を採る（ワークフローの改善案20個の1番）。WKP 系列の続きとして指示を作る

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: いきなり全部は移さず、この指示では4つで試す。残りは結果を平野さんに見せてから次の指示で移す
- 単価は1分あたり `ubuntu-slim` $0.002、`ubuntu-latest`（2コア）$0.006。どちらもジョブごとに1分へ切り上げ、Pro に含まれる月 $18 から同じように引かれる（GitHub の文書 https://docs.github.com/en/billing/concepts/product-billing/github-actions を 2026-12-22 に要約で読んだ。原文は未確認。要確認）
- `ubuntu-slim` は 1 vCPU・メモリー 5 GB、VM ではなくコンテナで動き、1ジョブ15分で打ち切られる。OS は Ubuntu 24.04（`ubuntu-latest` は 26.04）で、入っている道具は少ない（要確認: 実行の「Set up job」のログと https://github.com/actions/runner-images/blob/main/images/ubuntu-slim/ubuntu-slim-Readme.md ）
- 試すジョブと、今の所要（success の回。12/14〜22 の実行をチャット側が REST で集計）:

| ワークフロー | ジョブ | 今の中央値・最大 | 書かない手動実行 |
|---|---|---|---|
| `regenerate-page.yml` | `houou_seat_issue` | 22秒・32秒（97回） | `target_page: houou_pages`・`dry_run` を真 |
| `mark-issue-events.yml` | `mark` | 21秒・31秒（21回） | `apply` を偽。`issue` は閉じている issue の番号 |
| `check-wayhome.yml` | `prev`・`check` | `prev` 21秒・26秒、`check` 77秒・93秒（run-daily の各8回） | `dry_run` を真 |
| `sync-birthday-calendar.yml` | `sync` | 82秒・100秒（run-daily の8回） | `apply` を偽 |

- `check` と `sync` は1分を超えるジョブの見本として入れた。1コアで遅くなっても、課金の分数が今の3倍を超えなければ安い
- `houou_seat_issue` は `github.ref` が cloudflare でないか `dry_run` が真なら issue に書かない（`regenerate-page.yml` のジョブ `houou_seat_issue` の `dry-run`）
- 呼ばれ方: `regenerate-page.yml` は fetch-youtube・import-houou-ampai・regenerate-saikyo・update-live-channel・update-sns-book・run-daily（logpage）から、`check-wayhome.yml`・`sync-birthday-calendar.yml` は run-daily から `workflow_call` で呼ばれる。`mark-issue-events.yml` は issue の closed・reopened で動く（2026-12-22 に cloudflare を検索して確かめた）
- 2026-12-20 の「案4 は入れない」（短いジョブを前のジョブにまとめない。docs/decisions/automation.md の CHAT-1220-WKP-72 の節）には触れない。ジョブの分け方・権限・Secret の渡し方は変えない
- docs/decisions・docs/notes・docs/logs に `ubuntu-slim` を検討した記録は無い（2026-12-22 に cloudflare を検索）

## 手順
1. 上の表のジョブ5つの `runs-on` だけを `ubuntu-slim` に変える。それぞれを作業ブランチで3回ずつ、表の「書かない手動実行」で動かし、ジョブごとの所要（秒）・課金の分数・結論を、run の URL とともに表に書く。段ごとの所要も取り、遅くなった段があれば書く。失敗したら、足りない道具か、版の違いか、権限かを切り分ける
2. `.github/workflows/` のすべてのジョブ（`uses:` で呼ぶだけのジョブを除く）を表にする。列: ワークフロー・ジョブ・直近7日（締まった日）の回数・所要の中央値と最大・課金の分数・移せるか・理由・移したときの1か月の減る額の見込み。所要の伸びは手順1の実測の倍率を当てる。次は「移さない」に入れる: `check-assets.yml` の `check`、`regenerate-page.yml` の `regenerate`（CPU を使うため）、最大が10分を超えるジョブ（15分で打ち切られるため）。`research-candidates.yml` の `research` は、この週の最大が約12分だったので、15分で打ち切られたときに書きかけの行がどう残るかを `scripts/research_candidates.py` で読んで書く（移すかは次の指示で決める）
3. `docs/notes/github-actions.md` に、ランナーの選び方（`ubuntu-slim` を使う条件と使わない条件）を短い1項で足す

## 止まる条件
- #564 に他セッションの着手中コメントがある（完了のコメントが付いたものは除く）
- 未マージの work/ ブランチが、上の4つのワークフローの同じジョブを変えている（重なるジョブだけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
- `runs-on` のほかに、ジョブの分け方・権限・Secret を変えないと動かないジョブがある（そのジョブは `ubuntu-latest` に戻し、理由を報告に書いて進む。5つともなら止まる）
- 手動実行で、issue・カレンダー・シート・生成物のどれかに書き込みが起きる形しか無い
- 外のサイト・API への一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 差分に入れてよいのは、上の4つのワークフロー・`docs/notes/github-actions.md`・docs/logs・docs/decisions だけ。ほかを変える必要が出たら止まる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、(1) この4つをマージしてよいか (2) 手順2の表のうちどこまで移すか、を減る額の見込みとともに書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-WKP-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 「指示」欄の末尾は指示文の最後の行と一致した。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）に欠けは無い
- 同じ Chat-Ref のコミットは0件（`git log --all --grep`）。`WKP` は続きの系列で、直前は CHAT-1222-WKP-78
- #564 は open。最後のコメントが他セッションの着手中だった（2026-12-22T15:37:14Z、完了のコメントは無い）: https://github.com/retroeater/mj/issues/564#issuecomment-7957050832
  - CHAT-1222-SLM-01「Actions の短いジョブを `ubuntu-slim` で動かせるか試し、動くものを作業ブランチで切り替える」。ブランチ work/1222-slm、マージは判断待ちで止まる指示
  - work/1222-slm は 15:38:17Z に「ci: try ubuntu-slim on two short jobs (#564)」（aa1ab8f3d4）を push していて、作業が進んでいる
- 止まる条件の1つ目（#564 に他セッションの着手中コメントがある）に当たるので、ワークフロー・docs/notes は変えず、手動実行もせずに止まった。#564 に着手中コメントは書いていない
- 前提「docs/logs に `ubuntu-slim` を検討した記録は無い」は、cloudflare についてはそのとおりだが、work/1222-slm のログ（未マージ）に記録がある

2つの指示の重なり（SLM-01 のログの `## 指示` と比べた）:

| この指示の内容 | SLM-01 |
|---|---|
| `houou_seat_issue`・`mark`・`check-wayhome` の `prev` | 候補に入っている（重なる） |
| `check-wayhome` の `check`・`sync-birthday-calendar` の `sync`（1分を超える見本） | 入っていない |
| 手順2 の全ジョブの表・`research` が15分で打ち切られたときの調べ | 入っていない（SLM-01 は候補 17ジョブの表） |
| 手順3 の docs/notes/github-actions.md のランナーの選び方 | 入っている（重なる） |
| 各ジョブを3回ずつ動かして測る | 1回ずつ |

- 平野さんの決定の書き方も2つで違う: この指示は「軽いジョブを `ubuntu-slim` に移す案を採る」、SLM-01 は「短いジョブを `ubuntu-slim` へ移すを検討する」

## 報告

- 状態: 判断待ち
- ブランチ: work/1223-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-WKP-79.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-wkp
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #564（コメントは書いていない）
- 判断が必要なこと:
  - 着手せずに止まった。同じ論点の CHAT-1222-SLM-01（work/1222-slm）が #564 で作業中で、止まる条件の1つ目に当たる。どう進めるか
    - 案A（推し）: SLM-01 の結果を待ち、SLM-01 に無い分だけを続きの指示にする（`check-wayhome` の `check`・`sync-birthday-calendar` の `sync` の実測、全ジョブの表、`research` の打ち切りの調べ）。同じジョブを2つのブランチで変えずに済み、表の倍率に SLM-01 の実測も使える
    - 案B: SLM-01 を止めて、この指示を新しい Chat-Ref で出し直す。SLM-01 は切り替えのコミットを push 済みなので、その扱いも決める必要がある
  - 平野さんの決定は「移す案を採る」（この指示）と「検討する」（SLM-01）のどちらか
- 未確認の項目: 手順1〜3 はすべて未実施（`ubuntu-slim` の所要・道具・料金の原文も確かめていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md
