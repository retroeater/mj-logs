# CHAT-1223-PFM-07

- 着手日時: 2026-12-23
- 対象issue: #798・#105・#261
- ブランチ: work/1223-pfm-head
- 着手時HEAD: b3581e1362

## 指示

【Claude作成】Claude Code 向け指示：次のページの先読み（案12）と写真の配信元への先の接続（案8）をヘッダで入れ、最初の写真の遅延読み込み（案7）の効き目を測る
Chat-Ref: CHAT-1223-PFM-07
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-PFM-06 は判断待ちのまま。この指示は別の作業ブランチを使い、PFM-06 のブランチには触らない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm-head を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm-head の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-pfm-head を使う（work/1223-pfm には未マージの PFM-06 があるため分ける）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
HTML を作り直さずに、ページの移動と写真の表示を速くする。HTML の作り直しが要る案7 は、どの種類のページで効くかだけを先に測る。
決定（2026-12-23、平野さん）

* #798 の案7・8・10・12・19 を、年末年始の期間（2027-01-04 09:00 JST まで）に進める対象に選んだ（朝のチャット OHA で。採用そのものは 2026-12-22、docs/decisions/site-review.md の CHAT-1222-PFM-01 の節）
* 案12 の先読みの規則は `Speculation-Rules` ヘッダと別ファイルの JSON で配る（docs/decisions/cloudflare.md「2026-12-23（CHAT-1223-CFU-01、Cloudflare 活用の改善案20個の採否）」の案11、#105）
* CHAT-1223-PFM-05 で「未確認の項目」に残した iPhone での表示は、/log/ の検索の写真と /saikyo/players/ の成績を確かめ、OK

前提（チャット側。平野さんの決定ではない）

* 案12 の形の案: `prefetch` だけ（ページを裏で描く `prerender` は使わない）、`eagerness` は `conservative`（リンクを押し始めた時点）。採用の文面が「リンクに触れた時点」なのと、`moderate` はスマホでは画面に入っただけのリンクも読むという記事があり、一覧のページで通信が増えるため
* 案12 が効くのは Chrome・Edge など。Safari は 26.2 の時点で既定では無効と複数の記事にある。iPhone では今のままになる見込み
* 2026-09-11 の測定では、先読みの要求（`sec-purpose: prefetch`）が本番で 503 になった。2026-09-30 と 2026-12-22 には 200 が返っている（docs/notes/cloudflare.md「Cloudflareの機能が「効くかどうか」の判定について」と、チャット側の Chrome での確かめ）。Speed Brain の今の設定はここから確かめられない。本番の応答にすでに `Speculation-Rules` ヘッダがあれば Speed Brain が付けている
* 案8 の形の案: `<link rel="preconnect">` を HTML に書かず、`_headers` の `Link: <https://pbs.twimg.com>; rel=preconnect` で、写真が最初の画面に出る種類のページにだけ付ける。HTML の作り直しが要らない
* 案7 は HTML のひな形に触り、多くのページの作り直しを伴う。SRV がこのあと行う全ページの再生成（アイコン・コメント・JS の圧縮、版の印）に乗せたいので、この指示では作らず測るだけにする
* `_headers` は未マージの work/1223-abt も変えている

手順

1. 先に確かめる: 本番の応答（UA に `mj-internal`）で、`Speculation-Rules` ヘッダの有無と、`sec-purpose: prefetch` を付けた要求の応答を、`/`・`/pro/`・`/title/`・`/saikyo/`・選手のページ1枚で見る。拒否されるなら案12 は作らずに外し、応答をログに書く
2. 作る:
   * 案12: 規則の JSON（正しい MIME で配る）と `_headers`。対象は同じサイトの HTML のリンクだけ。ファイルのダウンロード（`.ics`・`feed.xml` など）、転送だけの URL、AI 検索など Worker の URL、`#` だけの違いのリンクは外す。規則の JSON の公開・キャッシュ・CSP との関係を確かめる
   * 案8: 種類ごと（トップ・pro/・選手のページ・saikyo/・title/・live/・houou/ などの個人成績とランキング・log/）に、最初の画面の写真の配信元を調べ、効くページにだけ付ける。1ページに付けるのは2つまで
   * テストを足す（`_headers` の規則と JSON の形、外す URL）
   * docs/notes/cloudflare.md の配信設定の該当の節に、足したヘッダと効くブラウザを書く（ガイド文の規則は変えない）
3. 測る（CPU 6倍・390px、回線は PFM-05 と同じ条件、各5回の中央値。値をすべて表でログに書く）:
   * 案12: /pro/ → 選手のページ、/title/ → 期のページ、/ → /houou/ の3通りで、押してから次のページの FCP・LCP。押す前に規則のファイルのほかに読むものが増えないこと。訪問の計測（`assets/hit.js` と Cloudflare の計測）が先読みだけで1回と数えないこと。回数制限（docs/notes/cloudflare.md）に当たりやすくならないかを、設定の値と、一覧から続けて10人開いたときの要求の数で確かめる
   * 案8: 付けるページの種類ごとに1枚、FCP・LCP と最初の写真が出るまで
   * 案7（測るだけ）: 種類ごとに1〜2枚、390px と 1280px で、最初の画面に入る写真のうち `loading="lazy"` のものの枚数を数え、手元で lazy を外した形（最初の画面の分だけ。LCP になる写真には `fetchpriority="high"` を付けた形も）の LCP と最初の写真が出るまでを比べる。表にして、効く種類・外す枚数の案・変える生成スクリプトの関数を書く
4. 入れる: 条件を満たせばマージし、本番で、ヘッダ・規則の JSON・先読みの応答・4通りの移動を確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする（チャット側が後で確かめる）。#798 の表（案8・案12 と、案7 の測定の結果）を直し、#798・#105・#261 に結果をコメントする（どれも閉じない）

止まる条件

* 片方だけが次に当たるときは、その案を外してもう片方を進め、外した案と理由・測定値を報告に書く
   * 案12: 押してからの FCP が3通りとも速くならない／訪問の計測が増える／先読みが拒否される
   * 案8: どの種類のページでも、最初の写真が出るまでが中央値で 50ms 以上速くならない（種類ごとに見て、50ms に届かない種類には付けない）
   * どれかのページで FCP か LCP が中央値で 100ms を超えて遅くなる
* HTML の変更・再生成、CSP の許可の追加、Cloudflare のダッシュボードの操作が要る（作らずに報告に書く）
* 未マージの work/ ブランチが `_headers` の同じ行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* 決定を docs/decisions の分野のファイルに足す（マージより前のコミットに入れる）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md
