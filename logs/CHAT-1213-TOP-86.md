# CHAT-1213-TOP-86

- 着手日時: 2026-12-13
- 対象issue: #254・#417
- ブランチ: work/1213-top
- 着手時HEAD: 878ef43e2c

## 指示

【Claude作成】Claude Code 向け指示：#254 を閉じ、#417（共通ナビの position）の今の状態を計り直して案を出す（調べだけ）
Chat-Ref: CHAT-1213-TOP-86
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい（ログ・決定と issue のコメントだけ。コード・CSS・生成物は変えない）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。work/1213-top は CHAT-1213-TOP-85 で使いマージ済み（要確認）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
(1) #254（navbar.js の `document.write` をやめる）は済んでいる見込みなので、確かめて閉じる。(2) #417（共通ナビの position をサイト全体でそろえる方針）を決めるため、今の本番の状態を計り直し、案を得・損・推奨つきで出す（調べだけ。直しは平野さんの決定の後の別の指示）。あわせて CHAT-1213-TOP-85 のログの「判断が必要なこと」に答えを書く。

### 決定（2026-12-13、平野さん）
- #254・#417 に着手する

### 前提（チャット側。平野さんの決定ではない）
- #254: CHAT-1211-TOP-63〜65 で navbar.js の `document.write` をやめた（今の navbar.js に `document.write` はコメントの2か所だけ。cloudflare の db6d8fbb でチャット側が grep した）。#254 の本文の「手書きページ」の扱いも含めて、残りが無いかを確かめる（要確認）
- #417: 本文は 2026-09-19 の計測（fixed・sticky・relative の3通り、19ページ）で、「新サイト送り」にしていた。その後、2026-12-09 に「新サイト送り」の手続きと「現行サイトに作り込みすぎない」の前提は廃止された（包括レビューの平野さんの決定。docs/decisions の該当の節で確かめる）。共通ナビも細い帯（`nav.mj-nav-band`）に作り替わり、style.css には帯が `position:fixed` のページ群の記述がある（724行目ごろ）。本文の計測はもう古い見込み
- 計り方: 本番の各系統の代表ページ（トップ・pro/ の一覧と個別・houou/・ouka/・jwrc/・saikyo/・title/・live/・番組〈wayhome/・exam/・mtsuku/〉・log/・calendar/・牌効率・成績・辞書・404 など。系統の一覧は docs/notes/static-generation.md「ページの一覧」で Code が決める）で、帯の computed の position・高さ（PC とスマホの幅）・スクロールしたときに帯が画面に残るか・`scroll-padding-top`・表の見出し行の sticky との関係を計る（Playwright。UA に `mj-internal`）。どの CSS の規則が position を決めているかも書く
- チャット側の判断（CHAT-1213-TOP-85 の「判断が必要なこと」への答え）: (1) レビューを受けていない最後のコミット cd1fc9f21e（`簡略化:` のコメントの文言だけ）は指示の例外どおりで、そのままでよい (2) 項目 6 の検査が似た名前のクラスも数える件は、足したときに誤って落ちる側（気づける）なので別の issue にしない

## 手順
1. CHAT-1213-TOP-85 のログ（`docs/logs/CHAT-1213-TOP-85.md`）の `## 報告` の「判断が必要なこと」を「なし（回答: …）」に直す（回答は前提のチャット側の判断）。#254 の本文の対応案と今の navbar.js・手書きのページを照らし、残りが無ければ、済んだ指示（CHAT-1211-TOP-63〜65）をコメントして閉じる（REST の PATCH。「状況:」ラベルがあれば外す）。残りがあれば閉じずに、残りを報告に書く
2. #417 の今の状態を、前提の計り方で計る。結果を系統ごとの表にしてログの `## 経過` に書く
3. 計った結果をもとに、そろえる案を3つまで出す（例: 全部 sticky・全部 fixed・追随させない。それぞれ、直す箇所の数・表の見出し行の sticky やページ内リンクとの関係・スマホの縦の幅への影響・リスクを書き、推奨と理由を付ける）。#417 に、計り直した結果と案をコメントする（本文・状態・ラベルは変えない）。docs/decisions/top.md にこの指示の「決定」節を足す

## 止まる条件
- 前提が食い違う（#254・#417 の状態が見込みと違う、他セッションの着手中コメントがある 等）
- コード・CSS・生成物を変える必要が出た（この指示は調べだけ）
- 本番を計れない（Playwright が動かない・本番に届かない）: 計れた範囲を書いて報告する
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に #417 の案（推奨つき）を書く
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-TOP-86.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミット: `git log --all --grep='CHAT-1213-TOP-86'` は0件。雛形の行の欠けなし。手順0: 「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: リモートの work/1213-top はマージ済み、ローカルは origin/cloudflare の祖先。`git merge --ff-only origin/cloudflare`（878ef43e2c）
- #254: open、コメント0件、「状況:」ラベルなし。#417: open、ラベル「状況: 保留」、最後のコメントは CHAT-1209-SRV-06（#734 の子、段11 に結び付け）。どちらも他セッションの着手中コメントは無い。着手コメント 7667634492（#254）・7667634608（#417）
- 「新サイト送り」の廃止: docs/decisions/site-review.md の D3（「新サイト送り」の手続きを廃止する）と、#417 のコメント 7540448670（2026-12-09、新サイト送りを取り消した）で確かめた。前提と合う

### 手順1: CHAT-1213-TOP-85 のログと #254

- docs/logs/CHAT-1213-TOP-85.md の `## 報告` の「判断が必要なこと」を「なし（回答: …）」に直した（回答は指示文の前提のチャット側の判断 (1)(2)）
- #254 は閉じなかった（残りがある）。本文の対応案・効果と今の実物を照らした結果:
  - 済: `navbar.js` の `document.write` は無い（`grep -rn document.write` はコメント2か所〈navbar.js の 7・135 行〉と scripts/tests/test_navbar.py の、消えたことの確かめだけ）。帯は `document.currentScript.after(nav)` で差し込む。`data-search="off"` は全ページから消えている（docs/notes/static-generation.md「navbar.js と検索欄」）
  - 残り: ナビは焼き込んでいない。`navbar.js` は今も `<body>` 直下の同期の `<script src>`（scripts/lib/page.py の 138・166 行）で、リポジトリの 3,798 の HTML（`grep -rl navbar.js --include=*.html`）が読む。パーサを止める点は変わらない。同期は意図どおり（navbar.js の冒頭のコメント: 後から差し込むと一瞬ナビの無い画面が出る）。「JS 1本減」も未達（`assets/nav.js` を後から読む）。`scripts/nav.json` は無く、項目の正は `navbar.js` の `NAV_ITEMS`
  - #254 を扱った決定は docs/decisions・docs/notes に無い（`grep -rn '#254'` は0件）
  - #254 にコメント 7667683468（済んだこと・残っていること・決めること）。状態・ラベルは変えていない

### 手順2: #417 の計り直し

本番（ryoei.pro）を Playwright（Chromium、UA に `mj-internal`）で計った。PC 1280×800、スマホ 390×844。ページを読んだ後に 600px（短いページは送れるだけ）送り、帯 `nav.mj-nav-band` の computed の position・高さ・送った後に画面に残るか、`html` の `scroll-padding-top`、`body` の `padding-top`、帯のほかの sticky の要素、帯に当たる position の規則（CSSOM で `nav.matches()`）を取った。40 ページ＋追加2ページ（live/ のまとめ単位・pro/ の個別）で、どれも 200（404 のページは 404）。帯の高さは全ページ・両方の幅で 48px。PC とスマホで position・残るかどうかの違いは無かった。

| 系統 | 計ったページ | position | 送った後 | scroll-padding-top | body の padding-top | 帯のほかの sticky |
|---|---|---|---|---|---|---|
| トップ | / | relative | 出る | auto | 0 | なし |
| pro/ | /pro/・/pro/ai.fujita.37/・/pro/compare/ | relative | 出る（比較は短くて送れない） | auto | 0 | 一覧の `th` が top: 0 |
| houou/・ouka/・jwrc/・wrcr/ | /houou/・/houou/leagues/・/houou/players/・/houou/forecast/・/houou/ranking/total/・/ouka/・/jwrc/・/wrcr/ | relative | 出る（読んだ直後に短いページは送れない） | auto | 0 | なし |
| saikyo/（トップ・年度・個人成績・ランキング・対戦成績） | /saikyo/・/saikyo/2026/・/saikyo/players/・/saikyo/ranking/final/・/saikyo/vs/ | relative | 出る | auto | 0 | なし |
| saikyo/ の卓のページ | /saikyo/2026/20260816-s1-a.html | sticky | 残る | 48px | 0 | なし |
| title/ | /title/・/title/houou/・/title/houou/39.html | relative | 出る | auto | 0 | なし |
| live/（トップ・タイトル戦・期） | /live/・/live/houou/・/live/houou/39.html | relative | 出る（後ろ2つは短くて送れない） | auto | 0 | なし |
| live/ のまとめ単位 | /live/houou/39/f.html | sticky | 残る | 48px | 0 | なし |
| 番組の一覧 | /wayhome/・/exam/・/mtsuku/・/study/ | sticky | 残る | 109px（帯 48 ＋ 絞り込みバー） | 0 | `div.mj-filterbar` が top: 48px |
| 番組の各話 | /wayhome/0OPca1Bl5xk.html・/exam/-PoeE0Bm2sE.html・/mtsuku/2FOsXsIqTAA.html | sticky | 残る | 48px | 0 | なし |
| log/・calendar/ | /log/・/calendar/ | relative | 出る（calendar は短い） | auto | 0 | なし |
| 牌効率・辞書 | /resource_efficiency.html・/resource_dictionary.html | relative | 出る（辞書は短い） | auto | 0 | なし |
| 成績・成績詳細 | /rh_results.html・/rh_results_detail.html | fixed | 残る | 48px | 48px | `th` が top: 48px |
| r/・about/ | /r/・/about/ | relative | 出る | auto | 0 | about/ の `th` が top: 0 |
| 404 | /no-such-page-mj-internal | relative | 短くて送れない | auto | 0 | なし |

position を決めている規則（style.css）:

- relative: `.mj-nav-band { position: relative }`（既定。ほかの規則が当たらない）
- sticky: `body:has(.mj-video-page) nav.mj-nav-band { position: sticky; top: 0; z-index: 1020 }`（#188・#216。暗い半透明の地）。`scroll-padding-top` は `html:has(.mj-video-page)`・`html:has(.mj-video-list)`・`html:has(.mj-saikyo-table-page)` が `--mj-nav-h`（video_wayhome.js・wayhome_episodes.js・assets/live.js・assets/saikyo.js が実測して入れる）で決める
- fixed: `body.mj-table-page nav.mj-nav-band { position: fixed; z-index: 1030 }`。`body.mj-table-page { padding-top: var(--content-offset, 48px) }` と `html:has(.mj-table) { scroll-padding-top }`、`th` の `top: var(--content-offset, 48px)`（`--content-offset` は table.js が入れる）

リポジトリの HTML の数（`grep -rl`）: `navbar.js` を読むのは 3,798。`class="mj-table-page` は2（成績・成績詳細）。`mj-video-page` は 1,800（live 971〈すべてまとめ単位の深さ〉・saikyo 665・mtsuku 62・wayhome 47・study 41・exam 14）。残りの 1,996 が relative。

#417 の本文（2026-09-19）との違い: saikyo/（トップ・年度）・title/ は fixed → relative、live/ のトップ・タイトル戦・期は sticky → relative（新しい形のページに作り替わった）。fixed は jpml_pros・jpml_titles が無くなり2ページだけ。帯の高さは PC 80px・スマホ 56〜95px → どれも 48px。

計るときに出たプロキシの拒否（static.cloudflareinsights.com ほか2つの外部ホスト）は計測の対象外（帯と CSS は ryoei.pro から読めている）。

### 手順3: 案

#417 にコメント 7667683592（計り直した結果と案 A・B・C、推奨 C）。本文・状態・ラベルは変えていない。案は `## 報告` の「判断が必要なこと」にも書いた。docs/decisions/top.md に「2026-12-13（CHAT-1213-TOP-86）」の節を足した。

差分は docs/logs（このログと CHAT-1213-TOP-85.md）と docs/decisions/top.md だけ（コード・CSS・生成物は変えていないので、自己レビューの対象外）。計測のスクリプトはコミットしていない（scratchpad。一度きりの調べ）。

## 報告

- 状態: 判断待ち / 続き: CHAT-1213-TOP-87
- ブランチ: work/1213-top
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-TOP-86.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-top
- 確認用URL: なし
- マージ: ログと決定のみ（docs/logs の2ファイルと docs/decisions/top.md）
- issue: #254（コメント 7667683468。閉じていない）、#417（コメント 7667683592。本文・状態・ラベルは変えていない）
- 判断が必要なこと:
  - #254 は残りがあり、閉じていない。`document.write` はやめた（CHAT-1211-TOP-63〜65）が、ナビの焼き込みはしておらず、`navbar.js` は今も同期の script で全 3,798 ページのパーサを止める（ナビの無い画面を一瞬も出さないための今の形）。(a) 帯の HTML を `lib/page.py` で焼き込むところまで進めるか (b) `document.write` をやめたことで済みとして閉じるか（回答: (b)。#254 は済みとして閉じる。navbar.js は同期の script のまま〈CHAT-1213-TOP-87〉）
  - #417 の今の状態: 帯の高さはどこも 48px。position は relative 1,996 ページ（新しい形のページ全部）・sticky 1,800 ページ（番組の一覧と各話、live/ のまとめ単位、saikyo/ の卓のページ）・fixed 2ページ（成績・成績詳細）（回答: 案C〈CHAT-1213-TOP-87〉）
  - #417 の案A: 全部 追随させない（relative）。sticky と fixed の規則と、帯の高さを入れる JS・余白を片付ける。1,802 ページでスマホの縦が 48px 広がるが、長いページでメニューへ戻るのに上まで送る必要が出る（回答: 採らない。案C〈CHAT-1213-TOP-87〉）
  - #417 の案B: 全部 sticky。relative の 1,996 ページで帯の地・z-index・帯の下に開く質問欄の位置・表の見出しの `top`・`scroll-padding-top` を直す。スマホの縦が 48px（844px の 5.7%）狭くなり、直しの漏れでフォーカスが帯の下に隠れる（#179 の再発）リスクがある（回答: 採らない。案C〈CHAT-1213-TOP-87〉）
  - #417 の案C（推奨）: fixed の2ページだけ sticky に替えて2通りにし、「追随させないのが基本。暗い地の動画のページだけ sticky」を docs/notes/design.md に書く。理由: JS で本文を下げる fixed は2ページだけで、やめれば fixed か sticky かの論点が消える。relative と sticky は系統と見た目で分かれていて混ざっていない。A・B は 1,800 ページ以上の動きを変えて得るものが「1通り」だけ（1通りにするなら、漏れが害にならない A のほうが B より安全）。成績の2ページを #734 の全体の直しで作り替える予定なら、そのときに relative にして C の直しは省ける（回答: 案C を採る〈CHAT-1213-TOP-87〉）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d0cd1577）: https://github.com/retroeater/mj-logs/tree/main/guide/d0cd1577

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d0cd1577/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/702e871a.md
