# CHAT-1204-PRP-64

- 着手日時: 2026-12-04
- 対象issue: #641
- ブランチ: work/1204-prp
- 着手時HEAD: d39af6c9c（origin/cloudflare は 12件先）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの行の名前を直し、値を各大会の個人成績へのリンクにして、PRP-60〜64 を cloudflare にマージする
Chat-Ref: CHAT-1204-PRP-64
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、pro/ 以外の公開中のページの生成物が変わらないこと）
貼る時機: いつでも（CHAT-1204-PRP-63 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → 下の「作業ブランチ」の行 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、作業ブランチ work/1204-prp への push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1204-prp を続けて使う（CHAT-1204-PRP-63 の続き。リモートにあり未マージのはず）。リモートに無い、またはマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら止まる。origin/cloudflare が先に進んでいれば取り込んでから始める。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1204-PRP-63 のプレビューへの平野さんの直しを入れ、PRP-60〜64 の分（pro/ のトップと個別ページの見た目、カレンダーのシート、比較ページ）をまとめて cloudflare に入れる。pro/ は未公開のまま。

### 決定（2026-12-04、平野さん）
- 比較ページの「最近見た選手・お気に入り」の欄は今のまま（PRP-63 の (a)。問い29 の狙い〈個別ページで見た選手をすぐ選べる〉は既に満たされていた）
- カレンダーのシートの見出し「出演予定をカレンダーに追加（自動更新）」が 375px・360px で2行に折れるのは受け入れる
- 比較ページの行の名前を直す: 「鳳凰戦のリーグ」→「鳳凰戦」、「鳳凰戦の出場」→「鳳凰戦出場」、「女流桜花のリーグ」→「女流桜花」、「女流桜花の出場」→「女流桜花出場」、「麻雀最強戦の出場」→「麻雀最強戦出場」、「タイトル戦の決勝」→「タイトル戦決勝」
- 比較ページの値（「12回」など）を押すと、それぞれの大会の個人成績のページへ飛ぶようにする
- PRP-60〜64 を cloudflare にマージしてよい（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 行き先は、個別ページの「成績」の行のリンク（鳳凰戦・女流桜花・最強戦の個人成績）と同じ URL を使う。「タイトル戦決勝」は大会ごとの個人成績のページが無い見込みなので、個別ページの「獲得タイトル」などで既に使っている title/ の行き先があればそれを使い、無ければ押せない値のままにする（どちらにしたかをログに書く）
- 値が無い（出場なし・「—」など）の欄は押せない。リンクの見た目は、サイトの既存の表の中のリンクにそろえる
- 決定の記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-64）の節を足す。`docs/notes/pro-pages.md` も直す。前のログ `docs/logs/CHAT-1204-PRP-60.md`〜`CHAT-1204-PRP-63.md` の `## 報告` の状態の末尾に ` / 続き: CHAT-1204-PRP-64` を足す（既に続きの書かれたものは、最後の行き先を PRP-64 にする必要は無い。PRP-63 にだけ足せばよい）

## 手順
1. 比較ページの行の名前を直し、値を各大会の個人成績へのリンクにする。テストを直す・足す
2. 確かめ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため。PRP-63 で1回だけ出て再現しなかった ask の node テストの失敗が出たら、テストの名前を書く）。作業ブランチの ref で pro/ を作り直し、pro/ 以外の生成物が変わらないことを確かめる。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-64/` に置く
3. マージ: 条件を満たせば cloudflare へマージし、マージの push で動く作り直しが success か、本番の pro/ が noindex のままかを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- pro/ 以外の公開中のページの生成物に差が出た
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-64.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子: 同じ Chat-Ref のコミット無し。0章: 指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠け: なし。#641 は open（着手中コメント済み）
- work/1204-prp はリモートにあり未マージ。origin/cloudflare（12件先）を取り込み（衝突なし）
- 実装（22ba65f28 の親の feat のコミット）:
  - 行の名前: 「鳳凰戦」「鳳凰戦出場」「女流桜花」「女流桜花出場」「麻雀最強戦出場」「タイトル戦決勝」（`assets/pro.js` の `COMPARE_ROWS`）。「WRCリーグの出場」「WRC-Rリーグの出場」は決定に無いのでそのまま
  - 値のリンク: 値のある欄を `<a>` にした。行き先は個別ページの「成績」の行と同じ `/houou/players/?name=`・`/ouka/players/?name=`・`/jwrc/players/?name=`・`/wrcr/players/?name=`・`/saikyo/players/?name=`。**タイトル戦決勝は、個別ページの「すべての決勝進出」と同じ `/title/?q=<名前>` にした**（押せる）。名前の %・&・#・+・空白などの扱いは `nameQuery()` で `scripts/lib/url.py` の `QUERY_ESCAPES` と同じにした。値の無い欄（「—」）・所属・入会・段位・役職・放送対局は押せない（放送対局は大会の個人成績が無い。個別ページの「すべて（N件）」の `/live/?player=` にする選択肢はある）
  - 見た目: ランキングの表の名前（`.mj-houou-rank-name`、表の中のリンク）と同じく下線なし・字の色のまま（良い方の紺の太字も残る）
  - テスト（test_pro_compare）: 行の名前・行き先・値の無い欄と大会でない行は押せない・`nameQuery()` と Python の `name_query()` の一致を足した。修正前のコードに当てると failures=1・errors=2（worktree で確認）
- テスト: `python3 -m unittest discover -s scripts/tests` 2616 OK（AI 検索の player・redo などの失敗なし）。node --test: ask 243・pros-redirect 8・scheduler 47 すべて pass（PRP-63 で1回出た ask の失敗は出なかった）
- 再生成: regenerate-page.yml を work/1204-prp で pro_pages を指定して実行（run 47300346388、success）。変更は JS・CSS だけなので生成物の差は無く、コミットは作られなかった
- プレビュー: 22ba65f28 の Workers Builds は failure（原因はダッシュボードの中で、ここからは見えない）。その後の docs だけの push ではビルドが作られなかった。代わりに手元の `wrangler dev` で確かめた: 行の名前は決定のとおり、値のある欄だけがリンク（行き先は上のとおり）、鳳凰戦の値を押すと houou/players/ の個人成績が開く、リンクは下線なし・字の色のまま
- スクリーンショット: `docs/logs/CHAT-1204-PRP-64/compare-390-light.png`（手元の wrangler dev、390px・明るい配色）
- レビュー（新しい文脈のサブエージェント、feat と docs のコミット）:

  | 回 | 対象 | 観点 | 結果 |
  |---|---|---|---|
  | 1 | feat・docs のコミット | URL と result_rows() の一致・名前のエスケープ・リンクにしない行・cell() の DOM・CSS・テスト・docs | 要修正なし。任意: WRC・WRC-R の行だけ「の出場」が残る（判断が必要なことへ）・放送対局を `/live/?player=` にする選択肢（同）・押せることが見た目で分からない（同）・リンクの読み上げが値だけ（表の中なら分かるので軽微、そのまま）・pro-pages.md の括弧の続き（直した） |

- **マージの条件の確かめで止まった**: `git diff origin/cloudflare...HEAD` の pro/・docs/ 以外は assets/pro.js・style.css・scripts/（生成スクリプト・icons・テスト）と、**サイトマップ4つ（sitemap-live.xml・sitemap-pages.xml・sitemap-title.xml・sitemap-wayhome.xml）**。サイトマップは PRP-61 の作業ブランチでの生成（3c3863d40）で `<lastmod>` 405件が 2026-12-03 に変わったまま（ページの中身の差は無し。PRP-61 のログに記録、PRP-62 の指示で扱わないとされた揺れ）。これは「pro/ 以外の公開中のページの生成物が変わらないこと」というマージの条件に当たるので、cloudflare へはマージしていない。サイトマップの lastmod は手で書き換えない規則（CLAUDE.md）なので、こちらでは戻していない
- 決定の記録: docs/decisions/pros.md に 2026-12-04（CHAT-1204-PRP-64）の節を足した。docs/notes/pro-pages.md を直した。docs/logs/CHAT-1204-PRP-63.md の状態の末尾に ` / 続き: CHAT-1204-PRP-64` を足した（PRP-60〜62 は既に続きがある）

## 報告

- 状態: 判断待ち（マージの条件に当たったためマージせず） / 続き: CHAT-1204-PRP-65 / 続き: CHAT-1204-PRP-66
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-64.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし（22ba65f28 の Workers Builds が failure。手元の wrangler dev で確かめた）
- マージ: 未（PRP-60〜64 とも未マージ）
- issue: #641
- 判断が必要なこと:
  - **マージ**: 作業ブランチにサイトマップ4つの `<lastmod>` 405件の差（2026-12-03。PRP-61 の生成で入った揺れ）が残っていて、「pro/ 以外の生成物が変わらない」の条件に当たる。次のどれか: (a) 差を受け入れてマージ（マージの push の作り直しで値は導き直される見込み。PRP-61 のログのとおり） (b) サイトマップ4つを origin/cloudflare の版に戻すコミット（手で値を書くのではなく cloudflare の版をそのまま写す）を入れてからマージ (c) 揺れを別の issue で直してからマージ
  - 22ba65f28 のプレビューのビルドが failure だった。原因の確認（ダッシュボード）
  - 比較ページ: WRC・WRC-R の行の名前を「WRCリーグ出場」「WRC-Rリーグ出場」の形にそろえるか。放送対局の値を `/live/?player=<名前>` へのリンクにするか。値のリンクに見た目の手がかり（下線・hover など）を足すか（今は表の中のリンクにそろえて下線なし）
  - 雛形の行の欠け: なし
- 未確認の項目: プレビュー・本番での比較ページ（ビルド failure のため手元の wrangler dev でだけ確かめた）。本番の pro/ が noindex のままか（マージしていないので変わっていない）。iPhone の実機での見え方
- エラー: 22ba65f28 の Workers Builds が failure（原因不明）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1d31f9aa）: https://github.com/retroeater/mj-logs/tree/main/guide/1d31f9aa

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1d31f9aa/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md
