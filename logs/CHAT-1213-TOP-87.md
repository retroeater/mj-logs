# CHAT-1213-TOP-87

- 着手日時: 2026-12-13
- 対象issue: #254・#417
- ブランチ: work/1213-top
- 着手時HEAD: fa4576149f

## 指示

【Claude作成】Claude Code 向け指示：#254 を済みとして閉じ、#417 は成績の2ページの帯を sticky に替えて方針を design.md に書く
Chat-Ref: CHAT-1213-TOP-87
マージ: 承認済み（チャットで）。下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（平野さんがマージの可否を単独で聞いた問いで認めた。#372 の例外）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。CHAT-1213-TOP-86 のログと決定が cloudflare に入っている見込み（要確認）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1213-TOP-86 の判断待ちへの答えを実行する。(1) #254 は「済み」として閉じる。(2) #417 は、共通ナビの帯が fixed の2ページ（成績・成績詳細）を sticky に替え、「追随させないのが基本。暗い地の動画のページだけ sticky」の方針を docs/notes/design.md に書いて閉じる。

### 決定（2026-12-13、平野さん）
- #254 は済みとして閉じる（案B）。navbar.js は同期の script のままにする（ナビの無い画面を出さないため。小さくキャッシュも効く）。ナビを HTML に焼き込む案（変えるたびに全ページの再生成が要る）と、非同期にして場所を空ける案は採らない。読み込みの速さは #734 の速度の段で測り、効いていればそこで扱う
- #417 は案C: fixed の2ページ（`rh_results.html`・`rh_results_detail.html`）だけ sticky に替えて2通りにし、「追随させないのが基本。暗い地の動画のページだけ sticky」を docs/notes/design.md に書く。全部 relative の案A・全部 sticky の案B は採らない
- 下の「止まる条件」をすべて満たさなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
- 未マージの work/ との重なり（2026-12-13 16:45、チャット側が未マージの各ブランチの親が1つのコミットの変更ファイルを REST で確かめた）: `style.css` を work/1204-prp-nenpyo・work/1212-fcs-pub・work/1213-srv・work/1213-sug が、`style.min.css` を work/1212-fcs-pub・work/1213-srv・work/1213-sug が変えている。`rh_results*.html`・`navbar.js`・`assets/nav.js`・`docs/notes/design.md` を変えているものは無い。着手時に `git branch -r --no-merged origin/cloudflare` で確かめ直し、`style.css` は変える規則の行が重ならないかを見る（`style.min.css` は生成物なので、取り込みの後に作り直す。docs/notes/branch-operations.md に解き方があればそれに従う）
- 今の状態（CHAT-1213-TOP-86 の計測。要確認）: 帯の高さはどこも 48px。fixed は成績・成績詳細の2ページだけで、JS で本文を帯の高さぶん下げている。sticky は番組の一覧と各話・live/ のまとめ単位・saikyo/ の卓のページ。そのほかは relative
- 2ページは「良栄の成績」で、r/ の保留の間は今の URL・形のまま置く決定（docs/decisions/ryoei.md の 2026-12-09 の節）。この指示は帯の動きだけを変え、URL・中身は変えない
- design.md に方針を書くときの表（CLAUDE.md「Chat-Ref」の #492）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 共通ナビの帯は「追随させないのが基本。暗い地の動画のページ〈番組・live/ のまとめ単位・saikyo/ の卓〉だけ sticky。fixed は使わない」（2026-12-13 の平野さんの決定、#417） | docs/notes/design.md（共通ナビ・帯の節。無ければ近い節に1項目） | 新しいページを作るときにデザインの規定として引くもの。CLAUDE.md・handover.md に書くほど広くない |

## 手順
1. #254 に、2026-12-13 の決定（済みとして閉じる。読み込みの速さは #734 で扱う）をコメントして閉じる（REST の PATCH。「状況:」ラベルがあれば外す）
2. 成績の2ページの帯を sticky に替える（fixed を決めている CSS の規則と、本文を下げる JS・余白を片付ける。ほかのページの帯の動きは変えない）。docs/notes/design.md に上の表の方針を書く。テストを回し、全ページの再生成で中身が変わるページを確かめる
3. 止まる条件の計測（Playwright。UA に `mj-internal`。作業ブランチのプレビューか、ローカルの wrangler dev〈CLAUDE.md の起動のしかた〉で）をログに書く。差分のレビュー（docs/notes/self-review.md）の後、止まる条件をすべて満たさなければ cloudflare へマージする。docs/decisions/top.md にこの指示の「決定」節を足す。#417 に結果をコメントして閉じる（「状況: 保留」を外す）

## 止まる条件
- 前提が食い違う（fixed のページが2つでない、2ページの帯を決める規則がほかのページと共有で切り離せない、#254・#417 が Open でない、他セッションの着手中コメントがある 等）
- 2ページの帯の position が、PC（1280px）とスマホ（390px）の幅の両方で sticky にならない。または本文を下げる JS・余白が残る
- 2ページで、スクロールした後に表の見出し行・ページ内リンクで飛んだ先・Tab で移したフォーカスのどれかが帯の下に隠れる（#179 の再発）
- ほかの系統の代表ページ（relative と sticky からそれぞれ数ページ）の帯の position が変わる
- 全ページの再生成で、中身が変わるのが2ページと CSS（`style.css`・`style.min.css`）・JS のほかに及ぶ
- `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` のどちらかが通らない
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが、この指示で変えるファイルの同じ行・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突〈生成物など〉はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-87.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: `git log --all --grep='CHAT-1213-TOP-87'` は0件。雛形の行の欠けなし。手順0: 「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: リモートの work/1213-top はマージ済み（CHAT-1213-TOP-86 のログと決定は cloudflare に入っている）。ローカルは origin/cloudflare と同じ先頭（fa4576149f。`git merge --ff-only origin/cloudflare` は Already up to date）
- #254・#417: どちらも open。最後のコメントは CHAT-1213-TOP-86 のもので、他セッションの着手中コメントは無い。#417 に着手コメント 7668449879
- 未マージの work/ との重なり（`git branch -r --no-merged origin/cloudflare` の各ブランチ）: style.css を work/1204-prp-nenpyo・work/1213-srv・work/1213-sug が、style.min.css を work/1213-srv・work/1213-sug が変えている（指示文の work/1212-fcs-pub は今は未マージに出ない）。table.js・rh_results*.html・navbar.js・assets/nav.js・docs/notes/design.md・scripts/lib/page.py を変えているものは無い。style.css の変える規則との重なり: prp-nenpyo は 5509 行付近への追記、sug は 3058・6117 行付近で、別の箇所。srv は `.mj-table thead th` の規則の前後（`.mj-table td.mj-left` の削除、`.mj-table tbody tr` のコメントと `contain-intrinsic-size`、`.mj-lead` の `max-width`）を変えているが、この指示で変える規則（`body.mj-table-page nav.mj-nav-band`・`body.mj-table-page` の `padding-top`・印刷の規則）は変えていない。同じファイルの別の箇所なので止まらない（`.mj-table thead th` の `top` は srv の hunk の文脈の行に当たるので、変えずに残した）
- fixed のページ: `class="mj-table-page` を持つ HTML は rh_results.html・rh_results_detail.html の2つ（CHAT-1213-TOP-86 の計測と同じ）。規則 `body.mj-table-page nav.mj-nav-band` はこの2ページだけに当たる

### 手順1: #254

- #254 にコメント 7668450027（2026-12-13 の決定）を書き、REST の PATCH で閉じた（state: closed。「状況:」ラベルは元から無い）

### 手順2: 直し（da341466e3）

- style.css: `body.mj-table-page nav.mj-nav-band` を `position: sticky; top: 0; z-index: 1030` にした（`left`・`width` は外した）。`body.mj-table-page { padding-top }` と、印刷の規則の `body.mj-table-page { padding-top: 0 }` を消した。スキップリンクと `scroll-padding-top` のコメントの「fixed」を直した。表の見出し行の `top: var(--content-offset, 48px)` と `html:has(.mj-table)` の `scroll-padding-top` は既定値の 48px に頼る形で残した（`簡略化:` を1行）
- style.min.css: `python3 scripts/build_style_min.py` で作り直した
- table.js: 帯の高さを `--content-offset` に入れる `updateOffsets()` と resize・ResizeObserver を消した（件数の読み上げだけが残る）
- scripts/tests/test_navbar.py: `BAND_JS` から table.js を外し、`test_band_is_never_fixed` を足した（帯の position の規則は relative・sticky・sticky の3つだけ、表のページの body に padding-top が無い、table.js が `--content-offset` を入れない）。直す前の style.css では落ちる（`git show HEAD:style.css` で同じ読み取りをすると `body.mj-table-page nav.mj-nav-band` が fixed、padding-top あり）
- scripts/lib/page.py: `PAGE_TEMPLATE` の上のコメントの「固定ナビ・上余白の目印」を直した（コードは変えていない）
- docs/notes/design.md: 共通ナビの段落の後に「共通ナビの帯の position」（指示文の表の知見）を足し、HIG の箇条書きの「全ページでそろえる（#417）」と「共通ナビ（新しい形）」の成績の記述を合わせた。docs/notes/static-generation.md: `updateOffsets()` が必要という記述を直した
- `python3 -m unittest discover -s scripts/tests`: Ran 3282 tests、OK (skipped=1)。`node --test scripts/tests/js/*.test.js`: tests 174、pass 174、fail 0
- 全ページの再生成の dry_run（regenerate-page.yml、`target_page: all`・`dry_run`・`compare_ref: origin/cloudflare`。da341466e3、run 49084562247）: success。「dry_run: 再生成で変わったファイル（0 件）」「compare: 差分なし」。生成物は2ページも含めて変わらない（変わるのは style.css・style.min.css・table.js だけ）
- check-assets.yml（da341466e3、run 49084563926）: success

### 手順3: 計測（ローカルの wrangler dev、`npx wrangler dev --port 8789 --ip 127.0.0.1 --persist-to /tmp/wrangler-state`。Playwright の Chromium、UA に `mj-internal`。PC 1280×800・スマホ 390×844）

直す前（fa4576149f の作業ツリー）と直した後の、2ページの値（position・帯の高さ・帯の地・z-index・body の padding-top・`<html>` のインラインの `--content-offset`・`scroll-padding-top`・`#main` の上端、`#main` へ飛んだ後・表の途中の行へ `scrollIntoView` した後の位置、Tab を先へ 20 回・戻りへ 12 回したときのフォーカスの上端と帯〈minNav〉・見出し行〈minTh〉の下端との差の最小、隠れた数）:

直す前:

```
{"view":"pc","path":"/rh_results.html","position":"fixed","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"48px","inlineOffset":"48px","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":218,"navBottom":48},"tab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0},"shiftTab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0}}
{"view":"pc","path":"/rh_results_detail.html","position":"fixed","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"48px","inlineOffset":"48px","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":151,"navBottom":48},"tab":{"n":16,"minNav":28,"minTh":4,"hidden":0,"maxY":0},"shiftTab":{"n":12,"minNav":102,"minTh":78,"hidden":0,"maxY":0}}
{"view":"sp","path":"/rh_results.html","position":"fixed","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"48px","inlineOffset":"48px","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":218,"navBottom":48},"tab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0},"shiftTab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0}}
{"view":"sp","path":"/rh_results_detail.html","position":"fixed","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"48px","inlineOffset":"48px","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":2063,"navBottom":48},"tab":{"n":16,"minNav":93,"minTh":69,"hidden":0,"maxY":1388},"shiftTab":{"n":12,"minNav":0,"minTh":-25,"hidden":0,"maxY":1388}}
```

直した後:

```
{"view":"pc","path":"/rh_results.html","position":"sticky","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"0px","inlineOffset":"(なし)","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":218,"navBottom":48},"tab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0},"shiftTab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0}}
{"view":"pc","path":"/rh_results_detail.html","position":"sticky","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"0px","inlineOffset":"(なし)","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":137,"navBottom":48},"tab":{"n":16,"minNav":28,"minTh":4,"hidden":0,"maxY":0},"shiftTab":{"n":12,"minNav":102,"minTh":78,"hidden":0,"maxY":0}}
{"view":"sp","path":"/rh_results.html","position":"sticky","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"0px","inlineOffset":"(なし)","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":218,"navBottom":48},"tab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0},"shiftTab":{"n":0,"minNav":null,"minTh":null,"hidden":0,"maxY":0}}
{"view":"sp","path":"/rh_results_detail.html","position":"sticky","navH":48,"navBg":"rgb(255, 255, 255)","z":"1030","bodyPt":"0px","inlineOffset":"(なし)","spt":"48px","mainTop0":48,"hashMain":{"mainTop":48,"navBottom":48},"rowIntoView":{"rowTop":1939,"navBottom":48},"tab":{"n":16,"minNav":93,"minTh":69,"hidden":0,"maxY":1388},"shiftTab":{"n":12,"minNav":0,"minTh":-25,"hidden":0,"maxY":1388}}
```

- 2ページとも両方の幅で sticky。body の padding-top は 0px、`--content-offset` のインラインは無い。`#main` の上端は 48 のまま（本文の位置は変わらない）
- 600px 送った後: 帯は上端に残り、見出し行 `th` は top: 48px で帯の下端（48）に付く（下の「ほかの系統」の表の2ページの行）
- `#main` へ飛んだ後の上端は 48（帯の下端）。行への `scrollIntoView` は帯より下。Tab のフォーカスが帯の下に隠れた数は0（直す前と同じ値）。スマホの戻りの Tab で見出し行の下に 25px 入る（minTh: -25）のは直す前からで、この差分によらない（`scroll-padding-top` が帯の 48px だけで、見出し行の高さを含まない）
- 成績（rh_results.html）は表の中にリンクが無く、Tab の対象が無い
- 横のはみ出し: 両方の幅で `scrollWidth` は画面の幅と同じ（直す前の計測）

ほかの系統（ローカルの直した後と、CHAT-1213-TOP-86 の本番の値の比べ。PC・スマホとも同じ結果）:

| 系統 | ページ | ローカル（直した後） | 本番 |
|---|---|---|---|
| relative | /・/pro/・/houou/ranking/total/・/saikyo/2026/・/title/houou/39.html・/live/・/about/・/resource_efficiency.html | relative、送ると出る | 同じ |
| sticky | /wayhome/・/wayhome/0OPca1Bl5xk.html・/mtsuku/・/live/houou/39/f.html・/saikyo/2026/20260816-s1-a.html | sticky、残る、scroll-padding-top 48px（一覧は 109px） | 同じ |
| 表の2ページ | /rh_results.html・/rh_results_detail.html | sticky、残る、body の padding-top 0px、`th` は top: 48px で y=48 | fixed、body の padding-top 48px |

### 差分のレビュー（1回目。新しい文脈のサブエージェント、general-purpose。da341466e3）

渡したもの: 指示文の目的・決定・design.md に書く知見・止まる条件、`git show da341466e3`、観点（止まる条件・壊れる参照・style.min.css・足した検査・`簡略化:`・文書の古い記述・CLAUDE.md「コード規約」）。自分の結論は渡していない。サブエージェントはローカルの確認用サーバを Playwright で計った。

| 指摘 | 扱い |
|---|---|
| 要修正: 送った状態で帯の ≡ のメニューを閉じる（帯のボタンへフォーカスが移る）と、ページが半画面ぶん上へ動く。fixed のときは起きない。`html:has(.mj-table)` の `scroll-padding-top` と sticky の帯の組み合わせ。既存の sticky のページにも前からある | 直していない。再現した（下）。直す場所が全ページ共通（`assets/nav.js` か `scroll-padding-top` の持ち方）で指示の範囲を越えるので、マージせずに止めた（`## 報告`） |
| 提案: 「固定」の古い記述が残る（scripts/generate_rh_results_detail.py の 12 行のコメント、docs/notes/static-generation.md の 410 行、docs/notes/video-wayhome.md の 332 行、design.md の 106 行・page.py の 128 行・a11y-manual-check.md の 51 行の「固定ナビ」、saikyo-page-design.md の 418 行前後） | 直していない（判断待ちで止めたため。続きの指示で直す） |
| 提案: `test_band_is_never_fixed` は、セレクタが `.mj-nav-band` で終わらない規則・style.css のほかの CSS・同じセレクタの2回目を見ない | 直していない（同上） |
| 提案: 幅 346px 未満で成績詳細の表が横にはみ出すと、横に送ったとき sticky の帯が画面の右端まで届かない（320px の幅だけ。390・1280 でははみ出さない） | 直していない（同上。`left: 0` を付けるかは続きで確かめる） |
| 提案: `簡略化:` の「帯が2段になる変更をしたら」は、字の拡大などで 48px を超える場合が抜ける | 直していない（同上） |

サブエージェントが止まる条件について確かめたこと: 2ページは 1280・390 の両方の幅と明・暗の配色で sticky、body の padding-top 0、`<html>` のインラインなし。送った後の見出し行は帯の下端に付く。ページ内リンク・行への移動・Tab は帯の下に隠れない（見出し行の下に入る例は直す前の再現でも同じ件数）。ほかの系統の position は変わらない。質問欄を開く動き・≡ のシート（帯より手前）・印刷（帯は出ない、余白 0）・暗い配色は問題なし。`updateOffsets` の読み手はコードに無い。テストは全件通る。

要修正の再現（自分で。スマホ 390×844、scrollY 1500 から ≡ を押し、Esc で閉じる）:

| ページ | 押す前 | 押した後 | 閉じた後 |
|---|---|---|---|
| ローカル（直した後、sticky）/rh_results_detail.html | 1500 | 1078 | 656 |
| ローカル /live/houou/39/f.html（既存の sticky） | 1500 | 1078 | 656 |
| 本番（fixed）/rh_results_detail.html | 1500 | 1500 | 1500 |
| 本番 /live/houou/39/f.html（既存の sticky） | 1500 | 1078 | 656 |

押した時点でも動く（閉じるときのフォーカスの戻しだけではない）。本番の既存の sticky のページ（番組・live/ のまとめ単位・saikyo/ の卓の 1,800 ページ）に同じ動きがあり、この差分はそれを成績の2ページに広げる。

### 止めた判断

指示文の止まる条件の文言（position が sticky にならない・余白や JS が残る・帯の下に隠れる・ほかの系統の position が変わる・再生成の差分・テスト）にはどれも当たらない。ただし、決定の前提（CHAT-1213-TOP-86 の案C の「リスク」に書かなかった、sticky の帯のボタンを押すとページが動く不具合）が崩れたので、CLAUDE.md「ブランチ運用」（承認済みでも前提が崩れたときはマージせずに報告する）に従い、マージしていない。作業ブランチに da341466e3 を残した。#254 は決定どおり閉じた。#417 は閉じていない（「状況: 保留」もそのまま）。#417 にコメント 7668715046。

ログと決定は cloudflare へ入れていない（未マージのコードを残して判断待ちで終わるため。docs/notes/branch-operations.md「マージするとき」）。計測のスクリプトはコミットしていない（scratchpad）。確認用のサーバは止めた。

## 報告

- 状態: 判断待ち
- ブランチ: work/1213-top
- ログ: https://github.com/retroeater/mj/blob/work/1213-top/docs/logs/CHAT-1213-TOP-87.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top
- 確認用URL: プレビューなし（ローカルの wrangler dev で確かめた。成績・成績詳細。この版で見えるはずの印: 2ページの帯が sticky で、`<html>` に `--content-offset` のインラインが無い）
- マージ: 未（平野さんの判断待ち。作業ブランチに da341466e3）
- issue: #254（コメント 7668450027、閉じた）、#417（コメント 7668715046。閉じていない。「状況: 保留」のまま）
- 判断が必要なこと:
  - 成績・成績詳細の帯を sticky に替える直し（da341466e3）は、止まる条件の文言にはどれも当たらないが、マージしていない。差分のレビューで、sticky にすると「送った状態で帯の ≡（メニュー）を押す・閉じると、ページが半画面ぶん上へ動く」と分かり、再現したため（成績詳細、スマホ 390×844: scrollY 1500 → 押して 1078 → 閉じて 656。本番の fixed は 1500 のまま）
  - 同じ動きは、本番の既存の sticky のページ（番組・live/ のまとめ単位・saikyo/ の卓の 1,800 ページ）に前からある（/live/houou/39/f.html で同じ値）。原因の見立ては `html` の `scroll-padding-top: 48px` と sticky の帯の組み合わせ（帯のボタンが上端 48px の範囲にあり、フォーカスが移ると送り直される）。CHAT-1213-TOP-86 の案の「リスク」には書けていなかった
  - 案 (a)（推奨）: 帯のボタンへフォーカスが移ってもページが動かない直し（sticky の全ページが対象。`scroll-padding-top` の持ち方か `assets/nav.js` を変える。直し方は調べが要る）を先に入れ、そのうえでこの差分をマージする。理由: 既存の 1,800 ページの不具合も直り、2ページに不具合を入れずに済む
  - 案 (b): このままマージし、動きは既存の sticky のページと同じものとして別の issue で直す（2ページは、直るまで ≡ を押すとページが動く）
  - 案 (c): 2ページは fixed のままにして、この差分を取り下げる（方針の design.md への記述は「fixed は成績の2ページだけ」に書き直す）
  - レビューの提案4件（「固定」の古い記述、足した検査の見落とし、幅 320px で表がはみ出すときの帯、`簡略化:` の文言）は直していない。(a)(b) のどちらでも、続きの指示で直す
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ce9e563a）: https://github.com/retroeater/mj-logs/tree/main/guide/ce9e563a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ce9e563a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
