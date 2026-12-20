# CHAT-1221-MDW-01

- 着手日時: 2026-12-21
- 対象issue: #754
- ブランチ: work/1221-mdw
- 着手時HEAD: c89eaa0f30

## 指示

【Claude作成】Claude Code 向け指示：朝の報告（2026-12-21）のフォロー1件を #754 にコメントする（Mつくの2ページが本番の再生成で飛ばされ続けている）

Chat-Ref: CHAT-1221-MDW-01

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-mdw を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-mdw の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで新しく作る。work/1221-mdw を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

朝の報告で見つけた1件（本番のページの再生成で Mつくの2ページが飛ばされ続けている）を issue に残し、担当の系列（SNU）へ渡す。コードも文書もシートも変えない。変更の範囲は docs/logs と docs/decisions/ のみ。

### 決定

- 朝の報告のフォローは issue への追記（無ければ新規起票、ラベルなし）で渡す（2026-10-15、平野さん。docs/decisions/operations.md〈節の見出しは要確認〉）
- #754 の案2: SNS ブック【3】画像取得のその人の行の「X画像URL」を平野さんが消し、毎日の更新に取り直させる。2人で試してから残りを行う。2026-12-20 に小山剛志・馬場裕一の2人の分を消した（2026-12-20、平野さん。docs/decisions/saikyo.md、CHAT-1220-SNU-21 で記録）

### 前提（チャット側。平野さんの決定ではない）

- 次の run が「生成に失敗したページを飛ばしました: mtsuku, mtsuku_episodes」で failure になった（mj-logs の actions/morning.md、2026-12-21 04:22 JST の書き出し）
  - 50644696178（regenerate-page、push・cloudflare、2026-12-21 00:35 JST）
  - 50647074094（regenerate-page、workflow_dispatch・work/1221-srv、00:57。CHAT-1221-SRV-76 のログは「SNS ブックに写真の URL の無い人がいるデータの誤り」と書いている）
  - 50660191347（run-weekly、workflow_dispatch・cloudflare、03:00）
- origin/cloudflare（c89eaa0f）の `scripts/lib/mtsuku.py` の `prepare()` は、`wayhome.photo_problems()` が返す「写真が読めない人」があると生成を止める、とチャット側は読んだ
- 見立て: 12/20 に【3】の X画像URL を消した2人の分が空のまま（毎日の更新がまだ取り直していない）で、Mつくが止まっている（要確認。飛ばした理由の人が #754 の2人かは確かめていない）。2026-12-21 の run-daily（50666648885）は success だった
- 平野さんは今日、#754 の2人の取り直しを確かめ、問題が無ければ残り 24 人の X画像URL を消す予定（カレンダーの予定）。見立てどおりなら、消した人の数だけ Mつくなどが止まる日が続くおそれがある

## 手順

1. #754（クローズ済みを含む同じ趣旨の issue も）と、直近7日のコメントを検索する。同じ趣旨の人か Code のコメントがあれば、足さずに止まって報告する。#754 に他セッションの着手中コメントがあっても止まる。#754 の題・中身がこの件と無関係と判断したら、新規起票（ラベルなし）に切り替える
2. 確かめる（読むだけ。シート・ワークフローは動かさない）
   - 上の3つの run のジョブのサマリ（飛ばした理由）。止まった理由が「写真が読めない人」か、その人が #754 で X画像URL を消した2人か（ログ・コメントには「#754 の2人か否か」と件数だけを書く）
   - 2026-12-21 の run-daily（50666648885）で、SNS ブックの毎日の更新がその2人の X画像URL を取り直したか（サマリ・ログで分かる範囲。分からなければ「分からない」と書く）
   - X画像URL が空の人について、Mつく以外のページの生成（最強戦 saikyo/ など）が止まるか・名前の頭の1字で出すか（コードを読んで分かる範囲）
3. #754 にコメントする。文面は「【朝の報告からのフォロー（CHAT-1221-MDW-01、2026-12-21）】」で始め、事実（run の ID を含む）・手順2の結果・頼むこと・「返事はこの issue に。朝のチャットは追わない」を書き、末尾に `Chat-Ref:` の行を入れる
   - 頼むこと（SNU の系列へ）: (1) 残り 24 人の X画像URL を消す前に、空の間に Mつくが止まる件をどう扱うかを決める（取り直しを待つ・止めずに頭の1字で出すよう直す、など）。(2) 2人の取り直しが済んで Mつくが生成されたかを確かめる

## 止まる条件

- 前提が実物と食い違う（違いを報告に書く。飛ばした理由が写真でない・#754 の2人でないときは、そのとおりにコメントへ書いて進めてよい）
- #754 に他セッションの着手中コメントがある
- コード・ワークフロー・設定・シートを変えないと進められない
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- コメントした（または起票した）issue の番号と題を `## 報告` に書き、CLAUDE.md「作業ログ」節のとおりに仕上げて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-MDW-01.md?v=<SHA> だけ）で書く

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

ガイド文書（この版を写した時点の最新、mj bfba9e42）: https://github.com/retroeater/mj-logs/tree/main/guide/bfba9e42

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bfba9e42/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c89eaa0f.md
