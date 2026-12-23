# CHAT-1223-SEO-49

- 着手日時: 2026-12-23
- 対象issue: #283
- ブランチ: work/1223-seo-rule
- 着手時HEAD: 9e625c97d8

## 指示

【Claude作成】Claude Code 向け指示：題（title）の段の規則と、タイトル戦の前後の期へのリンクの決定を記録する（docs のみ）

Chat-Ref: CHAT-1223-SEO-49

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-seo-rule を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-seo-rule の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#283 の題の段の規則が決まったので、決定と規則を docs に残し、#283 に知らせる。ページと生成スクリプトは変えない（題を変える指示は、下の時期に別に出す）。

### 決定（2026-12-23、平野さん）
題の規則（#283）:
- 「日本プロ麻雀連盟」を入れる系統に、今の連盟プロ・リーグ（鳳凰戦・女流桜花・WRC・WRC-R・JPML）・タイトル戦に加えて、放送対局を入れる。例: 「第10期麻雀グランプリMAX ベスト16 B卓 | 放送対局 | 日本プロ麻雀連盟 | ryoei.pro」。採らなかった案: 今の範囲のまま／どの系統からも外す
- タイトル戦の大会と期のページの題に、分類の「タイトル戦」を入れる。例: 「第12期桜蕾戦 決勝結果 | タイトル戦 | 日本プロ麻雀連盟 | ryoei.pro」。採らなかった案: 入れない
- リーグと最強戦の下位のページ（個人成績・ランキング・順位変動・昇降級予測・対戦成績・年度別）の題は、見出し（h1）と同じく大会名から始める。例: 「鳳凰戦 個人成績 | 日本プロ麻雀連盟 | ryoei.pro」（今は「個人成績 | 鳳凰戦 | …」）。採らなかった案: 今の語順のまま
- 変える時期は2回に分ける。放送対局とタイトル戦は 2027-01-01 の月次の取得の直後、リーグと最強戦の下位のページは 2027-02-01 の効果の確かめの後。採らなかった案: 2/1 の後に全部まとめて／すぐに全部

タイトル戦の期ページの前後の期へのリンク（朝のチャット OHA の「全ページに及ぶ直し」の案14。SEO の改善案の14と同じ件）:
- 期ページに、前後の期へのリンクを足す。決勝の結果のすぐ下に、優勝者の名前とアイコン（写真）を付けたカードを2枚並べる。採らなかった案: 見出しの下に小さく置く

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 前後の期へのリンクは、2027-01-01 の URL 検査の結果を見てから作る。効き目が見込めない結果なら、作る前に平野さんに伺う（2026-12-01〈CHAT-1201-SEO-43〉の「1/1 の結果を見てから決める」に合わせた）。同じ節の「決勝メンバーへのリンク」は、期ページ 367 のうち 330 に選手ページへのリンクが既にある（チャット側が 2026-12-23 に cloudflare の HTML で数えた）
- チャット側の読み: 個別に文面が決まっている題（鳳凰戦・女流桜花のトップ〈CHAT-1223-SEO-47〉、順位変動・最強戦のトップ〈CHAT-1223-TDS-01、作業中〉）は、その文面が優先する。最強戦と番組・ログなどには「日本プロ麻雀連盟」を入れない（今のまま）
- #283 の「決めること」の3（非表示の h1 が残る 18 ページを画面に出すか）と、og:title の細かい形は、まだ平野さんに伺っていない。#283 は open のままにする
- チャット側の判断: 規則は docs/notes/ogp.md「タイトルの決め方（帰り道の実例）」の、「段の規則は #283」と書いてある項目に書く（見出しの名前は実物に合わせて直してよい）。docs/new-page-checklist.md の「title・meta description・h1…を決める」の項目は ogp.md を既に指しているので、足りなければ参照だけを直す

| 知見（起きたこと） | 選んだ層 | 理由 |
|---|---|---|
| 題の段が系統ごとに2〜5段でまちまちで、新しいページのたびに形を選んでいた（#283。チャット側が 2026-12-23 に全 4,443 ページで数えた） | 文書（docs/notes/ogp.md）。題を変える指示でテストを足す | 今はまだページが規則どおりでないので、テストを先に足すと落ちる。題を変える時に、同じコミットでテストへ移せる |

## 手順
1. docs/decisions/seo-bing.md に新しい節を足して上の「決定」を書き、2026-12-01（CHAT-1201-SEO-43）の「案B のうち #690 で足りない部分…」の行に、docs/decisions/README.md の形で置き換えの注記を付ける。ほかの決定の文書に、上の決定で置き換わる題の決定（例: docs/decisions/houou.md の「title は4画面とも…」）があれば、同じ形で注記する
2. docs/notes/ogp.md に規則を書く。「決まった規則」と「まだ変えていない系統」が読み分けられるようにする
3. #283 に、決まった規則・変える時期・残っている問い（非表示の h1 の 18 ページ、og:title の細かい形）をコメントする。本文・状態・ラベルは変えない

## 止まる条件
- docs/decisions に、上の「決定」と矛盾する 2026-12-23 より後の決定がある（それより前の決定は、置き換えの注記を付けて進める）
- 差分に docs/ 以外のファイルが入る
- 未マージの work/ ブランチが、docs/notes/ogp.md の同じ項目を変えている（docs/decisions/seo-bing.md の末尾への追記どうしは止まらない。work/1223-tds と work/1223-aiv-lead が同じ文書に追記している）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-49.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは全ブランチに無し（`git log --all --grep`）。`SEO` はこのセッションの最初の指示ではないので、識別子の重複確認は対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。#283 は open で、他セッションの着手中コメントは無し（最後は 2026-12-22T19:00Z の SEO-47 のコメント）。docs のみの指示なので0章ゲートは対象外。続きの指示ではない。「決定」欄に平野さんの判断と読めない行は無し（チャット側の判断・読みは「前提」の側にある）。知見→層→理由の表はある
- 0. 「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: `work/1223-seo-rule` はローカル・リモートとも無く、origin/cloudflare（9e625c97d8）から作成
- 止まる条件: docs/decisions に 2026-12-23 より後の節は無し。2026-12-23 の節の title・og:title の行（seo-bing.md の SEO-46・SEO-47）は上の決定と矛盾しない。未マージの work/ ブランチで docs/notes/ogp.md を変えているものは無し（`git diff --name-only origin/cloudflare...<branch>` で全件）。docs/new-page-checklist.md を変えているもの（1221-top・1223-aut-sheets・1223-gmf）はあるが、checklist は ogp.md を既に指しているので変えていない
- 1. seo-bing.md に「2026-12-23（CHAT-1223-SEO-49）」の節を足した（決定とチャット側の判断・読みを分け、まだ伺っていない問いを書いた）。置き換えの注記を付けた行（`→ 置き換え`／`→ 一部置き換え: 2026-12-23（CHAT-1223-SEO-49）`）:
  - seo-bing.md: 2026-12-01（SEO-43）の「案B のうち #690 で足りない部分…」（置き換え）
  - houou.md: HOU-02 の「title は4画面とも…」と、WRC-07 の「title『<ページ> | WRCリーグ | …』」（下位のページの語順）
  - saikyo.md: 「ほかのページ（『年度別 | 最強戦 | ryoei.pro』など）は変えない」（下位のページの語順）
  - title.md: 2026-10-17（OGR-07）の「変えるのは og:title だけ。`<title>`…は変えない」（`<title>` にも「タイトル戦」）
  - live.md: 2026-10-16 の2行「タイトル戦・期・個別の題は今のまま」（「日本プロ麻雀連盟」を入れる）
  - 注記しなかったもの: houou.md「順位変動 | 鳳凰戦 | ryoei.pro」の行（順位変動の題は TDS-01 が作業中のため）、houou.md の「前原雄大 | 成績詳細 | 鳳凰戦 | …」（選手を表示している間の題で、規則の対象か読み切れない。「未確認の項目」へ）、live.md の放送対局のトップ「放送対局 | ryoei.pro」（決定の例は個別のページだけのため。「未確認の項目」へ）
- 2. docs/notes/ogp.md「タイトルの決め方（帰り道の実例）」の「段の規則は #283」の項目から参照を外し、すぐ下に「`<title>` の段の規則」の項目を足した。「決まった規則（新しいページはこの形で作る）」「まだ変えていない系統（今の題と、変える時期）」「未決」の3つに分けた。今の題は cloudflare の HTML から写した（`live/gpmax/10/b16-a.html`「第10期麻雀グランプリMAX ベスト16 A卓 | 放送対局 | ryoei.pro」、`title/houou/41.html`「第41期鳳凰戦 決勝結果 | 日本プロ麻雀連盟 | ryoei.pro」、`houou/players/`「個人成績 | 鳳凰戦 | 日本プロ麻雀連盟 | ryoei.pro」、`saikyo/players/`「個人成績 | 最強戦 | ryoei.pro」）
- 成果物のコミット f1699454d3。差分のファイルは docs/decisions/ の5件・docs/notes/ogp.md・このログだけ（docs/ の外は0）
- 3. #283 にコメントした（https://github.com/retroeater/mj/issues/283#issuecomment-7978183725 ）。本文・状態・ラベルは変えていない
- check-assets.yml を ref work/1223-seo-rule で手動実行した（実行 51239736360、head f1699454d3）: success。docs のみなので自己レビューは対象外（docs/notes/self-review.md「対象」）
- マージ: しない。docs/notes/ogp.md に規則を足す変更は、docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」の「ガイド文（…docs/notes/…）の規則を変える・足す変更」に当たる。決定の記録だけなら当たらないが、ogp.md の項目は新しいページの作り方の規則なので判断待ちで止めた。差分に ogp.md があり「ログと決定だけ」ではないので、ログは作業ブランチにだけ置いた
- 平野さんから「マージ可 CHAT-1223-SEO-49」を受けた（2026-12-23 13:43 JST）。判断が必要なことはマージの可否だけだったので、docs/notes/branch-operations.md「「マージ可」の1行を受けたとき」の手順でマージする

- 取り込みとやり直し: origin/cloudflare を2回取り込んだ（9e625c97d8 → 675ba08140 → e485cec07f）。どちらも衝突なし。全テスト OK（skipped 1）。check-assets.yml を作業ブランチの 67da413cef で手動実行して success（実行 51249782536）。その後に入ったのは取り込みだけ。確認用の画像のフォルダは無い
- マージ: `git push origin work/1223-seo-rule:cloudflare` の出力は `e485cec07f..1eaaddc305  work/1223-seo-rule -> cloudflare`

## 報告

- 状態: 完了
- ブランチ: work/1223-seo-rule
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SEO-49.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-seo-rule
- 確認用URL: なし（docs のみ）
- マージ: 済（1eaaddc305、平野さんの「マージ可」による）
- issue: #283（コメント）
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - 放送対局のトップ（今は「放送対局 | ryoei.pro」、live.md 2026-11 の決定）にも「日本プロ麻雀連盟」を入れるか。決定の例は個別のページだけなので注記せず、ogp.md にも書いていない（仮置き）
  - 鳳凰戦の個人成績で選手を表示している間の題（「前原雄大 | 成績詳細 | 鳳凰戦 | …」、houou.md）も大会名から始めるか。決めていないと読み、注記していない（仮置き）
  - houou.md の「順位変動 | 鳳凰戦 | ryoei.pro」の行は、順位変動の題を TDS-01 が作業中なので注記していない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md
