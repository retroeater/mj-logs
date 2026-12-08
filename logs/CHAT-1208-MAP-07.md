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

## 経過

### 着手前の確かめ

- 0: このログの `## 指示` 欄の末尾は、指示文の最後の行と一致した
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない。同じ Chat-Ref のコミットは無い
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも work/1208-map-quota は無かったので `git checkout -b work/1208-map-quota origin/cloudflare`（15451b7fdd）
- 未マージの work/ ブランチで docs/notes/google-cloud.md を変えているものは無い。docs/decisions/operations.md は work/1208-gdv-rules が末尾に `## 2026-12-08（CHAT-1208-GDV-05）` を足している（同じ節ではない。末尾の追記どうし）

### 手順1: 1日の割り当ての区切り

| 分かったこと | 根拠（URL・最終更新） |
|---|---|
| 「For per-day quotas, the time period resets at midnight Pacific Time.」 | https://cloud.google.com/docs/quotas/overview （Last updated 2026-12-03 UTC） |
| 割り当ての画面の「Current usage」は、1日の割り当てでは「The total usage so far in the current day, according to Pacific Time」 | https://cloud.google.com/docs/quotas/view-manage （Last updated 2026-12-03 UTC） |

- 2026-12-07 の太平洋時間は標準時（UTC−8。夏時間は 2026-11-01 に終わっている）なので、区切りは **2026-12-07 08:00 UTC（17:00 JST）**。前提の見込みと一致した。画面を見た 2026-12-08 00:19 UTC ごろは同じ1日（太平洋時間の 2026-12-07）の中
- Places API (New) の usage-and-billing（https://developers.google.com/maps/documentation/places/web-service/usage-and-billing 、2026-11-19）・Maps の FAQ（2026-11-19）には区切りの時刻の記載は無かった

### 手順2: 期間中の run

- Places を呼ぶのは `scripts/convert_x_posts.py` だけ（`places.googleapis.com`・Resolution の呼び出しを持つスクリプトはほかに無い）。`GOOGLE_PLACES_API_KEY` を渡すワークフローは `convert-x-posts.yml`・`run-daily.yml`（xconvert）・`run-monthly.yml`（closed）だけ
- 3つのワークフローの run を 2026-12-07 07:00〜2026-12-08 01:00 UTC の作成で取った（REST の `actions/workflows/<名前>/runs?created=…`）。区切り（08:00 UTC）から 00:19 UTC までに入るのは下の11件（run-monthly は0件）。どれも success
- 回数の根拠: Text Search は実行サマリの行「Places の呼び出し N回（Text Search N、…）」（`places_line()`。`Places._call` が呼んだ回数を path ごとに数える）、予定だけの run は「Places 最大 0回」。Resolution は「呼んだ要求: N回（…）」（`run_resolve()`）。Place Details（mode closed の「Place Details を N回呼んだ」）の行はどの run にも無い

| run | 契機 | ブランチ | 開始（UTC） | mode | Text Search | Place Details | Resolution | 根拠の行（ジョブのログ） |
|---|---|---|---|---|---|---|---|---|
| 47871800725 | 手動（CHAT-1208-MAP-02） | work/1208-map | 2026-12-07 16:52:30 | resolve | 0 | 0 | 2 | `16:52:57 - 呼んだ要求: 2回（resolveMapsUrls 1件 2026-12-07 16:52:57 UTC・resolveNames 1件 2026-12-07 16:52:57 UTC）` |
| 47872049894 | 手動（MAP-02） | work/1208-map | 16:53:44 | resolve | 0 | 0 | 0 | `- 予定: Resolution API を 0回（対象なし。上限 150回）` |
| 47872265932 | 手動（MAP-02） | work/1208-map | 16:54:49 | resolve | 0 | 0 | 0 | 同上 |
| 47872464405 | 手動（MAP-02） | work/1208-map | 16:55:46 | resolve | 0 | 0 | 2 | `16:56:12 - 呼んだ要求: 2回（resolveNames 15件 2026-12-07 16:56:12 UTC・resolveNames 20件 2026-12-07 16:56:12 UTC）` |
| 47880826854 | 手動（MAP-03） | work/1208-map | 17:36:35 | resolve（dry_run） | 0 | 0 | 0 | `- 予定: Resolution API（resolveMapsUrls）を 0回（URL 0件。上限 150回）`・`apply: false` |
| 47883236371 | 手動（MAP-03） | work/1208-map | 17:48:48 | resolve（dry_run） | 0 | 0 | 0 | 同上 |
| 47888164485 | 手動（MAP-03） | work/1208-map | 18:13:56 | resolve | 0 | 0 | 1 | `18:14:24 - 呼んだ要求: 1回（1件 2026-12-07 18:14:24 UTC）` |
| 47897268749 | run-daily（`workflow_dispatch`、毎朝の予約。ジョブ「xconvert / convert」19:01:02〜19:01:50） | cloudflare | 19:00:26 | all | **8** | 0 | 0 | `19:01:46 - Claude API の呼び出し 9回、費用 $0.0040（使用量から計算）。Places の呼び出し 8回（Text Search 8、項目は place_id だけ）` |
| 47937138292 | 手動（MAP-04） | work/1208-map | 22:43:52 | resolve | 0 | 0 | 1 | `22:44:16 - 呼んだ要求: 1回（3件 2026-12-07 22:44:16 UTC）` |
| 47939676017 | 手動（work/1208-pcr、ほかのセッション） | work/1208-pcr | 22:58:38 | all（dry_run） | 0 | 0 | 0 | `23:00:13 - 予定: 【1】の 2972行のうち【2】に無い投稿 0件を … Places 最大 0回 …`・`apply: false` |
| 47941631760 | 手動（work/1208-pcr） | work/1208-pcr | 23:10:08 | all（dry_run） | 0 | 0 | 0 | `23:10:37` 同上 |
| 合計 | | | | | **N = 8** | 0 | **6** | |

- Resolution の回数・時刻は前提（MAP-02 が4、MAP-03 が1、MAP-04 が1、合わせて6）と一致した。MAP-02 の4は resolveMapsUrls 1・resolveNames 3（前提の「resolveMapsUrls か resolveNames」のとおり）。MAP-03 の dry_run の2件は呼んでいない
- dry_run の run（`apply: false`）は、スクリプトがどの API も呼ばない（`convert-x-posts.yml` の入力 `dry_run` の説明）

### 手順3: 判定

- 画面の SearchTextRequest per day の使用量 8（平野さんの申告値。チャット側が写真で読んだ値。ここからは検証できない）は、Text Search の合計 N = 8 と一致し、Resolution を足した 14 とは合わない。**Resolution API の呼び出しは SearchTextRequest の1日の行に数えられない**と判定した（前提の判定の考え方の「N ＝ 8」）
- 前提に置いたこと: この鍵（プロジェクト）で、ワークフローのほかに Text Search を呼んだものは無い（ほかに呼んでいれば使用量は 8 を超えるので、一致は判定を支える）。画面の値の遅れは無い（00:19 UTC の5時間以上前の run-daily の 8回は載っている）
- どの行に数えられるか（Maps Experience agent tools の別の割り当ての行か）は、この突き合わせでは分からない（未確認のまま）
- docs/notes/google-cloud.md「割り当て（Places API (New)）」: 未確認の行を判定の結果（確かめた日・数・run・このログ）に直し、1日の区切りの行を足した。SearchTextRequest の行の確かめた日を 2026-12-08 にした（画面の値 1,000・600・無制限が表と同じ）
- docs/decisions/operations.md に `## 2026-12-08（CHAT-1208-MAP-07）` を足した

## 報告

- 状態: 完了
- ブランチ: work/1208-map-quota
- ログ: https://github.com/retroeater/mj/blob/work/1208-map-quota/docs/logs/CHAT-1208-MAP-07.md
- 比較URL: https://github.com/retroeater/mj/compare/15451b7fdd...235d073289
- 確認用URL: なし（ページは変えていない）
- マージ: 済（`15451b7fdd..235d073289`。ドキュメントのみ〈docs/notes/google-cloud.md・docs/decisions・docs/logs〉の変更。push の直前に再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が通った。最終ログは docs/logs のみの追いの push で入れる）
- issue: なし（#723 は closed のまま。コメントしていない）
- 判断が必要なこと: なし（判定できた: Resolution API の呼び出しは SearchTextRequest の1日の行に数えられない。区切りは太平洋時間の0時〈2026-12-07 08:00 UTC〉で前提どおり、Text Search は run-daily の 8回、Resolution は 6要求で前提どおり、画面の使用量 8 と一致）
- 未確認の項目: Resolution の呼び出しがどの割り当ての行に数えられるか（Maps Experience agent tools の別の行か）。画面の使用量 8 は平野さんの申告値（チャット側が写真で読んだ値）で、ここからは検証できない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fc74a414）: https://github.com/retroeater/mj-logs/tree/main/guide/fc74a414

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fc74a414/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fc74a414.md
