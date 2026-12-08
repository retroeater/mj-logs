# CHAT-1208-MAP-07

- 着手日時: 2026-12-08
- 対象issue: なし（docs/notes/google-cloud.md の未確認の行）
- ブランチ: work/1208-map-quota
- 着手時HEAD: 15451b7fdd

## 指示

【Claude作成】Claude Code 向け指示：Resolution API の呼び出しが Places の SearchTextRequest の1日の割り当てに数えられるかを、run のログと割り当ての画面の数で判定する Chat-Ref: CHAT-1208-MAP-07 マージ: ドキュメントのみ（docs/notes・ログ・docs/decisions）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-map-quota を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-map-quota の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-map-quota を使う（work/1208-map・work/1208-map-uikit・work/1208-map-close はマージ済みのため、別の名前にする）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
docs/notes/google-cloud.md「割り当て（Places API (New)）」の未確認の行（Resolution API〈mode resolve〉の呼び出しが SearchTextRequest の1日の行に数えられるか）を、平野さんが見た割り当ての画面の数と、同じ期間の run のログの呼び出しの数を突き合わせて判定し、文書を直す。コード・ワークフローは変えず、API も呼ばない。
決定（2026-12-08、平野さん）

* SearchTextRequest の判定を行う

前提（チャット側。平野さんの決定ではない）

* 平野さんが見た画面（チャット側が画面の写真で読んだ値。2026-12-08 9:19 JST にチャットへ送られた。撮ったのはその少し前）: SearchTextRequest per day は値 1,000・現在の使用量 8（0.8%）、SearchTextRequest per minute は値 600・使用量 0、SearchTextRequest per minute per user は無制限
* Resolution API を呼んだ回数と時刻（ログにこう書いてある。実物で確かめる）: CHAT-1208-MAP-02 が4リクエスト（2026-12-07 16:52:57 UTC に2、16:56:12 UTC に2）、CHAT-1208-MAP-03 が1リクエスト（18:14:24 UTC）、CHAT-1208-MAP-04 が1リクエスト（22:44:16 UTC）。合わせて6リクエスト。どれも resolveMapsUrls か resolveNames で、Text Search（`searchText`）は呼んでいない見込み（要確認）
* 1日の割り当ての区切り（使用量が0に戻る時刻）は、太平洋時間の0時（2026-12-07 08:00 UTC＝17:00 JST）の見込み（要確認。公式の文書で確かめる）。そうなら、上の6リクエストと、2026-12-08 の朝の変換（run-daily の mode all）は同じ1日に入る
* 判定の考え方（チャット側の案。実物に合わせて変えてよい）: 区切りの時刻から画面を見た時刻までに、ワークフローが Text Search（`Places.find()`）を呼んだ回数を N とする。N ＝ 8 なら「Resolution は SearchTextRequest に数えられない」、N ＝ 2 なら「数えられる」、どちらでもなければ「判定できない」
* Text Search を呼ぶのは `scripts/convert_x_posts.py` の mode all・stations など（mode closed は Place Details で別の行）。run のログに Places を呼んだ回数が出ているかは、チャット側は見ていない（要確認。出ていなければ、変換した投稿の数など、回数を導ける出力から数え、導き方を書く）

手順

1. 1日の割り当ての区切りの時刻を公式の文書で確かめ、根拠の URL と最終更新日をログの `## 経過` に書く（確かめられなければ「未確認」と書き、太平洋時間の0時を仮に置いて進める）
2. 区切りの時刻から 2026-12-08 00:19 UTC（9:19 JST）までに動いた、Places を呼びうる run（`convert-x-posts.yml` の手動実行と、それを呼ぶ run-daily・run-monthly。ほかに `GOOGLE_PLACES_API_KEY` を渡すワークフローがあればそれも）を全部挙げ、run ごとに番号・契機・ブランチ・開始の時刻（UTC）・mode・Text Search を呼んだ回数・Place Details を呼んだ回数・Resolution を呼んだ回数を表にしてログに書く（回数の根拠にした run のログの行を引用する）
3. 上の表の Text Search の合計 N と Resolution の合計を、画面の使用量 8 と突き合わせて判定し（数えられる・数えられない・判定できない）、docs/notes/google-cloud.md の未確認の行を結果に合わせて直す（判定できたら、確かめた日と根拠のログを書く。判定できなければ未確認のまま、分かった数と、決め手になる確かめ方の案を書く）。docs/decisions/operations.md に見出し `## 2026-12-08（CHAT-1208-MAP-07）` で上の「決定」を書く

止まる条件

* 差分が docs/notes/google-cloud.md・docs/decisions/・docs/logs/ のほかに出る（ほかの docs・コードの食い違いを見つけても直さず、報告に書く）
* 前提の食い違い（Resolution の回数・時刻、区切りの時刻、run のログに回数が出ていない）では止まらず、実物の値で進めて報告に書く
* 判定できないときも止まらない（完了にして、「判断が必要なこと」に、決め手になる確かめ方の案〈例: 平野さんが画面を見る → mode resolve を決まった回数だけ動かす → もう一度見る〉を書く）
* 未マージの work/ ブランチが docs/notes/google-cloud.md の同じ節・docs/decisions/operations.md の同じ節を変えている、または取り込みで衝突する（末尾の追記どうしなど、両方の変更が両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MAP-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 15451b7f）: https://github.com/retroeater/mj-logs/tree/main/guide/15451b7f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/15451b7f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5f222e2d.md
