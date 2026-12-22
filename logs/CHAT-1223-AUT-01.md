# CHAT-1223-AUT-01

- 着手日時: 2026-12-23
- 対象issue: #790・#659・#699
- ブランチ: work/1223-aut
- 着手時HEAD: 43ce22ebfd

## 指示

【Claude作成】Claude Code 向け指示：朝の報告の誤検知3種類を直し、YouTube Data API の 5xx を再試行する

Chat-Ref: CHAT-1223-AUT-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aut を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aut の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aut を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
朝の報告（mj-logs の actions/morning.md）に出る誤検知をなくし、読み手が本当の異常だけを見られるようにする。あわせて、YouTube Data API の一時的な 5xx の1回で毎朝の /live の取り込みが止まらないようにする。

### 決定（2026-12-23、平野さん）
- データ取得・更新の自動化の改善案20個のうち、1番「朝の報告の誤検知を直す（#790・#659。9/7 の古い実行が所要の異常・初回成功に出る件を含む）」と2番「YouTube の一時エラー（5xx）を再試行する（#699）」を採用する

### 前提（チャット側。平野さんの決定ではない）
事実（2026-12-23 に cloudflare の 183fb8427f と REST で確かめた）:
- #790: `scripts/morning_report.py` の `unreported_logs()` は、`## ` で始まる行をコードブロックの中も含めて集め、最後が `## 報告` かで見る。`scripts/cleanup_logs.py` に、コードブロックの外の行だけを返す `outside_fences()` がある。2026-12-22 23:11 JST の5節にも CHAT-1218-BPR-05・CHAT-1218-BPR-06 が出ている
- 9/7 の実行: 2026-12-22 23:11 JST の3節・4節に check-image-links.yml の run 34120434179・34123040103 が出た。REST では、どちらも開始は 2026-09-07、ジョブ `check` の completed_at も 2026-09-07（開始の約3分後）だが、run の updated_at が 2026-12-21T17:32:49Z・17:49:39Z に動いている。`ended()` と `seconds()` が updated_at を終了時刻とみなすのが原因。`ended()` の `簡略化:` のコメントに、この場合の次の一手（completed_at 相当をジョブから取る）が書いてある。updated_at が動いた理由は未確認（調べなくてよい）
- #659: `last_due()` は今の `workers/scheduler/schedule.json` を過去の日にも当てるので、起動の表の時刻を変えた後、変更前の日を「未実行」と出しうる
- #699: `scripts/fetch_live_channel_raw.py` の `call()` は `scripts/lib/net_retry.py` の `call()` を通すが、`is_transient()` は HTTPError を再試行の対象にしない。`scripts/fetch_youtube_channels.py`・`scripts/fetch_youtube_meta.py` も同じ形で YouTube Data API を呼ぶ
- #790・#659・#699 は open でコメント0件

チャット側の案（同じ目的なら実物に合わせて別の形を選んでよい。選んだ理由をログに書く）:
- 未報告の判定は `outside_fences()` を使う。モジュールをまたぐ import で差し支えがあれば、共通の置き場へ移すより小さい形を選ぶ
- 古い実行: 開始が窓よりずっと前なのに updated_at だけが窓の中にある completed の実行だけ、ジョブの completed_at の最大を終了時刻に使う。ジョブを引く回数を増やしすぎないよう、当たる実行だけに限る。1節（失敗など）も同じ窓の判定を使うので、同じ終了時刻で見る。日をまたいで終わった run-monthly が今までどおり載ることを保つ（#564）
- 起動の表: 予定の時刻が、`schedule.json` のその行を変えたコミットが cloudflare に入る前なら、今の表を当てずに「未実行」と出さない。変更の時刻を取れないときは今のままの判定にする（異常を隠す側に倒さない）。表の別の行を変えただけで、変えていない行の未実行を見落とす形にはしない
- 5xx の再試行: `net_retry` の既定の動き（HTTP の応答は再試行しない）は変えず、YouTube Data API を呼ぶ上の3本だけが 500・502・503・504 を再試行の対象に足せる形にする。回数と待ちは今の `RETRIES`・`WAIT_SECONDS` のまま。4xx（割り当て超過の 403 を含む）は再試行しない。例外の文に API キーを含む URL を出さない今の形を保つ
- 朝の報告の3番目の採用案（入力待ちの件数を出す、#700）は、この指示に含めない
- Actions の WKP 系列が、同じ `scripts/morning_report.py` の6節（使用量）を変える指示（CHAT-1223-WKP-80）を並行して持っている。触る関数は違う見込み（要確認）

## 手順
1. #790・#659・#699 の state と着手中コメント、未マージの work/ ブランチとの重なりを確かめ、着手中のコメントを残す
2. `scripts/morning_report.py` の誤検知3種類を直す。それぞれ、修正前のコードでは落ち、修正後に通るテストを `scripts/tests/test_morning_report.py` に足す。次の「当てない側」もテストにする
   - 本当に `## 報告` が無いログは、コードブロックがあっても「未報告」に出る
   - 前日から日をまたいで終わった実行・窓の中の本当に長い実行は、今までどおり載る
   - 表を変えていない行の未実行は、今までどおり「未実行」に出る
3. YouTube Data API の 5xx の再試行を入れ、`scripts/tests/test_net_retry.py` か各スクリプトのテストに足す: 5xx の後に成功すれば続く／5xx が続けば今までと同じ例外で終わる／4xx は1回で終わる／ほかの読み取り（net_retry の既定）の動きは変わらない
4. 確かめ: 全テストを回す。実データ（REST で取った実行と、mj-logs のログ）で直す前と後の morning.md の1〜5節を手元で作り、消えた行・増えた行を全件、ログに表で書く（mj-logs には push しない）。説明や規則を書いた文書・モジュールの説明が変わった動きと食い違えば直す
5. 自己レビュー（docs/notes/self-review.md）を行い、check-assets を作業ブランチで手動実行して結果を書く。#790・#659・#699 に結果をコメントする（閉じない。本文・ラベルは変えない）。閉じてよいかはマージの可否と一緒に「判断が必要なこと」に書く

## 止まる条件
- 上の「事実」と実物が食い違う。ただし、ほかの項目が独立して進められるときは、食い違った項目だけ外して進め、外したものと理由を報告に書く
- #790・#659・#699 のどれかに他セッションの着手中コメントがある（その項目だけ外して進め、全部にあれば止まる）
- 未マージの work/ ブランチが `scripts/morning_report.py`・`scripts/lib/net_retry.py`・YouTube の3本の同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 差分が、`scripts/morning_report.py`・`scripts/cleanup_logs.py`・`scripts/lib/`・YouTube の3本・`scripts/tests/`・説明の文書（docs/notes/）・docs/logs/・docs/decisions/ の外に及ぶ
- 手順4の比べで、上の誤検知3種類で説明できない行が消える・増える（比べる間に新しく終わった実行によるものは除く）
- 起動の表の直しに、新しいトークン・権限・ワークフローの変更が要る（この項目だけ外し、必要なものを報告に書いて残りを進める）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AUT-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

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
