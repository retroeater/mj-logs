# CHAT-1201-PRP-37

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 8ad7c5dfa

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチ work/1101-prp-pub に cloudflare（11/4 以降の約2,000コミットと、公開の前に入れた変更）を取り込み直し、公開の段の変更を今の形に通し直す。マージはしない Chat-Ref: CHAT-1201-PRP-37 マージ: 判断待ちで止まる（このブランチのマージが pro/ の公開になる。告知動画の後に、別の指示でマージする） 貼る時機: いつでも（新しいセッションを推奨〈衝突が多く、読む量が多いため〉。毎朝の作り直し〈日本時間の朝6時〜8時ごろ〉と重なる時間は避ける） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（公開の準備のため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なので merge で取り込む（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。衝突の解き方は下の「決定」と「前提」のとおり。そこに書いていない衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-33・CHAT-1201-PRP-36 のログの `## 報告` で、公開の前に入れる変更（画面: PRP-23・25・26・31、AI 検索: PRP-29・35）が cloudflare に入っていることを確かめる（入っていなければ何もせず止まる）。CHAT-1104-PRP-20 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1201-PRP-37` を足して push する。

目的
公開の日を「公開のマージを1本出すだけ」にする。公開のブランチは 2026-11-04（CHAT-1104-PRP-20）のままで、cloudflare から大きく遅れている。cloudflare の今の形を土台に、公開の段の変更（pro/ を外に見せる変更と、公開中のページから pro/ の個別ページへ人を送る変更）を通し直す。番号は CHAT-1130-PRP-21 のログの「5. レビューの表」の番号。
決定（平野さん）

* 2026-11-30（O7）: 取り込み直しは、cloudflare の今の形を土台に、公開のブランチの変更（個別ページへのリンクなど公開の段）を通し直す形で Code が解く。解いた箇所はログに引用し、書いていない衝突は止まる
* 2026-11-30（S6）: 個人成績の名前の面は「写真＝連盟プロの個別ページ、アイコン＝SNS」。在籍者（slug がある人）は写真が `/pro/<slug>/` へ、それ以外は写真にリンクなし。SNS のアイコンはどちらも出す（鳳凰戦・女流桜花・WRC リーグ・WRC-R・最強戦で同じ形）
* 2026-11-30（S11）: 成績ページの写真から個別ページへのリンクに、押したときの反応を最強戦と同じ形で足す（読み上げの文は「<名前>の連盟プロのページ」のまま）
* 2026-11-30（E19）: 写真のリンク切れの点検は続け、対象を旧ページから pro/ に替える（公開のブランチの準備が今の形と合うかを確かめる）
* 2026-11-30（O13）: 退会・改名の後、成績ページと帰り道の写真のリンクが次の週次の作り直しまで 404 になりうる点は受け入れ、コードに `簡略化:` で上限を書く
* 2026-11-04〜12-01: cloudflare に未公開のまま入れたもの（PRP-11・13・17・23・25・26・31・33）と AI 検索（PRP-36）は、cloudflare の形を正とする。pro/ のトップの質問欄は戻さない
* 2026-11-04: live/ の公開のブランチとの衝突（`sitemap-pro.xml` と `sitemap-live.xml` を同じ行に足したもの）は両方を残す。docs/decisions・docs/logs の追記どうしは両方を残す
* この指示ではしないもの（次の指示で行う）: AI 検索の選手のカードの行き先と名簿の拡大（K1・K2・K3）、`llms.txt` の連盟プロの行の AI 検索の句（K10・E4）、末尾「/」の 301（L16）、公開の日の手順の更新（E8・E12・O11）

前提（チャット側。平野さんの決定ではない）

* 衝突の見込みと解き方の見立ては、PRP-21 のログの「2. 取り込みの見込み」と表の S1〜S4・L7・L8・L12・E2・E5・T1・O4〜O9 の行。生成物でない衝突は、最強戦の2ファイル（`scripts/generate_saikyo_pages.py`・`assets/saikyo.js`）・live/ の2ファイル・`llms.txt`・`docs/notes/github-actions.md` の見込み。11/30 以降の変更（`assets/league.js`・`scripts/generate_houou_pages.py`〈PRP-25〉、`assets/pro.js`・`scripts/generate_pro_pages.py`〈PRP-23・31〉、`style.css`〈PRP-26〉、`.github/workflows/regenerate-saikyo.yml`〈PRP-27・30〉）でも増える
* ファイルごとの向き:
   * pro/ の生成・JS・CSS・docs: cloudflare の形を土台に、`docs/notes/pro-pages.md`「未公開のまま入れたものと、公開のマージで入れるもの」の公開の段だけを通す（noindex を外す・canonical・`sitemap-pro.xml`・navbar の行き先・`index.html` のサイドメニュー・転送の Worker・OGP など）
   * 4大会と最強戦の名前の面: 上の S6 の形。slug の判定は `scripts/lib/pro_search.py`（`load_slugs()`・`page_path()`）。新しい判定は作らない
   * live/ の対局ページの選手のカード・title/ の期ページの決勝メンバー・順位変動・帰り道: cloudflare の今の形に、行き先（在籍者は `/pro/<slug>/`）だけを通す（PRP-19・20 の形）
   * `workers/ask/`・`assets/nav.js`・`assets/top_ask.js`・AI 検索のデータ: cloudflare の側をそのまま取る（この指示では変えない）
   * `llms.txt`: cloudflare の行を土台に、サイトマップの行の `sitemap-pro.xml` の句と、連盟プロの行（今の pro/ に合う文。質問欄の記述は入れない。牌譜の行は戻さない）だけを足す
   * ワークフロー・`scripts/update_sitemap_lastmod.py`・`check_image_links`: cloudflare の形を土台に、`sitemap-pro.xml`・pro/ の点検の対象だけを通す。`regenerate-page.yml` の冒頭のコメントの workflow_call の呼び出し元に、最強戦の再生成を書き足す（PRP-30 の報告。コメントだけ）
   * 生成されたページ・データ（pro/・title/・順位変動・4大会・live/・wayhome/・`sitemap*.xml`・`workers/pros-redirect/data.json`）: 解いた後のスクリプトで作り直す。`sitemap*.xml` の lastmod は手で書き換えない
* 区分②の行のうち取り込み直しで片付くもの（O3・O8 の pro の分・O20〜O24・E11・S17・S25・T16 など）は、PRP-21 の表の「Code の見立て」を読んで、この指示の中で一緒に片付けてよい（片付けた番号と、残した番号を報告に書く）
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

手順

1. `origin/cloudflare` を取り込み、上の向きで衝突を解く。解いたファイルごとに、土台にした側・通した変更・解いた後の該当箇所の引用を `## 経過` に表にする。S11・O13 を入れ、検査を足す（足した検査は修正前のコードで失敗することを確かめる）
2. `regenerate-page.yml` で作業ブランチの全ページを作り直す（`check` で止まらないこと）。変えたワークフローは、docs/notes/github-actions.md「ワークフローを変更したとき」のとおり作業ブランチで手動実行して確かめる（`regenerate-sitemap.yml` で `sitemap-pro.xml` が読めること、`check-image-links.yml` を書き込まない形で動かして pro/ の節が出ること）
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests` と `node --test 'workers/*/test/*.test.mjs'`）。cloudflare と作業ブランチの生成物の差分を、同じデータで比べて種類ごとに数えた表（PRP-21 の O20 の方法。見込み: pro/ は公開の段の差分、4大会・最強戦・live/・title/・順位変動・帰り道は在籍者の行き先、`sitemap-pro.xml`・転送の Worker のデータが新しいファイル。ほかが出たら止まる）。リンク先の slug に `pro/<slug>/index.html` が全部あること。プレビュー（付かなければローカル）で、`pro/`・`pro/sho.shiratori.23/`・4大会と最強戦の個人成績1つずつ・live/ の対局ページ1つ・title/ の期ページ1つ・帰り道の各話1つを、360px と広い幅・ライトとダークで見る。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」のうち docs/decisions に無いものを足し、`docs/notes/pro-pages.md`「公開のマージ」と #641 の本文を今の残りに合わせる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 0章の確かめで、公開の前に入れる変更が cloudflare に入っていない
* 上に解き方を書いていない衝突が出た（解かずに、衝突したファイルと両側の変更の要点を書いて止まる。上の向きで機械的に決まるものは進めてよい）
* cloudflare に未公開のまま入れたもの・AI 検索の変更が、取り込みの後で消えている・古い形に戻っている（公開のブランチの古い側を取ってしまった印）
* 生成物に、見込みで説明できない差分が出た。または、リンク先の slug に `pro/<slug>/index.html` が無いものが1つでもある
* テストが落ちる、`check` が止まる、ワークフローの手動実行が失敗する（取り込みと解き方で直せる範囲は直してよい。直せなければ止まる。一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
* この指示では `cloudflare` へマージしない（完了の報告は「判断待ち」）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、平野さんがプレビューで見るページと見どころを表で書く
* マージは冒頭の「マージ:」の行のとおり（しない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-37.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8ee10b05）: https://github.com/retroeater/mj-logs/tree/main/guide/8ee10b05

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8ee10b05/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/8ee10b05.md
