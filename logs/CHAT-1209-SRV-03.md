# CHAT-1209-SRV-03

- 着手日時: 2026-12-09
- 対象issue: なし（関係: #161・#304・#656・#657）
- ブランチ: work/1209-srv
- 着手時HEAD: 4f8e20da9c

## 指示

【Claude作成】Claude Code 向け指示：AI の学習用クローラーを許可した設定に合わせて robots.txt・llms.txt・_headers と docs の記述を直す Chat-Ref: CHAT-1209-SRV-03 マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」のとおりで、1つでも満たさなければマージせずに止まる） 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-09 に平野さんが Cloudflare の AI クローラーの設定で Training を許可に変えた。Cloudflare が robots.txt の前に足していた管理の内容が無くなり、リポジトリの `robots.txt` がそのまま配信されている。配信中の `robots.txt` のコメントと `llms.txt` が設定と逆の内容（学習は拒否）のままなので直し、決定済みの意向の明示（Content Signals）を `robots.txt` に書く。
決定（2026-12-09、平野さん）

* AI の学習用クローラーは全部許可する（CHAT-1209-SRV-02 の D14。docs/decisions/site-review.md）
* `robots.txt` に AI への意向を自前で明示する。`User-agent: *`、`Content-Signal: search=yes, ai-input=yes, ai-train=yes`、`Allow: /`（同 D24）
* この指示のマージは、下の「止まる条件」のマージの条件をすべて満たせば承認済みとする（2026-12-09、ほかの問いと分けて伺った）
* `/.well-known/security.txt` を足す決定（同 D25）は、以前の「security.txt: 見送り」（docs/decisions/cloudflare.md の Security Overview の提案の節）を置き換える（2026-12-09、以前の見送りを示したうえで改めて伺い、足すと決めた）。ファイルを足すのは別の指示
* r/ の公開（#656）は無期保留にする。#657 の区切りは決めず、区切りの期日 2027-01-31 は取りやめる。良栄の成績の2ページは r/ と一緒に保留にし、今の URL・形のまま置く（2026-12-09、RYO のチャットで。CHAT-1209-SRV-02 の D18・D19 を置き換える。記録は RYO の系列が docs/decisions/ryoei.md の CHAT-1209-RYO-17 の節に行う）

前提（チャット側。平野さんの決定ではない）

* 平野さんの申告（スクショ、2026-12-09 12:12）: Security → Settings → Bot traffic の「AI Crawler and Agent access policies」で、Search・Training・Agents がどれも Allow (do not block)、Enable Bot Preference Sync は ON。ダッシュボードの値はセッションから検証できない
* チャット側が確かめた事実（本番の `/robots.txt` を Chrome で取得）:
   * 変更前（2026-12-09 12:05 JST）: 143 行。`# BEGIN Cloudflare Managed content` 〜 `# END Cloudflare Managed Content` の段あり。`Content-Signal: search=yes,ai-train=no,use=reference`。`User-agent:` の行 33（`*` を含む）、`Disallow: /` の行 31、`Allow:` の行 1、`Sitemap:` の行 1
   * 変更後（同 12:13 JST）: 13 行。リポジトリの `robots.txt` と同じ内容（コメントと `Sitemap:` の1行）。管理の段・`Content-Signal`・`User-agent:`・`Disallow:` の行は無い。応答の Content-Type は `text/plain`（charset なし）
* Cloudflare の公式の文書（https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/ 、チャット側が 2026-12-09 に取得した要約。原文は確かめていない）: 管理の内容は、Enable Bot Preference Sync が ON で、Search・Agent・Training のどれかが Block・Block on pages with ads・（Training の）Disallow のときだけ足される。全部が許可なら robots.txt は変えずに配信される。Training が Disallow の間は、学習用クローラーを Cloudflare の側でも止めていた
* 直す箇所（cloudflare aaf05cb220 で確かめた。実物と食い違えば止まる）:
   * `robots.txt`: 1〜10 行目のコメント（「Cloudflare が…付け足して配信する」「ai-train=no」「学習用クローラーは拒否」）と、12 行目の `Sitemap:`
   * `llms.txt` の8行目（「クローラー向けの意思表示は robots.txt の Content-Signal で宣言している（search=yes, ai-train=no, use=reference）。検索・回答での参照は可、学習データとしての利用は不可。」）
   * `_headers`: `/llms.txt` に `Content-Type: text/plain; charset=utf-8` を付ける規則（#161）。同じ形で `/robots.txt` を足す
* 文面の案（実物に合わせて変えてよい）:
   * `robots.txt` のコメントは2〜3行に縮める。「検索・AI の回答・AI の学習のいずれも許可」「Cloudflare の AI クローラーの設定で止める方針を選ぶと、Cloudflare がこのファイルの前に管理の内容を足す」の趣旨。Cloudflare の設定の値は写さない（設定を変えるたびに食い違うため）
   * `llms.txt` の8行目は「クローラー向けの意思表示は robots.txt の Content-Signal で宣言している（search=yes, ai-input=yes, ai-train=yes）。検索・AI の回答での参照・学習データとしての利用のいずれも可。」の趣旨
* docs の直しの見込み（docs/notes/cloudflare.md。節の今の内容を読んでから直す）: 「AI学習用クローラーは学習を拒否（Training = `Disallow`）」の行、「AIクローラーの扱い」の現在の設定・robots.txt の付け足しの記述（142行・`ai-train=no`・UA 32 など）、「自作の robots.txt は Sitemap: の宣言のみ」「前置された robots.txt は charset 込み…`_headers` での明示は不要」の行、「#304 の (8) で 403 が見つかったとき」の「`Block` になっていたら `Disallow` に戻す」（戻す先は Allow）。2026-12-09 より前の経緯は消さず、日付つきで「2026-12-09 に許可へ変えた」と続ける
* 2026-12-09 にチャット側が REST の compare で確かめた範囲では、未マージの work/1209-bks が docs/notes/cloudflare.md と docs/decisions/cloudflare.md を変えている（どの節かは確かめていない）。`robots.txt`・`llms.txt`・`_headers`・docs/decisions/site-review.md は変えていない
* #304（月次の確認）に AI クローラーの要求数を見る項目を足す件は、#304 の担当のチャットへ伝言で頼む。この指示では #304 を変えない

手順

1. `robots.txt`・`llms.txt` の8行目・`_headers` を「決定」「前提」のとおり直す。`robots.txt` のコメント以外の行は、次の4行（この順、空行は入れてよい）だけにする。
   * `User-agent: *`
   * `Content-Signal: search=yes, ai-input=yes, ai-train=yes`
   * `Allow: /`
   * `Sitemap: https://ryoei.pro/sitemap.xml`
2. `npx wrangler dev`（CLAUDE.md「禁止事項」の起動の形）で `/robots.txt` を取り、Content-Type に `charset=utf-8` が付くこと・本文が作業ツリーの `robots.txt` と一致することを確かめる。先に、直す前の `_headers` では charset が付かないことも確かめる。起動できなければ、理由を「未確認の項目」に書いて進む（マージは止めない）。`python3 -m unittest discover -s scripts/tests` を回す。
3. docs/notes/cloudflare.md の記述を「前提」の見込みのとおり直し、docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-03）` の節で「決定」を記録する。同じファイルの CHAT-1209-SRV-02 の節の D18・D19 に当たる行に、置き換えの注記（置き換え先は CHAT-1209-RYO-17、docs/decisions/ryoei.md）を docs/decisions/README.md の書き方で足す。docs/decisions/cloudflare.md の「security.txt: 見送り」の行への置き換えの注記は、未マージのブランチと同じ節でなければ足す。docs/logs/CHAT-1209-SRV-02.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-SRV-03` を足す（`## 指示` 欄は変えない）。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* 「前提」の直す箇所が実物と食い違う（`robots.txt` にコメントと `Sitemap:` 以外の行がある、`llms.txt` の8行目が別の文になっている、`_headers` に `/robots.txt` の規則が既にある、など）
* マージの条件（1つでも満たさなければマージせずに止まる）:
   * (1) `robots.txt` のコメントと空行を除いた行が、手順1の4行と一字一句一致する
   * (2) `llms.txt` の差分が8行目の1行だけ
   * (3) `_headers` の差分が `/robots.txt` の Content-Type の規則（とその説明のコメント）の追加だけ
   * (4) `python3 -m unittest discover -s scripts/tests` がすべて通る
   * (5) 差分が `robots.txt`・`llms.txt`・`_headers`・docs/notes/cloudflare.md・docs/decisions/・docs/logs/ の外に及ばない
   * (6) サブエージェントのレビュー（CLAUDE.md「判断・作業の原則」）で要修正が残っていない
* 決定に無い形を選ぶ必要が出た（`robots.txt` に4行のほかの指定を足す、ほかのファイルの「学習は拒否」の記述を公開対象で見つけた、など。見つけた箇所は直さずに報告に書く）
* 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。docs の節が重なるときは、その節だけ外して進め、外したものと理由を報告に書く。`robots.txt`・`llms.txt`・`_headers` が重なるときは止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。本番の `/robots.txt` の確かめ（マージの後の配信物）は、できた範囲と結果を書き、できなければ「未確認の項目」に書く（チャット側も Chrome で確かめる）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4f8e20da）: https://github.com/retroeater/mj-logs/tree/main/guide/4f8e20da

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f8e20da/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/79a03355.md
