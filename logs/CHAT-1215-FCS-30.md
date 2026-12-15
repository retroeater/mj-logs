# CHAT-1215-FCS-30

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-post

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の X の投稿を docs に記録する（docs だけ、#758）
Chat-Ref: CHAT-1215-FCS-30
マージ: ドキュメントのみ（docs/notes/page-announcement.md・docs/decisions/houou.md・ログ。規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-post を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-15 に平野さんが X に投稿した昇降級予測の告知を、docs/notes/page-announcement.md の「実例」の表（CHAT-1215-FCS-23 で「投稿 2026-12-15 18:00 の予定」と書いた行）と docs/decisions/houou.md に記録する。

### 決定（2026-12-15、平野さん）
- 昇降級予測の告知は 2026-12-15 12:00 に投稿した（予約投稿。18:00 の予定から変えた）: https://x.com/retroeater/status/2132672007808680067
- 投稿文（平野さんが入力したとおり。スクショ1枚〈第43期後期 C2 第4節終了時点の表の上の方〉を添付）:

```
鳳凰戦「昇降級予測」を公開しました。
https://ryoei.pro/houou/forecast/

「第4節終了時点48人中13位+49.3、昇級ボーダー8位+79.3、からの昇級確率ってどれくらいなんだろう…？」

ふと気になって、過去20年分のデータで100万回ほどシミュレーションしてみました。

あくまで目安としてお楽しみください…！
```

### 前提（チャット側。平野さんの決定ではない）
- 実例の表の昇降級予測の行の「投稿 2026-12-15 18:00 の予定」を、投稿の URL と時刻に置き換える。投稿文は表に入れず、docs/decisions/houou.md の FCS-23 の節に追記する（表の書き方が投稿文を入れる形なら、それに合わせてよい）
- 投稿の数字（13位 +49.3・8位 +79.3）は平野さんの投稿の文で、ページの数ではないので確かめない

## 手順
1. #758 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 上の2か所を直す。テストと公開対象の検査（check）を回し、ブランチの差が docs だけであることを確かめて cloudflare にマージする
3. #758 に投稿の URL をコメントする（#758 は閉じない）

## 止まる条件
- #758 が Open でない、または他のセッションの着手中のコメントがある
- docs/notes/page-announcement.md に昇降級予測の行が無い、または内容が食い違う
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- ブランチの差が docs/（docs/notes/page-announcement.md・docs/decisions/houou.md・docs/logs/）のほかに及ぶ
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-30.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj abbb0ec1）: https://github.com/retroeater/mj-logs/tree/main/guide/abbb0ec1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/abbb0ec1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
