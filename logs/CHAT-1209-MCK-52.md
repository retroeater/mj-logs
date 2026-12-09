# CHAT-1209-MCK-52

- 着手日時: 2026-12-09
- 対象issue: #304
- ブランチ: work/1209-mck
- 着手時HEAD: 074d1c676

## 指示

【Claude作成】Claude Code 向け指示：#304 の本文に AI クローラーの要求数を足し、(8) を AI の学習用クローラーの許可に合わせる Chat-Ref: CHAT-1209-MCK-52 マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: CHAT-1209-SRV-03 のマージの後（docs/notes/cloudflare.md の AI クローラーの節を SRV-03 が直すため。0章で SRV-03 のログの `## 報告` の「マージ:」が「済」かを確かめ、済でなければ何もせず止まる） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1209-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1209-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて「貼る時機」の条件（CHAT-1209-SRV-03 のマージ済み）を確かめ、満たされなければ何もせず止まる。

目的
2026-12-09 に AI の学習用クローラーを全部許可した（Cloudflare の AI クローラーの設定の Training を Allow に）。常設 issue #304（月次運用チェック）で、(9) に AI クローラーの要求数を毎月見る項目を足し、(8) の Training = Block / Disallow を前提にした記述を、SRV-03 の後の docs/notes/cloudflare.md に合わせる。
決定（平野さん）

* 2026-12-09（SRV のチャット）: AI の学習用クローラーは全部許可する。変えるのは Cloudflare の AI クローラーの設定の Training だけ。#304 で要求数を見る（記録は docs/decisions/site-review.md の 2026-12-09〈CHAT-1209-SRV-02〉の節の D14・D24）
* 2026-12-09（MCK のチャット）: #304 の (9) の AI Crawl Control の行に、AI クローラーの要求数を毎月記録する項目を足す。見るのは (a) 学習用クローラー（GPTBot・ClaudeBot・CCBot・Bytespider・meta-externalagent など）の要求数の月ごとの増え方 (b) 前月の10倍以上に増えたクローラーがあるか。2027-01・02 の回は記録だけにし、(b) に当たればその月のコメントに書いて、Training を Disallow に戻すかを平野さんに諮る。Workers の要求数の上限・費用に効く量かの目安は、2027-03 の回で2か月の実測を見て決める（それまで目安は置かない）

前提（チャット側。平野さんの決定ではない）

* 今の #304 の本文（2026-12-09 にチャット側が REST で読んだ）: (8) に「Cloudflare の AI bot policies の Training が `Block` になると、検索用クローラー（Googlebot / Bingbot / Applebot）も遮断される。設定が変わっても robots.txt は `Disallow` のときと同じ内容で出るため、(4) の差分通知では拾えない」の2行と、「403 が出ていたときの対処は docs/notes/cloudflare.md『#304 の (8) で 403 が見つかったとき』」の行がある。(9) に AI Crawl Control の行（Search for Agents を見直すきっかけの2点を含む）がある
* SRV-03 は docs/notes/cloudflare.md の「#304 の (8) で 403 が見つかったとき」の「`Block` になっていたら `Disallow` に戻す」を、戻す先を Allow に直す見込み（SRV のチャットからの伝言。要確認）。(8) は SRV-03 の後の cloudflare.md を正として合わせる。Training が Block なら検索用クローラーも止まるという注意そのものが今も正しいかは cloudflare.md の記述に従い、食い違えば止まる
* 2027-01 の回の (4) robots.txt の差分は、2026-12-09 の設定の変更と SRV-03 の直しで大きく出る（想定どおり。SRV-03 のマージの後の内容は、コメントと `User-agent: *`・`Content-Signal: search=yes, ai-input=yes, ai-train=yes`・`Allow: /`・`Sitemap:` の見込み）。本文に書くかは任せる（書くなら (4) に「2027-01 の差分は CHAT-1209-SRV-02・03 による想定どおりのもの」の1行。2027-02 の回の後に消してよい、と添える）
* 本文の書きぶりは既存の項目の形に合わせてよい。「決定」の中身は変えない

手順

1. CHAT-1209-SRV-03 のログの `## 報告` でマージ済みを確かめる。#304 の本文と最新のコメントを読み、ほかのセッションの着手中コメントがあれば止まる。(4)・(8)・(9) の今の全文と、docs/notes/cloudflare.md の AI クローラーの節（「#304 の (8) で 403 が見つかったとき」を含む）の今の全文をログの `## 経過` に引用する。前提と食い違えば止まる
2. #304 の本文を直す: (9) に「決定」の AI クローラーの要求数の項目を足す。(8) の Training = Block / Disallow を前提にした記述を cloudflare.md に合わせる。(4) は前提のとおり任意。直した後の (4)・(8)・(9) の全文をログの `## 経過` に引用する。#304 に、直したことを1つのコメントで書く（決定の日付と、この指示の Chat-Ref を添える）
3. 決定を docs/decisions/ の分野のファイルに CLAUDE.md の規則どおりに記録する（分野の選び方は docs/decisions/README.md に従う。site-review.md の D14・D24 と食い違わないようにする）

止まる条件

* 「貼る時機」の条件（SRV-03 のマージ済み）が満たされない
* 手順1 で前提が食い違う（(8)・(9) の記述が無い、cloudflare.md の記述と「決定」が矛盾する）
* #304 にほかのセッションの着手中コメントがある
* 変えたファイルが docs/decisions/・docs/logs/ 以外に及ぶ
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧）が、手順3 で追記する docs/decisions/ のファイルの同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* #304 の本文が直り、#304 にそのコメントがある（URL を報告に書く）
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-MCK-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0272c5f1）: https://github.com/retroeater/mj-logs/tree/main/guide/0272c5f1

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0272c5f1/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0272c5f1.md
