# CHAT-1223-XPI-01

- 着手日時: 2026-12-23
- 対象issue: #803（起票）、関係 #724・#792
- ブランチ: work/1223-xpi
- 着手時HEAD: c2ac3526f6663e5cf90b35f9413ed3fb175ade29

## 指示

【Claude作成】Claude Code 向け指示：X の自己紹介欄のリンクから、SNS ブックの YouTube・note の空欄の候補を作る
Chat-Ref: CHAT-1223-XPI-01
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-xpi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-xpi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
連盟プロ本人が X の自己紹介欄・プロフィールのリンクに載せている YouTube・note を拾い、SNS ブック【2】の空欄を埋める候補として R_候補 の「候補」タブに出す。値は月次の取得で【5】X数値に既にあるので、X API は呼ばない。
決定（2026-12-23、平野さん）

* X API を使う改善案20個への採否（番号はチャットで出した案の番号）。着手は 1 と 4 から
   * 採用: 1 自己紹介欄のリンクから YouTube・note の空欄を埋める／3 AI 検索で SNS の質問に答える／4 ryoei.pro に触れた投稿を朝の報告に出す（@retroeater・「平野良栄」等のエゴサーチも含める）／5 告知投稿の効果を月次で記録する／6 X の費用を月1回の費用の表に自動で入れる／14 表示名・自己紹介の変化を月次で知らせる
   * 却下: 2 X の表示名を /pro/ の検索に使う・10 個別ページから固定ポストへのリンク・15 放送対局の当日の告知投稿へのリンク（X の表示名・固定ポストはよく変わるので信頼していない。麻雀プロは直近の告知を載せがち）
   * 却下: 7 優勝者の投稿へのリンク（恣意性を入れたくない。ポストの無い人・載せたくない人もいる）
   * 却下: 13 優勝した月のフォロワー増（フォロワー数が正義、のようにしたくない）
   * 却下: 16 飲食店ログの投稿者を増やす・17 連盟公式のフォロー先から X が未登録の選手を探す・18 大会名の投稿数・19 選手のスペースの予定
   * 保留: 8 連盟公式の投稿を毎朝読む・11 「今日の一問」のヒントに X を使う・12 個別ページから /pro/sns/ へのリンク・20 アイコンやアカウント名の変更の即時の受け取り

前提（チャット側。平野さんの決定ではない）

* チャット側の判断:
   * 既存の仕組みに載せる。候補は R_候補 の「候補」タブに種別 G の行で足し、平野さんが「採用」にした行だけを、今の毎朝の更新が【2】の空欄に写す（docs/notes/research-candidates.md「G の照合」、docs/notes/sns-book.md「毎日の更新」）。【2】には直接書かない
   * Claude API・X API は呼ばない。増える費用は無い（YouTube Data API は今の割り当ての内）
   * 対象は、【5】の状態が「取得済み」で、【5】の X が今の【2】の X と同じで、【2】の YouTube か note が空欄の連盟プロ。「-」の欄は対象にしない
   * リンク集のサービス（lit.link・Linktree など）の先は開かない。短縮 URL は【5】の `entities` にある展開済みの URL で読む
   * 確度の決まりは緩めない。YouTube は今の `youtube_verdict()` の照合を通す。note は公式の API が無いので「未照合」とし、備考に「本人の X のプロフィールにリンクがある」と書く
   * 同じ人・同じ SNS・同じ ID の行が候補タブに既にあれば（状態を問わず）足さない
   * 起動は手動だけにし、月次の自動起動につなぐかは件数を見てから決める。新しいワークフローは作らず、既存のワークフローの入力で足りるか見て選ぶ
* 【5】の自己紹介・URL の値と、候補の一覧（名前・ID）はログ・issue に書かず、件数と run の番号だけを書く（docs/decisions/sns.md の CHAT-1222-SNR-16・SNR-18 の節）
* 空欄の人数と、リンクを載せている人数は未確認。手順2の dry-run で初めて分かる

手順

1. 同じ目的の issue と未マージの work/ ブランチが無いことを確かめ、無ければ issue を1件起票して（関係: #724・#792）着手中のコメントを残す。【5】の文・印の項目（`url`・`entities`・`description`）から YouTube・note のリンクを拾い、候補の行を作る処理を足す。既定は dry-run（シートに書かない）。リンクの読み取り・対象の絞り込み・重複の除外のテストを入れ、確かめる対象を外すと落ちることも確かめる
2. 作業ブランチで dry-run を手動実行し、SNS ごとに「空欄の人数・リンクのある人数・候補になる数（照合済み／未照合の理由ごと）・除いた数（ID の形が読めない、ほかの人と同じ ID、既に行がある）」を報告する。候補が 1〜100 件なら、マージ条件を確かめてマージする
3. マージの後、cloudflare で書く実行を1回だけ行い、書いた行の数が dry-run の候補の数と合うことを確かめる。docs/notes/research-candidates.md と docs/notes/github-actions.md の説明も実物に合わせて直す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 同じ目的の issue・未マージの work/ ブランチ、または他セッションの着手中コメントがある
* 【5】に `url`・`entities`・`description` の列が無い、または取得済みの人の大半で空になっている
* dry-run の候補が 0 件、または 100 件を超えた（マージも書く実行もせず、件数の内訳を書いて止まる）
* X API・Claude API を呼ばないと作れないと分かった
* 書く実行の行の数が、dry-run の候補の数と違う（消さずに、差の理由を書いて報告する）
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* 上の採否の一覧を docs/decisions/automation.md に足す
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-XPI-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットと `XPI` の重複は0件（浅いクローンを全履歴にしてから確認）。雛形の行の欠けは無し
- 同じ目的の open の issue・未マージの work/ ブランチは無し（#724 は closed で、経緯の参照だけ）。#803 を起票し、着手中のコメントを残した
- 「止めるもの」（docs/notes/branch-operations.md）に当たる変更は無し

### 作ったもの

- `scripts/research_candidates.py` の種別 G に `--source x_profile` を足した。ワークフローは新しく作らず、`research-candidates.yml` の入力 `source` の選択肢に `x_profile` を足した。Claude API・X API は呼ばない。既定は dry-run
- 実行サマリは件数だけ（名前・ID・リンクは出さない）。100件を超えたら dry-run でも終了コード 1、書いた後の行の増え方が候補の数と違っても終了コード 1
- 未マージの work/1223-cap（CHAT-1223-CAP-01）が `research-candidates.yml`（kind・targets の入力、冒頭のコメントなど）、github-actions.md の一覧の同じワークフローの行、research-candidates.md の「部品」の表を変えている。私の変更は `source` の入力・種別の表の G の行・新しい節・「ワークフローを手動実行するとき」に置き、同じ箇所を変えない形にした。最初のコミットは一覧の同じ行とコメントの隣を変えていたので、9636af35f0 で移した
- work/1221-snr-agg・work/1222-snr-lastpost は `fetch_x_metrics.py` を変えているが、この指示では読む（import する）だけで変えていない

### 検証

- テスト: Python は `scripts/tests/` を4つに分けて並行に回し、4,121件が成功（skip 1）。JS は 439件が成功。レビュー後の直しの後は `test_research_candidates.py` 158件が成功し、レビュー役が全体 4,125件の成功を確かめた
- 確かめる対象を外すと落ちるか: 判定を1つずつ外した12通り（状態・X の一致・「プロ」だけ・空欄だけ・重複の除外・ほかの人の ID・自己紹介のリンク・API のエラー・100件・dry-run・ホストの判定など）で、すべてテストが落ちた。外さない版は成功
- check-assets.yml の手動実行 run 51219165744（a01a1625）が success。その後は origin/cloudflare の取り込み（衝突なし）だけ

### 自己レビュー（サブエージェント、2回。どちらも要修正なし）

| 指摘 | 扱い |
|---|---|
| 消えたハンドルが、採用しても写らない候補になる | 直した（a01a1625）。「チャンネルが無い」として除き、数える |
| 記事のリンクが先にあると、note のプロフィールへのリンクが残らない | 直した（a01a1625） |
| 100件超えの docs の記述が dry-run と合わない | 直した（a01a1625）。dry-run でも止める |
| 見出しの不一致・キー無しの停止に検査が無い／集計の単位が混ざる／書いた行の数の違いで終了コードが 0 | 直した（a01a1625） |
| x_profile で使わない `X_BEARER_TOKEN`・Claude のキーも環境変数に渡る | 見送り。コードは使わない（X のトークンは空で渡す）。work/1223-cap が隣の行を変えているため |

### dry-run（run 51219694556、作業ブランチ 0a9fc3de6e、success）

シートを使う実行（ほかのセッションの regenerate-page・update-live-channel・research-candidates）が無くなってから起動した。
queued のまま残る run 47899610594 は、GitHub 側の不具合として決着済みなので数えない。

【5】X数値: 857行、取得済み 853人。空でない人は 自己紹介（`description`）834・プロフィールのURL（`url`）240・`entities` 302。

| 件数 | note | YouTube |
|---|---|---|
| 空欄の人（連盟プロ） | 892 | 1013 |
| うち対象（取得済み・X が一致） | 654 | 772 |
| リンクのある人 | 5 | 13 |
| 候補: 照合済み | 0 | 0 |
| 候補: 未照合 | 3 | 5 |
| 除いた: ID の形が読めない（リンクの数） | 0 | 6 |
| 除いた: チャンネルが無い | 0 | 1 |
| 除いた: ほかの人と同じ ID | 2 | 0 |
| 除いた: 候補タブに行がある | 0 | 1 |

- 候補は計8件（1〜100件の内）。YouTube Data API は7回
- 未照合の理由: note の3件はどれも記事・マガジンへのリンク（ほかの人の note のこともある）、YouTube の5件はどれも「題に名前が無い」

### 止まった理由

止まる条件「【5】に `url`・`entities`・`description` の列が無い、または取得済みの人の大半で空になっている」に、列ごとに読むと `url`（853人中 613人が空）と `entities`（551人が空）が当たる。
列は3つともあり、`description` は 98% に値がある。リンクを載せていない人は `url`・`entities` が空になるので、取得の漏れではなく、リンクの無い人が多いだけの見込み（推定。リンクがあるのに `entities` が空の人がいないかは数えていない）。
条件の読み方を Code が緩めるとマージと書く実行に進むので、進めずに止まった。書く実行はしていない。

### 「マージ可」の受け取り

- 2026-12-23 11:56 JST、同じセッションで「マージ可 CHAT-1223-XPI-01」を受け取った
- origin/cloudflare の取り込みで `docs/decisions/automation.md` の末尾の追記どうしが衝突した。両方の節を中身を変えずに残し、`## 2026-12-23（CHAT-1223-AUT-05、改善案の4番）` → `## 2026-12-23（CHAT-1223-XPI-01、#803）` の順に並べた。衝突の印は0件
- 取り込み後のテスト: Python 4,166件（4つに分けて並行）・JS 444件がすべて成功。check-assets.yml の手動実行 run 51232890609（c07f16ff）が success

### マージと書く実行

- cloudflare へ push した範囲: `0c27379a3a..c07f16ff97`（作業ブランチの先頭が cloudflare の子孫であることを確かめてから）。Workers Builds の check-run は success
- シートを使う実行が無いことを見て、cloudflare で書く実行を1回だけ行った: run 51233083542、success。候補8件（note 3・YouTube 5、すべて未照合）を書き、読み直した行の増え方も8行で、dry-run（run 51219694556）の8件と一致。件数の内訳も dry-run と同じ
- docs/notes/research-candidates.md・github-actions.md の説明はマージに入れてあり、実物と合っている

## 報告

- 状態: 完了
- ブランチ: work/1223-xpi
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-XPI-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-xpi
- 確認用URL: なし（ページ・生成物は変えていない）
- マージ: 済（c07f16ff97、範囲 `0c27379a3a..c07f16ff97`）
- issue: #803（起票、open。候補8件の採否と、月次の自動起動につなぐかを残した）
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - リンクがあるのに `entities` が空の人がいるか（いれば候補が少なめに出ている）。件数を足す処理を入れれば dry-run で分かる
  - 仮置き: 2人以上が同じ ID を載せていれば、照合済みの人のほかは除く／ほかの案: 全員を未照合で出す／戻し方: `x_profile_candidates()` の判定を外す（今回 note で2件）
  - 仮置き: 消えたチャンネルは行にせず数だけ出す／ほかの案: 未照合で出す／戻し方: 同じ関数の `YOUTUBE_GONE_NOTE` の判定を外す（今回1件）
  - 仮置き: 状態「取得済み(アカウント名の変更)」の人は対象にしない（指示文の「取得済み」のとおり）／ほかの案: 含める／戻し方: `x_profile_targets()` の状態の判定を `fxm.VALUE_STATES` にする
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md
