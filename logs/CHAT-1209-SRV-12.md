# CHAT-1209-SRV-12

- 着手日時: 2026-12-09
- 対象issue: #739（作る）・#740（公開）・#734（親）
- ブランチ: work/1209-srv
- 着手時HEAD: 2ef87fc423（origin/cloudflare を取り込んだ後）

## 指示

【Claude作成】Claude Code 向け指示：「このサイトについて」/about/ を未公開で作る（noindex・メニュー未掲載。公開は別の issue） Chat-Ref: CHAT-1209-SRV-12 マージ: 承認済み（チャットで。条件つき。条件は「止まる条件」の「マージの条件」） 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-11 のマージの後（cloudflare に 5c2a3e59dd が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor 5c2a3e59dd origin/cloudflare` が偽なら、何もせず止まる。0章ゲート（docs/notes/branch-operations.md）を確かめる。

目的
運営者・データの出どころ・誤りの連絡先・記録の扱い・クレジットを1枚で示す「このサイトについて」を作る（全体の直し #734 の段2）。今のサイトには、運営者も連絡先も載っていない。この指示では未公開（noindex・どこからも辿れない）で本番に入れ、平野さんが本番で文面を確かめる。公開（メニュー・サイトマップ・`llms.txt`・`security.txt`）は別の issue で行う。
決定（2026-12-09、平野さん）

* 「このサイトについて」のページを作る。URL は `/about/`
* 載せる項目は5つ: (1) 運営者（平野さんの個人サイトで、日本プロ麻雀連盟の公式サイトではないこと）(2) データの出典と反映の時点 (3) 誤りの連絡先 (4) 記録の扱い (5) クレジット
* 誤りの連絡先は、平野さんの X への案内にする（フォームは作らない）
* 運営者・断りを載せる共通フッターは作らない。公開のときに、共通ナビのメニューに「このサイトについて」を足す（この指示では足さない）
* 各ページに今あるクレジットの表記は、そのまま残す（まとめのページは一覧を足すもので、置き換えではない）
* 楽天のクレジットは、配られた HTML を変えない（2026-09-21 の決定。`scripts/lib/other_book.py` の `RAKUTEN_CREDIT_HTML` のコメント）。包括レビューの指摘 A1（「新しいタブで開く」の読み上げを `<a>` の中へ入れる）は、この決定により直さない
* 未公開で本番に入れ、平野さんが本番の `/about/` で文面を確かめ、直しが無くなったら公開する（期日は決めない。条件で公開する）
* `/.well-known/security.txt` は、`/about/` の公開と同じ指示で入れる（連絡先に `/about/` の URL を書くため。この指示では入れない）
* マージは条件つきで承認済み（未公開のページが足されるだけで、既にあるページが変わらないとき）

前提（チャット側。平野さんの決定ではない）

* 作り方: docs/new-page-checklist.md の「作る段の確かめ」と「段1 未公開で本番に入れる」に従う。既存の形（同じ型のページ・`scripts/lib/page.py` などの共通関数・新しい形のナビ）で足りるかを先に確かめ、足りればそれを使う。手書きの HTML にするか生成にするかは、実物を見て決めてよい（文面だけで変わるデータが無いなら手書きでよい。その場合は docs/notes/static-generation.md「navbar.js と検索欄」を先に読む。理由を報告に書く）。新しい依存・外部ドメイン・新しいワークフローは足さない。ページのための JS は、要らなければ作らない
* 見た目: 新しい形のページ（OS の明暗に従う、`--mj-n-*` の色）に合わせる。見出しと短い段落、クレジットは表。新しい部品は作らず、既にあるクラスで組む。足す CSS は最小にする
* 文面の案（です・ます。実物と食い違う点は、実物に合わせて直し、直した箇所を報告に書く。確かめられない事実は書かずに「判断が必要なこと」に挙げる）
   1. 運営者: 「ryoei.pro は、日本プロ麻雀連盟所属のプロ雀士・平野良栄が個人で運営しているサイトです。日本プロ麻雀連盟の公式サイトではありません。」公式サイトへのリンクを1つ置く（URL は既にサイト内で使っているものを使う）
   2. データの出典と反映の時点: 連盟の公式の発表・放送・公開されている記録をもとに、手作業と自動の取り込みで作っていること。更新の頻度（毎朝の再生成など）は、docs/notes/github-actions.md・docs/notes/static-generation.md の実際の運行に合わせて書く。「公式の記録と食い違うときは、公式の記録が正しいです」の1文を入れる。スプレッドシートなど内部の仕組みの名前・ID は書かない
   3. 誤りの連絡先: 「誤りや掲載についてのご連絡は、X の @〈アカウント〉 へお願いします。」アカウントは、サイトに既に載っている平野さんの X（pro/ の平野さんの個別ページなど）を使う（要確認。見つからなければ書かずに止まる）
   4. 記録の扱い: 「何を・どこに・いつまで」を短く。AI 検索の質問（docs/notes/ask-worker.md の実際の保存の内容と期間。質問欄の注意書きと食い違わないこと）／端末だけに保存するもの（お気に入り・最近見た選手などの localStorage。サーバーには送らない。消し方）／log/ の現在地（使うときだけ、どこへ送るか・送らないか）／アクセスの計測（Cloudflare Web Analytics。Cookie を使うかどうかは実物と docs の記録で確かめる）。同意のバナーは作らない（既決）
   5. クレジット: 表（何に・どこのものを・表記）。楽天ブックス（配られたクレジットの HTML をそのまま使う。`RAKUTEN_CREDIT_HTML` を読み込む形にし、写して書き直さない）／Google マップ・国土数値情報（log/ の今の表記と同じ文）／ABEMA（saikyo/ の今の表記と同じ文）／YouTube のサムネイル／X のプロフィール画像／アイコン（Bootstrap Icons 由来のパス、MIT）／Bootstrap（MIT。全体の直しで外す予定なので、外す段で行を消す）／three.js（使っていれば）。各行は、今のページの表記と docs/decisions の記録を根拠にし、根拠が見つからない行は書かずに「判断が必要なこと」に挙げる
* 権利の出どころがリポジトリから分からない画像（`img/` の写真・絵など）は、このページに書かない。一覧を報告の「判断が必要なこと」に挙げる
* title・description・h1・OGP: title は「このサイトについて | ryoei.pro」、h1 は「このサイトについて」。description は 120 字以内（docs/notes/mj-lead.md の決まりに合わせる）。OGP の画像は、既にある共通の画像を使う（新しく作らない）
* AI 検索の欄（共通ナビ）は、ほかのページと同じ扱いでよい
* 段1のチェックリスト: `noindex`、navbar・サイトマップ・`llms.txt` に載せない、既存のページからリンクしない、docs/notes/static-generation.md「ページの一覧」に「noindex・メニュー未掲載、公開は #NNN」と書く、`_redirects`・`.assetsignore`・`check-assets.yml` の許可リストに要る行を足す、公開の issue を起票する
* issue: 作る issue「『このサイトについて』/about/ を作る（未公開）」と、公開の issue「『このサイトについて』/about/ を公開する」を起票し、どちらも #734 の子にする（REST）。#734 の本文の段2の行に番号を足す。公開の issue の本文には、段2のチェックリストに加えて次を書く: 公開の条件（平野さんが本番で文面を確かめ、直しが無い）／メニューの位置（≡ のメニューの末尾。TOP の系列に依頼する）／`/.well-known/security.txt` を同じ指示で入れる（`Contact:` は `/about/` の URL、`Expires:` は1年後、`Preferred-Languages: ja, en`。更新の期日はカレンダーに入れる）／包括レビューの J1・J2
* カレンダー「ryoei.pro」への予定（文面を確かめる）は、チャット側が入れる

手順

1. 0章の確かめ。同じ目的の issue（クローズ済みを含む）と未マージの work/ ブランチを確かめ、issue を2件起票して着手中のコメントを書く。docs/new-page-checklist.md・docs/notes/static-generation.md・docs/notes/design.md・docs/notes/ask-worker.md と、記録の扱い・クレジットの根拠になる決定を読む。
2. ページを作る。文面の事実を1つずつ実物で確かめ、`## 経過` に「文・根拠（ファイルと箇所）」の表を書く。段1のチェックリストを済ませる。テストを回し（先に、変える前に通ることを確かめる）、既にあるページの生成物に差が出ないことを確かめ、見え方を狭い幅（360px）・PC の幅・明暗の両方で確かめる。CLAUDE.md「判断・作業の原則」のとおり、新しい文脈のサブエージェントに差分をレビューさせる（docs/notes/self-review.md）。
3. 「マージの条件」をすべて満たせば cloudflare へマージし、本番の `/about/` が 200 で `noindex` が付いていること、サイトマップ・`llms.txt`・メニューに載っていないことを確かめる（確かめられる範囲は docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）。作る issue を閉じ、公開の issue に本番の URL と「文面の確かめ待ち」を書く。docs/decisions/site-review.md に決定を記録する。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に 5c2a3e59dd が入っていない。0章ゲートに当たる
* 同じ目的の issue か、未マージの work/ ブランチに同じ目的の作業がある
* 平野さんの X のアカウントがサイトの中に見つからない（連絡先を空のまま作らない）
* 新しい依存・外部ドメイン・CSP の許可の追加が要る
* 決定に無い形を選ぶ必要が出た（載せる項目を増やす・減らす、連絡先の手段を替えるなど）
* 未マージの work/ ブランチが、変えるファイルの同じ行・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* マージの条件（1つでも満たさなければ、マージせずに報告して止まる）
   * 差分が、`/about/` の新しいファイル（ページ・要るなら生成スクリプトとそのテスト）と、その登録に要る箇所（docs/notes/static-generation.md「ページの一覧」、`_redirects`、`.assetsignore`、`check-assets.yml` の許可リスト、`scripts/regenerate.py` などの登録、`style.css` への追記）と docs/decisions/・docs/logs/ に限られる
   * 既にあるページの HTML・JS に差が出ない（全ページを再生成できる環境なら再生成して確かめ、できなければ変えたファイルから影響が及ばないことを示す）。`style.css` に足した規則は `/about/` だけに当たる
   * `python3 -m unittest discover -s scripts/tests` がすべて通る
   * ページに `noindex` があり、navbar・サイトマップ・`llms.txt`・既存のページのどこからもリンクされていない
   * サブエージェントのレビューで、直しが残っていない
   * 文面の事実がすべて根拠つきで、根拠の無い文が残っていない
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、平野さんに確かめてほしい文（運営者の書き方・連絡先・記録の扱い・クレジット）と、書かなかった項目（根拠が無かったもの、権利の出どころが分からない画像の一覧）を挙げる
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。`5c2a3e59dd` は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。work/1209-srv は origin/cloudflare（2ef87fc423）へ早送りした。
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。
- 0章ゲート: handover.md 23,063 バイト・CLAUDE.md 21,615 バイト（警告域の外）。#734 の本文・コメントと指示の範囲に食い違いなし。
  未マージの work/ ブランチのうち、触るファイルを変えているのは work/1205-top（`_redirects` の `/top` の2行・`check-assets.yml` の `top` の行のコメント・static-generation.md「ページの一覧」）。
  これは新トップの公開の古いブランチで、docs/decisions/top.md の「公開の変更は、work/1205-top に cloudflare を取り込んで衝突を解くのではなく、今の cloudflare から新しいブランチで作り直す（案 A）」のとおり作り直されて cloudflare に入っている（cloudflare の `_redirects` は既に `/top  /  301`）。同じ目的の作業ではないので止まらない。ほかのブランチ（1204-prp-nenpyo・1209-aic-dupname ほか）は触るファイルと重ならない
- 同じ目的の issue: 「このサイトについて」「運営者」「security.txt」「クレジット」「連絡先」で検索（クローズ済みを含む）。同じ目的のものは無い（#100 はフッターの iPortfolio の表記、#91・#447 は Cloudflare の設定）。未マージのブランチの件名・ファイルに about は無い
- issue を起票: #739「『このサイトについて』/about/ を作る（未公開）」（分野: UI/UX・状況: 対応中）、#740「『このサイトについて』/about/ を公開する」（分野: UI/UX・状況: 待ち）。どちらも #734 の子にした。#734 の本文の段2の行に「（作る #739、公開と `security.txt` #740）」を足した（書き換えの直前に updated_at が読んだときと同じことを確かめた）。#739 に着手中と公開の issue の番号をコメントした
- 包括レビューの J1・J2 の中身はリポジトリに無い（チャット側の記録）。#740 にはそう書いた

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57f6ce8a）: https://github.com/retroeater/mj-logs/tree/main/guide/57f6ce8a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57f6ce8a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
