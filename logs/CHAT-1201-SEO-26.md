# CHAT-1201-SEO-26

- 着手日時: 2026-12-01
- 対象issue: #458, #680
- ブランチ: work/1201-seo
- 着手時HEAD: fdcd5822b

## 指示

【Claude作成】Claude Code 向け指示：URL 検査の月次の取得の1回目を手動で起動し、11/12〜13 の全件の結果と比べる（案A の効き目・#680 の着地）（#458・#680） Chat-Ref: CHAT-1201-SEO-26 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈調査だけの指示。URL 検査の CSV はワークフローの commit=true が cloudflare へ直接入れる。作業ブランチから入れるのは docs/logs と docs/gsc/inspect/ のまとめの md だけ〉 貼る時機: 2026-12-01 の日本時間 10:00 以降、12/1 の run-monthly の run の成功の後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1201-seo〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-seo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-seo を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-seo origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて、(1) 今が 2026-12-01 の日本時間 10:00 以降であること (2) 12/1 の run-monthly の run が終わって成功していること（走っている・起動されていない・失敗なら何もせず止まる）(3) `fetch-gsc` の concurrency group の run が走っていないこと（保険の予約実行〈毎月1日 06:00 JST〉が遅れて走っていれば、終わるまで待ってよい）、を確かめる。

目的
URL 検査の月次の取得の1回目を、12/1 の月次の運行（Search Console の export）の後に手動で起動する。終われば、11/12〜13 の全件の結果と比べ、案A（11/13 の子サイトマップ4件の個別送信）の後に登録がどう変わったかをまとめる。あわせて、12/1 の export で #680（男子の入口 `title/nihon-series/`）に検索の着地が移ったかを見る。
決定（2026-11-13、平野さん。CHAT-1113-SEO-24・25 で docs/decisions/seo-bing.md に記録済み）

* 最初の月次の取得は、12/1 の run-monthly の後、同じ日の日中に手動で `task=inspect-monthly`・`commit=true` で1回（始める前に `inspect_plan` で内訳を見る）。案A の比べを兼ねる
* 案B（title の期ページに静的なリンクを足す）は、この比べの結果を見てから決める

前提（チャット側。平野さんの決定ではない）

* 12/1 の run-monthly は #11（ID 46468363464、02:00 JST 開始、6分34秒）が success（mj-logs の actions/status.md、09:56 JST の書き出しでチャット側が読んだ）。0章で実物を確かめ直す
* この指示文は 11/13 に発行した同じ番号の指示文の出し直し（元のファイルが平野さんの手元に無かったため。貼られていないので番号は同じ）。中身は元の指示と同じ目的で、雛形を今の版に合わせた
* 起動の順: (a) `fetch-gsc.yml` を ref cloudflare・`task=inspect-monthly`・`inspect_plan=true`・`commit=false` で起動し、内訳（順位1〜4・順位4の枠・サイトマップ別）をログに書く (b) 続けて `task=inspect-monthly`・`commit=true` で起動する。(a) の内訳が SEO-25 の見込み（1,900件。未登録 約1,516・更新 約84・登録済みの見直し 300）から大きく外れても止めずに進めてよい（外れた点をログに書く）
* 所要は約1,900件 × 約6.2秒で約3.3時間。待つのは CLAUDE.md「判断・作業の原則」の上限まで。終わる前に上限が来たら、run の ID・その時点の進み（件数が分かれば）をログに書き、手順2を飛ばして完了にしてよい（まとめは次の指示）。429 の上限で止まったら、もう一度起動せず、取れた件数と時刻を書く
* 比べの軸（終わったとき）: 同じ URL の 11/12〜13 の行と 12/1 の行を並べ、サイトマップ別・ページの種類別（SEO-22 のまとめと同じ単位）に「未登録 → 登録済み」「登録済み → 未登録」の件数を数える。案A の4つ（title・live・mtsuku・exam）と、送信を変えていない saikyo・pages・wayhome を分けて並べる。相関しか言えないこと（live は公開からの日数も効く）を書く
* 参考（チャット側が 2026-11-16 に Search Console の URL 検査で見た3件）: `/live/` は登録済み、`/live/houou/41/f.html`・`/live/jwrc/15/b16.html` は「検出 - インデックス未登録」（参照元ページ なし、クロール前）。比べの表で live の個別ページの「参照元ページ」の扱い（API の結果に参照元が出るなら、その件数）を1行添える
* #680: 12/1 の export（`docs/gsc/` の月次の CSV。ファイル名・列は実物）で、`title/nihon-series/` と `title/joryu-nihon-series/` のページ別の表示回数・クリック数と、「日本シリーズ」を含むクエリの着地ページを、前月（11/1 の export）と並べる。export が無い・失敗していたら書いて飛ばす
* まとめは `docs/gsc/inspect/2026-12-01-summary.md` に、件数の表と判断に要る URL だけ（全件は CSV）

手順

1. 0章の確かめの後、上の前提の (a)(b) を起動し、run の ID・内訳・結果（件数・所要時間・再試行の回数・エラーの件数）をログに書く
2. 終わっていれば、作業ブランチに origin/cloudflare を取り込み（(b) の CSV を含むため）、上の比べの軸と #680 でまとめ、md を置く。#458 と #680 に要点（件数）と md の場所をコメントする（本文・状態・ラベルは変えない）
3. ログの `## 報告` の「判断が必要なこと」に、次の3点の材料を書く（判断はチャット側が平野さんに一問一答で伺う）: (i) 案B を進めるか（比べの結果から言えること・言えないこと）(ii) #680 の男女の入口の相互リンクを足すか（着地の移り具合）(iii) run-monthly.yml への月次の URL 検査の組み込み（今回の (b) の所要時間・Actions の分数〈#298〉の実測）。ログを仕上げ、`git push origin work/1201-seo:cloudflare` で入れる（push 直前の確かめは CLAUDE.md「ブランチ運用」）

止まる条件

* 0章の (1)〜(3) のどれかを満たさない
* (a) の手動実行が失敗した、または (a) で URL 検査 API を呼びそうになった（(b) を起動せずに止まる）
* (b) が 429 以外の理由で全件の半分より前に失敗した（取れた件数と失敗の内容を書いて止まる。もう一度起動しない）
* 作業ブランチの差分（cloudflare との）に、docs/logs/ と docs/gsc/inspect/2026-12-01-summary.md 以外のファイルがある
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が `scripts/inspect_gsc_urls.py`・`.github/workflows/fetch-gsc.yml` を変えている（起動の前に確かめる。変えていれば起動せずに止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-SEO-26.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し。`SEO` は最初の指示ではないため識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し
- 作業ブランチ: `work/1201-seo` はローカル・リモートとも無く、`git checkout -b work/1201-seo origin/cloudflare` で作成
- 0. 「指示」欄の末尾は指示文の最後の行と一致

## 報告

- 状態: 作業中
- ブランチ: work/1201-seo
- ログ: https://github.com/retroeater/mj/blob/work/1201-seo/docs/logs/CHAT-1201-SEO-26.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-seo
- 確認用URL: なし
- マージ: 未
- issue: #458, #680
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj fdcd5822）: https://github.com/retroeater/mj-logs/tree/main/guide/fdcd5822

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/fdcd5822/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md
