# CHAT-1209-SRV-02

- 着手日時: 2026-12-09
- 対象issue: なし（記録のみ。関係: #296・#576・#656・#657・#271・#227・#262・#304）
- ブランチ: work/1209-srv
- 着手時HEAD: 927610e0e4

## 指示

【Claude作成】Claude Code 向け指示：包括レビューの後の平野さんの決定（2026-12-09、方針の棚卸しと追加レビュー）を docs/decisions に記録する Chat-Ref: CHAT-1209-SRV-02 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-SRV-01 の後にチャットで平野さんが決めたこと（方針の棚卸し・未公開ページの期日・追加レビュー）を docs/decisions に記録する。この指示は記録だけを行い、ガイド文書（CLAUDE.md・docs/handover.md・docs/notes/）の規則は変えない（書き直しは次の指示 CHAT-1209-SRV-03 で行う）。
決定（2026-12-09、平野さん）
方針の棚卸し:

* D1: 「現行サイトに作り込みすぎない」の前提を外す。ほぼ全ページを作り直した結果、すでに「現行サイト」ではないため
* D2: docs/new-site-design.md は退役させる（冒頭に注記を置き、参照を外し、有効な決まりだけをほかの文書へ移す）
* D3: 「新サイト送り」の手続きを廃止する（CLAUDE.md の節を消し、#296 は書き直すか閉じ、sub-issue を1件ずつ振り直す）
* D4: サイトのトーンの記述を実態に書き換える（基本は OS の明暗に従う。濃色の固定は番組の系統。「静か・装飾を削ぐ」は残す）
* D5: 動きの方針を実態に書き換える（意味のある動きだけ、短く、reduced-motion で止める、自動再生はしない）
* D6: 押した手応えを1つの規則にまとめて全部品に当てる。地の色を `--mj-n-pressed` にする。写真が主役のカードだけ写真を薄くする。縮める動きはやめる。tap highlight はサイト全体で消す。hover は `hover: hover` のときだけ。共通のクラスとテストで確かめる。濃色のページの押した色と写真が主役のカードの扱いは、見本を並べて後で決める。Bootstrap を外す段の後に行う
* D7: 選手の一覧と写真の方針を書き換える（表が基本。写真は広く使ってよいが、代わりの表示を必ず用意する）
* D8: コントラストの基準を1つの表にして docs/notes/design.md へ置き、docs/handover.md の節は消す（面の上は 7:1、地の上の灰色と濃色のページは 4.5:1、フォーカスの枠・境界は 3:1）
* D9: `theme-color` を入れる（系統ごとに明暗2色。プレビューを iPhone で見てからマージ。Bootstrap を外す段に同梱、#271）
* D10: CLAUDE.md「構成」の4行を実態に書き直し、`llms.txt` を生成に替える（#227）
* D11: 新しいページを未公開で入れる規則は残し、「公開の期日か条件をカレンダー『ryoei.pro』に必ず入れる」を足す
* D12: books/ は廃止する。書籍は連盟プロのページ（と top/）に表示されれば十分なため（廃止の形と作業は BKS の系列）
* D13: `gh-pages` ブランチは廃止する。文書の直しは指示で行い、ブランチの削除は文書のマージの後に平野さんが手作業で行う
* D14: AI の学習用クローラーは全部許可する。掲載している情報はすべて一般に公開されている内容のみのため。Cloudflare の AI Crawl Control の Training の設定だけを変える（平野さんの手作業）。前後で配信される robots.txt の差分を記録し、#304 で要求数を見る
* D15: 「仮想スクロールは採らない」（一覧は全件を HTML に入れ、ページ内検索が効くようにする）の方針は残す。全件を HTML に入れたまま1件あたりのマークアップを削って軽くする。基準の計測（#262）で1件あたりのバイト数の内訳を出し、足りなければ改めて伺う
* D16: docs/decisions/features.md の 2026-10-05 の「現行サイトで作るのは、小さく作れるものに限る」は取り消す。条件の3つ（既にあるデータだけで作れること、外部ドメインと Google Charts を増やさないこと）は残す（新しいデータの入力が要る機能は、作る前に平野さんに伺う）

未公開のページと良栄の成績:

* D17: 女流勉強会 /study/（#576）は、今の未公開のまま、生徒の名前がそろうのを待たずに公開する日を決めてカレンダーに入れる。生徒の名前は入った回から順に出す
* D18: 「良栄」のトップ r/（#656）の公開の条件は「場面がそろってから」（#657 の区切り）。区切りの期日は 2027-01-31
* D19: 良栄の成績（`rh_results.html`・`rh_results_detail.html`）は、r/ の公開と合わせて `/r/` の下へ作り直す

追加レビュー（説明文・AI 検索・OGP・メタファイル）:

* D20: pro/ の個別ページの OGP 画像は、再生成のときに選手ごとの PNG を作ってコミットする（名前・所属・期・段位・主なタイトル。顔写真は外部の画像なので入れない）
* D21: AI 検索に、title/ と live/ のページの文脈を渡す。2段で進める（まず今あるデータで答えられる範囲に限り、範囲外は該当ページへのリンクを返す。データの追加は記録を見てから）。進め方は、過去の実際の質問と回答を参考に、効果の大きい方法を検討する（AIC の系列）
* D22: ページ末尾の説明文（`.mj-lead`）を4点とも直す（位置を `<main>` の中にそろえる、文末を「です・ます」にそろえる、pro/ の1文だけの個別ページに段位などを足す、120 字の上限をテストにする）
* D23: 運営者・断りを載せる共通フッターは作らない。共通ナビのメニューに「このサイトについて」を足す
* D24: `robots.txt` に AI への意向を自前で明示する（`User-agent: *`、`Content-Signal: search=yes, ai-input=yes, ai-train=yes`、`Allow: /`）。Training の設定を変えた直後に、配信物を確かめたうえで書く。Cloudflare の段と二重になる場合は書かずに報告する
* D25: `/.well-known/security.txt` を足す（`Contact:` は「このサイトについて」のページの URL、`Expires:` は1年後、`Preferred-Languages: ja, en`）。更新の期日はカレンダーに入れる。「このサイトについて」を作る指示に同梱する

前提（チャット側。平野さんの決定ではない）

* 記録先は docs/decisions/site-review.md（CHAT-1209-SRV-01 と同じ分野）。見出しは `## 2026-12-09（CHAT-1209-SRV-02）`。書き方は docs/decisions/README.md「書き方」に従う。D の番号はこの指示文の中の呼び名で、記録に写すかは README の形に合わせてよい
* 2026-12-09 にチャット側が REST の compare で確かめた範囲では、未マージの work/ ブランチのうち docs/decisions/ を変えているのは work/1103-ryo5（ryoei.md）と work/1209-bks（cloudflare.md）の2本。site-review.md・features.md・design-renewal.md・page-release.md を変えているものは無かった（その後に増えた分は手順で確かめる）
* 置き換えの注記を足す見込みの箇所（README の「置き換え」の書き方に従う。実物を読み、当たる行だけに足す）:
   * docs/decisions/features.md 2026-10-05（CHAT-1005-RUN-05）の1行目（D16）と、新サイト送りの行（D3）
   * docs/decisions/design-renewal.md 2026-10-12 の「対象は新サイト #296 のデザインを固めること（現行サイトの全面作り直しではない）」の行（D1。デザインの決まり自体は有効のまま）
   * docs/decisions/site-review.md の、仮想スクロール・`rh_results_detail` の「やがて作り直す」（2026-10-11 の決定の続き）に当たる行（D15・D19）（要確認）
   * docs/decisions/study.md・page-release.md の「生徒の名前がそろってから」に当たる行（D17）（要確認）
   * docs/decisions/ryoei.md の r/ の公開の順・条件の行（D18・D19）（要確認。work/1103-ryo5 と同じ節なら注記は足さず報告に書く）
* D12 の廃止の形（消して 404）は BKS の系列が docs/decisions/cloudflare.md の CHAT-1209-BKS-07 の節に記録済み（要確認）。ここでは重ねて書かず、D12 の行から参照する
* #101 を告知を待たずに最速で公開する決定（2026-12-09）は TOP の系列が記録する。ここには書かない
* カードの末尾の行の色の決定（2026-12-09、PRP のチャット。文字は本文の色、違いは矢印の向きだけ、青は文の中のリンクだけ）は PRP の系列の決定。docs/decisions/pros.md に記録が無ければ（要確認）、site-review.md のこの節に「PRP のチャットで決定、SRV が直しを受け持つ」と1行で書く
* チャット側の仮置き（決定ではない。記録するなら「前提」「仮置き」と分かる形で）:
   * 全体の直しの順: 基準の計測（#262）、「このサイトについて」、（#101 の公開と books/ の廃止の後）Bootstrap を外す・`style.min.css`・`theme-color`、版の印と長いキャッシュ、JS の共通化（#415 を含む）、重い入口
   * /study/ の公開の日は「#101 の公開マージの翌週」
   * `llms.txt` の生成は「このサイトについて」の後、押した手応えとカードの末尾の行の統一は Bootstrap を外す段の後
* CHAT-1209-SRV-01 のログの「判断が必要なこと」（ガイド文書の食い違い、features.md と新サイト送りの9件、design-renewal.md 2026-10-12、#226 を #296 の sub-issue に残すか）は、D1・D3・D16 で方針が決まった。文書と issue の直しは CHAT-1209-SRV-03 で行う

手順

1. docs/decisions/README.md と、記録先・注記先の各ファイルの今の内容を読む。`git branch -r --no-merged origin/cloudflare` で未マージの work/ ブランチを確かめ、変えるファイルの同じ節を変えているものがあれば、その箇所だけ外して進める（外したものと理由を報告に書く）。
2. docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-02）` の節を足し、「決定」の D1〜D25 を README の書き方で記録する。「前提」の置き換えの注記を、実物で当たる行にだけ足す。既に同じ趣旨の記録があるものは重ねず、参照にする（処理を報告に書く）。記録と食い違う既存の決定で、この指示が置き換えると書いていないものを見つけたら、直さずに報告の「判断が必要なこと」に書く。
3. docs/logs/CHAT-1209-SRV-01.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-SRV-02` を足す（`## 指示` 欄は変えない）。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* docs/decisions/ の既存の決定と D1〜D25 が矛盾していて、どちらが正か平野さんかチャット側の判断が要る（「前提」に置き換えと書いたものは除く）
* 変更が docs/decisions/・docs/logs/ の外に及ぶ必要が出た（CLAUDE.md・docs/handover.md・docs/notes/・コード・生成物・issue は、この指示では変えない。食い違いは報告に書く）
* 未マージの work/ ブランチが、変えるファイルの同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、全部が重なるときだけ止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 手順0: 「指示」欄の末尾は指示文の最後の行と一致した
- 同じ Chat-Ref（CHAT-1209-SRV-02）のコミット: 0件。`SRV` は同じセッションの続きの指示（01 の次）なので重複の確認は対象外
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `origin/work/1209-srv` は cloudflare にマージ済み、ローカルも `origin/cloudflare` の祖先だったので `git merge --ff-only origin/cloudflare` で進めた（着手時 HEAD 927610e0e4）
- 指示文の「決定」欄の D1〜D25 はどれも平野さんの判断と読めた。「前提」欄の仮置きは決定と分けて記録した
- 続きの指示の本数: SRV-01 → SRV-02 で2本目（報告の対象外）

### 手順1（未マージのブランチ）

`git branch -r --no-merged origin/cloudflare` の work/ のうち docs/decisions/ を変えるもの: work/1103-ryo5（ryoei.md）、work/1115-rsc-autowrite・work/1209-rsc（automation.md）、work/1130-prp-pre・work/1204-prp-nenpyo・work/1209-prp-bug・work/1209-prp-thumb（pros.md）、work/1205-top（top.md）、work/1209-aic-reach（houou.md）、work/1209-bks（cloudflare.md）。docs/logs/CHAT-1209-SRV-01.md を変えるものは無い。

- 変えるファイル（site-review.md・features.md・design-renewal.md・study.md・ryoei.md・logs）のうち重なるのは ryoei.md（work/1103-ryo5）だけ。work/1103-ryo5 が足すのは RYO-03 の後の節 `## 2026-11-03（CHAT-1103-RYO-05）` で、注記を足すのは RYO-01 の節の行なので同じ節ではない。work/1103-ryo5 の ryoei.md に注記の差分を `patch --dry-run` で当て、そのまま当たることを確かめた。外したものはなし
- pros.md・cloudflare.md は変えない（D12・D20 は参照だけ）

### 手順2（記録と注記）

- site-review.md に `## 2026-12-09（CHAT-1209-SRV-02）` を足し、D1〜D25 を記録した（番号は指示文の呼び名として残した）
- 置き換えの注記（前提の見込みの箇所を実物で確かめた結果）:
  - features.md 2026-10-05（RUN-05）1行目「現行サイトで作るのは、小さく作れるものに限る」: 注記した（D16）
  - features.md 同じ節の新サイト送りの行: SRV-01 の「→ 置き換え（#226）」の後ろに注記を足した（D3）
  - design-renewal.md 2026-10-12（DSN-01・02）「対象は新サイト #296 のデザインを固めること（現行サイトの全面作り直しではない）」: 注記した（D1）
  - site-review.md の仮想スクロール: docs/decisions/ のどこにも仮想スクロールの決定は無い（記述は docs/notes/site-findings.md「パフォーマンス」だけ）。注記なし。D15 は新しい決定として記録した
  - site-review.md「2026-10-11（CHAT-1208-GDV-14 で記録）」の「このページはやがて作り直す」: D19 と食い違わない（作り直す形を決めたもの）ので注記せず、D19 の行から参照した
  - study.md 2026-10-16（JBK-10）「公開（#576）は生徒の名前がそろってから別の指示で行う」: 注記した（D17）
  - page-release.md: 「生徒の名前」に当たる行は無い（#576 は「番組」のどこに入れるかの行だけ）。注記なし
  - ryoei.md 2026-11-03（RYO-01）「既存3ページ…URL は今のまま」: 注記した（D19。rh_results・rh_results_detail の URL）。r/ の公開の順・条件の行（RYO-01「`r/` を先に公開する」、RYO-14「r/ の公開は pro/ の公開の後」）は D18 の条件と両立するので注記しなかった
- 既にある記録を参照にしたもの:
  - D12: docs/decisions/cloudflare.md「2026-12-09（CHAT-1209-BKS-07）」に books/ の廃止と形（消して 404）が記録済み。D12 の行から参照した
  - D20: pros.md 2026-10-31 の K16（選手別 OGP 画像は Actions の生成で描く）と同じ向き。参照した
  - カードの末尾の行の色: pros.md・top.md に記録が無かったので、前提のとおり1行書いた
- #101 を最速で公開する決定は前提のとおり書いていない

ガイド文書のうち D1〜D25 と食い違う記述（SRV-03 で直す想定。この指示では変えない。気づいた分だけ）: CLAUDE.md「構成」の `llms.txt` は手書き（D10）・「禁止事項」の `gh-pages`（D13）・「新サイト送りの issue（親 #296）」（D3）、docs/notes/design.md「1. トーンと方針」の `theme-color` を入れない・作り込み（D9・D1）、docs/notes/cloudflare.md の見送った技術の security.txt（D25）、docs/handover.md「表の色とアクセシビリティ」（D8）・「gh-pages ブランチは触らない」（D13）。全件の洗い出しは SRV-01 の報告と SRV-03 に任せる。

### 手順3

- docs/logs/CHAT-1209-SRV-01.md の `## 報告` の状態を「判断待ち / 続き: CHAT-1209-SRV-02」にした（`## 指示` 欄は変えていない）

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-SRV-03
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-SRV-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし
- マージ: 済（126e801713。push 前に cloudflare が進んでいたので origin/cloudflare を取り込み〈衝突なし、差は docs/logs/CHAT-1209-TOP-55.md だけ〉、fast-forward で cloudflare へ。ドキュメントのみ）
- issue: なし
- 判断が必要なこと:
  - D1〜D25 と食い違うが、この指示が置き換えると書いていない既存の決定（注記していない。どちらが正かは後の決定の D で明らかなので止まらなかった。注記を足すかの判断）
    - docs/decisions/cloudflare.md 2026-09〜10 の Security Overview の提案の節「security.txt（Low）: 見送り」と、後の節の「見送った提案（security.txt・Super Bot Fight Mode）の判断は変えない」→ D25 と食い違う（cloudflare.md は未マージの work/1209-bks も変えている）
    - docs/decisions/cloudflare.md「AI クローラーへの 403（AI Crawl Control…）…設定は変えない」→ D14 で Training の設定を変える
    - docs/decisions/aio.md「`llms.txt` には、データの追加でずれる正確な件数を載せない。朝の運行で件数を更新する仕組みは作らない」→ D10 で `llms.txt` を生成に替える（#227 の題は「件数を出す」）。件数を載せるかは D10 で決まっていない
    - 新サイト送りの行で、前提に挙がっていないもの（D3 で手続きを廃止）: features.md 2026-10-05（RUN-06）「#220 と #405 は新サイト送り」（#405 は pros.md で取り消し済み）、同（RUN-07）「#235 は新サイト送り」（#235 は閉じた）、同 2026-10-10（MCK-02）「#4 は新サイト送り」、design-renewal.md 2026-11-01（PRO-17）「#642 は新サイト送り」
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b8a7d3d8）: https://github.com/retroeater/mj-logs/tree/main/guide/b8a7d3d8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b8a7d3d8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/79a03355.md
