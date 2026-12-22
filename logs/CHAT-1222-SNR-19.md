# CHAT-1222-SNR-19

- 着手日時: 2026-12-22
- 対象issue: #792
- ブランチ: work/1222-snr-lastpost
- 着手時HEAD: 896e36c34c

## 指示

【Claude作成】Claude Code 向け指示：各人の最新のポストの日付を月次で取るときの費用と取り方を調べ、1人だけ試す（調査と1人の試しだけ。CHAT-1222-SNR-18 の続き。コードはマージしない）
Chat-Ref: CHAT-1222-SNR-19
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（試しのコードは作業ブランチだけに置き、cloudflare に入れない）
貼る時機: いつでも（CHAT-1222-SNR-18 の判断待ちの後。SNR-18 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-snr-lastpost の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1222-snr-lastpost を使う（cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない（マージしないブランチなので、平野さんの判断で後で片付ける）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）の継続期間のランキングを「最終ポストが1年以内の人（アクティブなアカウント）だけ」にするために、月次の取得で各人の最新のポストの日付を取る方法と、その月の費用を確かめる。
決定（2026-12-22、平野さん。CHAT-1222-SNR-18 の判断待ちへの回答）

* 継続期間（開設が古い順）のランキングに足切りを入れる。最終ポストが1年以内の人（アクティブなアカウント）だけを並べる
* 判定は、月次の取得で各人の最新のポスト1件の日付を取る方法（チャット側の案 B）で考える。先に費用を確かめ、月の費用を見て平野さんが最終的に決める（高ければ、履歴のポスト数の増え方で判定する案 A に切り替える）
* 費用の確かめのために、作業ブランチで1人だけ X API を呼ぶ試しをしてよい（数セントまで）

前提（チャット側。平野さんの決定ではない）

* 今の取得（`scripts/fetch_x_metrics.py`、ユーザーの情報の `user.fields`）には、最新のポストの日付や ID が無い（SNR-10 の試しの項目と docs.x.com の User Lookup の一覧）
* 候補の取り方（要確認）: ユーザーのポストの一覧（`GET /2/users/:id/tweets`、`max_results` の最小値は文書で確かめる）から最新の1件の `created_at` を取る。ほかに安い取り方（ユーザーの情報に最新のポストの ID が付く項目、1回で複数人の最新のポストを取る方法など）があれば、それも調べる
* 費用は X の Pricing の文書（docs.x.com、SNR-08 で読んだページ）と、試しの前後の使用量で確かめる。費用の実額は Developer Console でしか見られないので、平野さんに見てもらうなら画面のリンクを「判断が必要なこと」に書く
* 返信・リポストを「ポスト」に含めるかで、取り方や費用が変わるなら、その違いも書く
* 非公開・凍結のアカウントは今の取得で分かるので、対象は【5】の取得済みの人（853人前後）
* 試しで取った日付・ポストの中身はログに書かない（SNR-16 の決定「取った値を公開のリポジトリに出さない」）。日付が取れたかどうかと、応答の項目の名前だけを書く

手順

1. SNR-18 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1222-SNR-19` を足す。#792 の state を REST で引く
2. X の文書で、最新のポストの日付を取る方法を調べる（エンドポイント・`max_results` の最小値・1回で何人分取れるか・返信とリポストの除き方・レート制限）。Pricing の文書で、それぞれの単価と「返ったポスト1件ごと」か「呼び出し1回ごと」かを確かめ、条文・ページの場所をログに書く
3. 作業ブランチで、最も安い方法で1人だけ取る試しを1回だけ行う（`update-sns-book.yml` に試しの入口が無ければ、作業ブランチだけで一時の入口を足す）。日付が取れたか、返ったポストの件数を確かめる
4. 月次で全員（853人前後）に行ったときの月の費用の見込みを、方法ごとに表で書く（今の月次の約 $8.6 との合計も）。平野さんに伺うこと（方法と費用で採るか、案 A に切り替えるか）を「判断が必要なこと」に書く。#792 に、ログの `## 経過` の表の節を指してコメントする

止まる条件

* #792 が閉じている、または他のセッションの着手中のコメントがある
* 1人の試しの見込みの費用が $0.10 を超える（呼ぶ前に止まる）
* 認証・クレジット・レート制限・アプリの停止のエラーが出た（別の手段を試さずに止まる）
* 試しで2人以上を呼ぶ道筋に入る（呼ぶ前に止まる）
* 試しのコードを cloudflare に入れる必要が出た（入れずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（取った日付・ポストの中身は書かない）
* マージは冒頭の「マージ:」の行のとおり（ログと決定だけを入れ、試しのコードは入れない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-SNR-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 896e36c3）: https://github.com/retroeater/mj-logs/tree/main/guide/896e36c3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/896e36c3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fd0c618f.md
