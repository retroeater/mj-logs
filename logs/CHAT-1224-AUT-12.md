# CHAT-1224-AUT-12

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1224-aut
- 着手時HEAD: 19470f64ad

## 指示

【Claude作成】Claude Code 向け指示：本番ビルドの見回りの無駄な10分待ちを無くし、外のページの取得を一時的な接続の失敗で1回やり直す

Chat-Ref: CHAT-1224-AUT-12

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-aut を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-aut の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-aut を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-24 04:00 JST の run-daily（run 51413361502）で見つかった2つを直す。毎朝の無駄な待ちと、一時的な失敗で朝の報告の1節が欠けることを無くす。

### 決定
- なし（今日の実行で見つかった不具合の直し）

### 前提（チャット側。平野さんの決定ではない）
- ジョブ `builds / patrol` が約13分かかった。未完として上限の600秒まで待った相手は、X API の残高の記録（`docs/x-credits/balance.csv` だけの push、#817）で、docs だけの push にはビルドが付かない。`scripts/check_bot_builds.py` の `CHECK_RUN_GRACE` のコメントは「docs だけの push は毎月の本」としているが、毎朝できるようになった。直さないと、毎朝10分（月約300分）の使用量と、morning.md の書き出しの遅れが続く見込み
- ジョブ `xcyber / fetch` は、changelog の取得が `gaierror`（名前解決の失敗）で落ち、11節が「取得できず」になった。同じジョブのほかの取得は通っている。この取得にはやり直しが無い
- 同じ見回りが、12-23 の bot のコミット 4197281bb の本番ビルドの失敗を知らせた。後の push のビルドは成功しているので、本番は直っている。知らせる作りは変えない

## 手順
1. 上の前提をジョブのログで確かめ、同じ論点の open issue と未マージの work/ ブランチとの重なりを見る（起票は要らない）
2. 見回りが、ビルドの付かない push（変わったファイルがすべて Build watch paths の Exclude に入るもの。docs/notes/cloudflare.md）を待たないようにする。ビルドが付くはずの push を待つ・失敗を知らせる動きは変えない。変わったファイルを確かめられないときは、今までどおり待つ
3. `fetch_claude_changelog.py`・`fetch_claude_blog.py`・`fetch_threat_feeds.py` の取得を、接続の失敗と HTTP 5xx・429 のときだけ、少し待って1回やり直すようにする（共通にできる形があれば使う）。4xx・転送・形の変化ではやり直さない。`fetch_threat_feeds.py` の全体の時間の上限と、ジョブの `timeout-minutes` の内に収める。やり直したことはログに出すが、公開される所に情報源の名前・URL は出さない

どちらもテストを足し（直す前のコードで落ちることを確かめる）、当たる説明の文書を合わせる（規則は足さない）。作業ブランチで、見回りの dry-run（`check-build-failure.yml`。12-24 の朝の期間を含める）と、`fetch-cyber-forecast.yml` の手動実行をそれぞれ行って確かめる。X API を呼ぶ手動実行は、必要なときの1回までにする。

## 止まる条件
- 前提が食い違う、同じ論点の issue がある、他セッションの着手中コメントがある
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 見回りの dry-run で、前の作りなら見つかる失敗が見つからなくなる
- 新しい Secret・権限・ワークフロー・依存が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「未確認の項目」に、翌朝の本番で見るものを書く
- #816 に、12-24 の朝の本番で17節に5件が出て、7・10・12・16節も今までどおり出たこと（チャット側が確かめた。run 51413361502。11節は上の接続の失敗）をコメントし、issue を閉じる（状況のラベルがあれば外す）。情報源の名前は書かない
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-AUT-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4a89d7f9.md
