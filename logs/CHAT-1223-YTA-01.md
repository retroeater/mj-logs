# CHAT-1223-YTA-01

- 着手日時: 2026-12-23
- 対象issue: #289・#656
- ブランチ: work/1223-yta
- 着手時HEAD: a7cec7c6dc

## 指示

【Claude作成】Claude Code 向け指示：連盟チャンネルの動画の字幕の有無を一度だけ数え、#656 に埋め込みの可否の確かめを足す（コードは残さない）

Chat-Ref: CHAT-1223-YTA-01

マージ: 条件つき承認

貼る時機: いつでも（ただし手順1の手動実行は、毎朝の運行と重ならないよう 03:45〜05:00 JST を避ける）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-yta を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-yta の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-yta を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
字幕の全文検索（#289）を検討する材料として、字幕のある動画が何本あるかを一度だけ数える。あわせて、r/ の公開の前に埋め込みの可否を確かめることを #656 に残す。

### 決定（2026-12-23、平野さん）
YouTube API の機能を活用した改善案20個への回答。
- 採用: 案2（YouTube API の規約まわりを整える）・案5（「役満」の動画一覧。番組「役満」として作る）・案9（埋め込みの可否を確かめる）・案14（字幕の有無を一度だけ調べる）
- 検討（採否は未定）: 案10（選手の個別ページに本人の最新動画）・案11（「SNS」ページに YouTube の新着、#794）・案12（連盟チャンネル全体の動画検索）・案18（ほかのチャンネルの出演動画を選手ページに）・案19（字幕の全文検索、#289）
- 保留: 案16（監査を申請して YouTube のランキングを出す、#794）
- 却下: 案1（昼の取り込みを1回足す。反映は翌日でよい）・案6（カレンダーの終了時刻を実績から見積もる。仮の時刻のままでよい）・案13（連盟の再生リストへのリンク。再生リストの精度が低い）・案15（決勝の再生リストを自動で作る）・案17（対局ページの目次。連盟は概要欄に時刻を記入しない）・案20（公開と同時に知らせを受け取る）
- 見送り: 案3（直近30日の動画を毎日取り直す）・案4（毎日の全件の読み取りを先頭だけにする）

### 前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の 6613c25b1 と REST で確かめた）:
- `scripts/fetch_live_channel_raw.py` の `fetch_videos()` は videos.list を `part=snippet,contentDetails,liveStreamingDetails,status` で呼ぶ。`run_verify()` は層1の全動画（約14,600本）をこれで取り直すので、応答の `contentDetails.caption` を数えても API の消費は増えない
- `update-live-channel.yml` は手動実行で `verify` を付け `apply` を外すと、確認を行い、層1のコミットとシートへの書き込みをしない。`YOUTUBE_API_KEY` は Actions の Secret にだけある
- #289・#656 は open
- r/ の出演の動画は iframe（youtube-nocookie.com）で埋め込む（`scripts/generate_ryoei_pages.py` の `youtube_embed()`）。cloudflare の `r/index.html` にある YouTube の URL は5件（重複を除く）

チャット側の判断:
- 数えるコードは作業ブランチだけに一時的に置き、実行の後に取り消して cloudflare には入れない（一度だけの調べのため）
- 案9 は、r/ の公開が無期保留なので仕組みは作らず、#656 の「公開でやること」に1行足す形にする
- 案7・案8 は平野さんに確かめている途中なので、この指示では記録も実装もしない
- 決定の記録先は `docs/decisions/features.md` を案とする（合う分野がほかにあればそちらでよい）

## 手順
1. 作業ブランチで `run_verify()` に、`items` の `contentDetails.caption` を数えて print する一時的な数行を足す（値が変わった動画の上限で止まる段より前に置く。層1の行には足さない）。push して `gh workflow run update-live-channel.yml --ref work/1223-yta -f verify=true -f apply=false` で1回だけ動かし、実行のログから次をログに表で書く
   - 全体の「あり」「なし」「項目が無い」の本数と、videos.list で取れた本数（合計が合うこと）
   - 種別（ライブ・動画）×限定（Y・N）ごとの本数、公開年ごとの本数
   - 帰り道（`data/youtube_meta.json` の動画）と、題名に「女流勉強会」を含む動画の本数と、「あり」の動画ID の一覧
   - 全体の「あり」が100本以下なら、その動画ID とタイトルの一覧も
2. 一時的なコードを取り消すコミットを push し、`git diff origin/cloudflare...HEAD` に `scripts/` の差が無いことを確かめる。`contentDetails.caption` が自動生成の字幕を含むかを YouTube の公式の文書で確かめ、書かれていなければ「不明」と書く（出典の URL を添える）
3. #289 に手順1・2の結果の要点をコメントする（本文・状態・ラベルは変えない）。#656 の本文の「公開でやること」に「r/ に埋め込む動画が埋め込み可か（videos.list の `status.embeddable`）と公開中かを確かめる」の1行を足す（ほかの行・状態・ラベルは変えない）。上の「決定」を docs/decisions に足す

## 止まる条件
- 上の「事実」と実物が食い違い、手動実行がシート・カレンダー・cloudflare に書き込みうると分かった
- #289 か #656 に他セッションの着手中コメントがある（その issue だけ外して進め、両方なら止まる）
- 手動実行が失敗した。ただし一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- cloudflare へ入れる差分が `docs/logs/` と `docs/decisions/` の外に及ぶ
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-YTA-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 同じ Chat-Ref のコミット・識別子 YTA の重複: なし（`--unshallow` の後に確認）
- #289・#656・#794 は open。#656 に 2026-11-05 の着手中コメントがあるが、直後に同じ指示（CHAT-1105-MFQ-02）の結果のコメントがあり、作業は済んでいるため進めた
- `scripts/fetch_live_channel_raw.py` と `docs/decisions/features.md` を変えている未マージの work/ ブランチ、字幕を扱う未マージのブランチはなし
- 事実の照合: 食い違いなし。`apply` なしではシート・カレンダー・cloudflare・issue に書かない（update-live-channel.yml と sync-yotei.yml の入力の分岐で確認）。r/index.html の YouTube の URL は watch 4件と再生リスト1件で計5件
- 「止めるもの」に当たる変更はない（入れるのはログと決定だけ）

### 手順1: 字幕の有無

- `run_verify()` に数えて print する一時的な関数を足した（0ca3d46b53）。手元で全テスト 3944件が通ることを確かめて push
- 手動実行は1回だけ（2026-12-23 03:06〜03:11 JST、success）: https://github.com/retroeater/mj/actions/runs/51131435228
- 書き込みがなかったこと: 層1は「apply なしのためコミットしない」、シートは「--dry-run のため書き込みません」、カレンダーは「--apply が無いため書き込みません」。`regenerate` は skipped
- 既知の動画 14,631本のうち videos.list で取れたのは 14,628本。年・種別の内訳の合計もそれぞれ 14,628本で合う

全体:

| あり | なし | 項目が無い | 計 |
|---|---|---|---|
| 0 | 14,628 | 0 | 14,628 |

種別×限定:

| 種別 | 限定 | あり | なし | 項目が無い |
|---|---|---|---|---|
| ライブ | N | 0 | 2,545 | 0 |
| ライブ | Y | 0 | 1,785 | 0 |
| 動画 | N | 0 | 10,179 | 0 |
| 動画 | Y | 0 | 119 | 0 |

公開年（JST）:

| 年 | あり | なし | 項目が無い |
|---|---|---|---|
| 2014 | 0 | 214 | 0 |
| 2015 | 0 | 175 | 0 |
| 2016 | 0 | 175 | 0 |
| 2017 | 0 | 170 | 0 |
| 2018 | 0 | 212 | 0 |
| 2019 | 0 | 813 | 0 |
| 2020 | 0 | 1,257 | 0 |
| 2021 | 0 | 1,515 | 0 |
| 2022 | 0 | 1,973 | 0 |
| 2023 | 0 | 2,072 | 0 |
| 2024 | 0 | 2,011 | 0 |
| 2025 | 0 | 2,053 | 0 |
| 2026 | 0 | 1,988 | 0 |

番組別:

| 番組 | 本数 | あり | なし | 項目が無い | 「あり」の動画ID |
|---|---|---|---|---|---|
| 帰り道（`data/youtube_meta.json`） | 47 | 0 | 47 | 0 | なし |
| 題名に「女流勉強会」を含む動画 | 42 | 0 | 42 | 0 | なし |

全体の「あり」は0本なので、動画ID とタイトルの一覧は無い。

### 手順2: 取り消しと項目の意味

- 一時的なコードを取り消した（a66a496a13）。`git diff origin/cloudflare...HEAD` はこのログだけで、`scripts/` の差は無い
- `contentDetails.caption` が自動生成の字幕を含むか: **不明**（公式の文書に書かれていない。サブエージェントが次の3ページを読んだ。videos と revision_history の一部は原文でなく要約で読んだ）
  - https://developers.google.com/youtube/v3/docs/videos : 「Indicates whether captions are available for the video.」だけ
  - https://developers.google.com/youtube/v3/docs/captions : 自動生成のトラック（`trackKind` の `ASR`）の定義はあるが、videos の `caption` との関係は書かれていない
  - https://developers.google.com/youtube/v3/revision_history : 言及なし
- 読み方: 言えるのは「API のこの項目が全動画で false」まで。自動生成の字幕があるかどうかは、この結果からは分からない

### 手順3: issue と決定

- #289 に要点をコメントした（本文・状態・ラベルは変えていない）
- #656 の本文の「公開でやること」の末尾に1行足した。状態・ラベルは同じ。前後の本文を比べると、足した1行のほかに、末尾に署名（`---` と `_Generated by …_`）が付いていた。送った本文には無く、書き込みの経路で自動で付いたもの。ほかの行は変わっていない
- 決定を docs/decisions/features.md に足した
- cloudflare へ入れる差分はログと決定だけなので、検査（check-assets）の手動実行と自己レビューの対象外

### マージ

- origin/cloudflare を取り込み（衝突なし）、送る分が `docs/logs/` と `docs/decisions/` だけであることと、祖先であることを確かめて push した。範囲: `bf38b6cee8..32aef5d9aa`
- 取り込みのマージコミット（32aef5d9aa）の本文には Chat-Ref などのトレーラが無い（付け忘れ。push 済みのため書き換えない）

## 報告

- 状態: 完了
- ブランチ: work/1223-yta
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-YTA-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-yta
- 確認用URL: なし
- マージ: 済（32aef5d9aa）
- issue: #289（コメント）・#656（本文に1行）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e8a13770）: https://github.com/retroeater/mj-logs/tree/main/guide/e8a13770

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/31e1216a.md
