# CHAT-1209-SRV-16

- 着手日時: 2026-12-09
- 対象issue: #702（出どころのコメントのみ）
- ブランチ: work/1209-srv
- 着手時HEAD: 4047670fc2（origin/cloudflare と同じ）

## 指示

【Claude作成】Claude Code 向け指示：ガイド文書の直しの2本目（design.md の方針の書き直し・退役した new-site-design.md からの移し・handover と CLAUDE.md の古い行の片付け・選択肢を出す前の検索の行の統合）
Chat-Ref: CHAT-1209-SRV-16
マージ: 判断待ちで止まる（ガイド文書の規則を変える・足す指示のため。平野さんが差分の要点を見てから、マージの指示を別に出す）
作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: CHAT-1209-SRV-15 のマージの後（cloudflare に ee03f378dd が入っていること）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。`git merge-base --is-ancestor ee03f378dd origin/cloudflare` が偽なら、何もせず止まる。

## 目的

包括レビューの後の決定（docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の D4〜D9・D13、CHAT-1209-SRV-14 の節）のうち、ガイド文書に未反映の分を入れる。コード・生成物・テスト・hook・ワークフローは変えない。

### 決定（2026-12-09、平野さん）

- 「平野さんに選択肢を出す前に、主題の語で docs/decisions を検索する」の行（CHAT-1209-SRV-14 で docs/notes/chat-routines.md「指示の種類ごとの確かめ」に足した行）は、docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」の既存の行「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み…」に統合し、chat-routines.md の行は消す（案B。今のまま chat-routines.md に置く案A・両方に残す案C は採らない。選択肢を出すのは会話の途中なので、毎回読む文書に置くため）
- 次の既決は、この指示で文書に反映する（決定そのものは記録済み。重ねて記録しない）
  - docs/decisions/site-review.md の CHAT-1209-SRV-02 の節の D4（トーン）・D5（動き）・D6（押した手応えの方針。未実装）・D7（選手の一覧と写真）・D8（コントラストの表と handover の節の削除）・D9（`theme-color` を入れる方針。未実装）・D13（`gh-pages` ブランチの廃止）
  - 同じファイルの「カードの末尾の行の色（文字は本文の色、違いは矢印の向きだけ、青は文の中のリンクだけ）」（PRP のチャットの決定、2026-12-09）
  - 同じファイルの CHAT-1209-SRV-14 の節: 退役した docs/new-site-design.md から今も有効な決まりを移すこと、docs/handover.md 6章の退役の行を同時に消すこと

### 前提（チャット側。平野さんの決定ではない）

- CHAT-1209-SRV-14 の決定の文は「今も有効な4件」と言いながら、5つの決まり（URL の構造を保つ／ページごとに内容が分かるタイトル／スパークラインは使わない／画面設計の原則／`scripts/lib/sheets.py` の汎用性を保つ）を名指ししている。数え違いとみて、名指しの5つを移す（URL の構造は §7 と §9 の後半「URL 構造を変える改善は慎重に」を1つにまとめる）。「一度に描画する行数を抑える」は移さない。レーダーチャートは #702 に出どころ（docs/new-site-design.md の節の見出し）を1行コメントする（issue の本文・状態・ラベルは変えない）
- 移す先はチャット側の案。実物に合わせて変えてよい（変えたら報告に書く）: スパークライン・画面設計の原則 → docs/notes/design.md「1. トーンと方針」、ページごとのタイトル → docs/notes/design.md か docs/notes/ogp.md（`<title>` の段の規則は #283 で後に決めるので、ここは原則の一句だけ）、URL の構造 → docs/notes/redirects.md、`sheets.py` の汎用性 → docs/notes/static-generation.md
- design.md「1. トーンと方針」の表は、出典が `docs/new-site-design.md` の行を、決定の文面（D4・D5・D7・D9）に書き換え、出典を docs/decisions/site-review.md の節にする。D6 と D9 は「方針（未実装）」として書き、値（押した色・帯の色）は書かない（見本を並べてから決める）。「作り込み」の行は今のままでよい。カードの末尾の行の色は「4. 部品」に1行で足す
- D8 のコントラストの表は design.md「2. 色」に置く（面の上 7:1、地の上の灰色と濃色のページ 4.5:1、フォーカスの枠・境界 3:1。値は `style.css` の実物と今の表の行で確かめ、食い違えば直さずに報告）。docs/handover.md 4章「表の色とアクセシビリティ」の節は消す（参照している箇所を `grep` し、design.md へ付け替える）
- D13: docs/handover.md 2章の旧環境の行の「`gh-pages` ブランチは4章」、4章「gh-pages ブランチは触らない」の節、CLAUDE.md の「`gh-pages` ブランチに触らない」の行を消す（ブランチの削除は、マージの後に平野さんが手作業で行う）。`.claude/hooks/mj-git-guard.py` の `gh-pages` の判定と、それを説明する docs/notes/skills.md の表の行は、この指示では変えない（hook はブランチが消えた後も害が無い。外すかは報告に書いて後で伺う）
- docs/handover.md 3章「タスク管理」の「#296 の本文と今の子は1件ずつ振り直す（4章）」は済んだ（CHAT-1209-SRV-06）とみて、「#296 は閉じた。全体の直しの親は #734」の趣旨に直す（#296 が closed・#734 が open であることを REST で確かめ、食い違えば直さずに報告）
- B の統合の文面の案（chat-side-operations.md の既存の行を書き換える。理由の一句は残す）: 「平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み、主題の語で docs/decisions 全体も検索して、既決があれば示したうえで置き換えるかを伺う。選択肢の説明に平野さんが言っていない仕様を足さない。…（以下は今の行のまま）」
- 上限のある文書（CLAUDE.md・handover.md・chat-side-operations.md）は、足す前と後のバイト数を測る。chat-side-operations.md が `check-assets.yml` の純増の検知に当たるなら、同じ量を docs/notes/ の各文書へ移す（同文書の冒頭の規則）
- 知見 → 選んだ層 → 理由（docs/decisions/operations.md に、この指示の節として書く）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 選択肢を出す前の既決の検索は、会話の途中で行うので、指示を書く場面でしか読まない chat-routines.md では効かない | ガイド文: chat-side-operations.md の既存の行に統合 | 毎回読む文書の1行にまとめ、重なりを消す。会話の中の手順なので、テスト・hook では確かめられない |
| 退役した new-site-design.md の決まりのうち今も有効なものが、退役した文書にしか無い | 推論的センサー: 各分野の docs/notes/ の文書 | 作る・直す前に開く文書に置けば、退役した文書を読まずに済む。計算的センサー（テスト）に落とせる決まりではない |

## 手順

1. 範囲の文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/new-site-design.md〈読むだけ〉）の今の内容を読み、「前提」の書き換え先と、`new-site-design`・`gh-pages`・「表の色とアクセシビリティ」・「振り直す」を指している箇所を `grep` で洗い出してログに一覧で書く。`git branch -r --no-merged origin/cloudflare` の未マージの work/ ブランチと、変えるファイルの節の重なりを見る。上限のある3文書のバイト数を測る。
2. 直す（コミットはまとめてよい。ログとは分ける）:
   (1) design.md の方針の書き直し（D4〜D9・カードの末尾の行の色）と、handover.md 4章「表の色とアクセシビリティ」の削除
   (2) new-site-design.md の5つの決まりを移し、handover.md 6章の退役の行を消す。#702 に出どころのコメントを書く
   (3) handover.md 3章の #296 の行・`gh-pages` の行と節（handover.md・CLAUDE.md）の削除と、選択肢を出す前の検索の行の統合（chat-side-operations.md を直し、chat-routines.md の行を消す）
   `python3 -m unittest discover -s scripts/tests` を回す。docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-16）` の節で「決定」を、docs/decisions/operations.md に上の表を書く。
3. `## 報告` の「判断が必要なこと」に、直した節ごとの直す前と後の文面（全文）、移した5つの決まりの移し先の表、上限のある3文書のバイト数の前後、hook と skills.md の `gh-pages` の扱いを書く。マージせずに止まる。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に ee03f378dd が入っていない
- 書き換える行が、決定（docs/decisions/site-review.md の上の節）と食い違っていて、どちらが正か判断が要る（足さずに報告）。同じ趣旨の行があるだけなら、置き換え・拡張してよい（処理を報告に書く）
- D8 の基準と `style.css` の実物が食い違う（直さずに報告）
- 範囲の外（スクリプト・hook・ワークフロー・テスト・公開対象のファイル）の食い違いは直さずに報告に書く。範囲の内（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/new-page-checklist.md・docs/logs/_template.md・docs/decisions/・docs/logs/）の直しは進めてよい
- 未マージの work/ ブランチが、変える文書の同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。両方の変更が両立する衝突〈追記どうし・隣り合う行〉は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる）
- テストが落ちる

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（マージしない。ログと決定の扱いは docs/notes/branch-operations.md「マージするとき」に従う）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0章: 指示欄の末尾が指示文の最後の行と一致。ee03f378dd は origin/cloudflare の祖先。同じ Chat-Ref のコミットなし。雛形の行の欠けなし。work/1209-srv はローカル・リモートとも origin/cloudflare（4047670fc2）と同じ
- 1章（洗い出し）:
  - `new-site-design` を指す箇所（docs/logs・docs/decisions を除く）: docs/handover.md 4章「現行サイトを育てて新サイトにする」（退役の事実の1文。残した）・6章の退役の行（消した）、docs/notes/design.md §1 の表・濃色固定の例外の表・§2 の濃色トークン・濃色のコントラスト・トークンの命名の行、docs/notes/video-wayhome.md（4か所。経緯の記述）、docs/lighthouse-baseline.md（3か所。経緯）、docs/astro-migration-study.md（1か所。退役した文書）、scripts/generate_wayhome_episodes.py・scripts/generate_video_wayhome.py のコメント（範囲の外）
  - `gh-pages` を指す箇所: CLAUDE.md「禁止事項」の行（消した）、docs/handover.md 2章の旧環境の行・4章の節（消した）、docs/notes/skills.md の hook の表の行（変えない）、`.claude/hooks/mj-git-guard.py`（範囲の外。変えない）、scripts/tests/test_git_guard.py（範囲の外）、docs/notes/cloudflare.md・docs/notes/site-findings.md・docs/notes/handover-archive-2026.md（経緯の記述。残した）、docs/new-site-design.md（退役した文書）
  - 「表の色とアクセシビリティ」: docs/handover.md 4章の見出しだけ（参照元なし）
  - 「振り直す」: docs/handover.md 3章の #296 の行だけ
  - 上限のある3文書の足す前（origin/cloudflare 4047670fc2）: CLAUDE.md 21615、docs/handover.md 23063、docs/notes/chat-side-operations.md 23064
  - REST: #296 は closed、#734 は open（前提どおり）
- D8: 「面の上は 7:1」と `style.css` の実物が食い違う（面の上で 7:1 未満の字の色がある: `--mj-vs-right: #c62828`〈面で 5.62:1〉、ラベル `#5a6170`〈白地 6.3:1〉、タイトル戦の優勝の淡い金 `#8a5a00` on `#fff3cd`〈5.35:1、design.md §2 の「順位の金」の行〉、写真の上の帯の敗退 5.78:1 など。濃色の系統の design.md の行も「大きい文字 3:1」「境界色は装飾なので対象外」で、D8 の「濃色のページは 4.5:1、境界は 3:1」と合わない）。止まる条件のとおり直さず、D8 の表を design.md「2. 色」に置くことと、docs/handover.md 4章「表の色とアクセシビリティ」の節を消すことは行わなかった（節を消すと 3:1 のフォーカスの枠の記述の置き場が無くなるため、表と一緒に扱う）
- 2章: ea12ca14ad で (1)〜(3)（D8 を除く）と docs/decisions（site-review.md・operations.md の SRV-16 の節）を入れて push。#702 に出どころのコメントを書いた。`python3 -m unittest discover -s scripts/tests` は 2953 件 OK
- 未マージの work/ ブランチとの重なり（コミットの後に確かめた。着手前に見るべき所を後にした）:
  - **origin/work/1209-aic-retro が、docs/notes/chat-routines.md「指示の種類ごとの確かめ」の、この指示で消した行そのものを書き換えている**（末尾に「選択肢がコードやデータの作り…に依るときは、その作りを担当の文書…でも確かめ、文書に無ければ選択肢に「（要確認）」と添える…」を足す）。止まる条件「同じ節を変えている」に当たる。解かずに止まる
  - origin/work/1205-top: docs/handover.md の「最終更新」の3行（この指示でも書き換えた）・2章・4章・6章の top-page.md の行、docs/notes/design.md §4 の共通ナビ（新しい形）の行（この指示は同じ §4 の表の先頭に1行足した）、docs/notes/redirects.md の表（この指示は冒頭に1行）、docs/notes/static-generation.md「ページの一覧」（この指示は「生成スクリプトの構成」に1行）。「最終更新」は同じ節で衝突しうる
  - origin/work/1209-top-4: docs/notes/chat-routines.md の同じ節に1行足す（追記。この指示の行とは別の箇所）

## 報告

- 状態: 判断待ち（止まる条件: 未マージの work/1209-aic-retro が、この指示で消した chat-routines.md の行を書き換えている。D8 は style.css と食い違うため入れていない） / 続き: CHAT-1209-SRV-17
- ブランチ: work/1209-srv
- ログ: docs/logs/CHAT-1209-SRV-16.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（ドキュメントのみ）
- マージ: していない（指示の「マージ:」の行のとおり判断待ち）。差分は ea12ca14ad
- issue: #702 に出どころのコメント（https://github.com/retroeater/mj/issues/702#issuecomment-7553851058 ）。本文・状態・ラベルは変えていない
- 判断が必要なこと:
  - **work/1209-aic-retro との重なり**: SRV-16 は chat-routines.md の「平野さんに選択肢を出す前: …」の行を消し（決定の案B）、AIC はその行の末尾に「作りを担当の文書でも確かめ、無ければ（要確認）と添える」を足している。どちらを先にマージしても、後の側で衝突する。案: AIC の足した一文を chat-side-operations.md の統合した行へ移すか、chat-routines.md に「選択肢がコードやデータの作りに依るとき」の行として独立させて残すか（どちらも平野さんと AIC の判断）
  - **D8**: 「面の上は 7:1、地の上の灰色と濃色のページは 4.5:1、フォーカスの枠・境界は 3:1」の基準に、`style.css` の実物が合わない色がある（経過の D8 の項）。基準を「本文と灰色の字」に限るか、色を直すか（色を直すのは範囲の外）。handover.md 4章「表の色とアクセシビリティ」は残した
  - 直した節ごとの前と後（全文）:
    - docs/notes/design.md「1. トーンと方針」の表（前）:
      - | トーン | 静か。白基調・余白多め・装飾を削ぐ。濃色・高コントラスト・動き多めは採らない | `docs/new-site-design.md` §2「トーン」 |
      - | ダークモード | 新サイトは最初から両モードで色を決める。現行は動画系（濃色固定）以外は明色のみ | 同 §2 |
      - | 選手一覧 | 表形式（カードグリッドにしない）。写真は小さなアバターで主役にしない | 同 §2「選手一覧は表形式を維持する」 |
      - | 画面設計の原則 | ヒューマンインターフェース ガイドラインから採用した項目の一覧 | 同 §2「画面設計の原則」 |
      - | 動き | `transition` を付けない。`prefers-reduced-motion` を尊重する。自動再生なし。濃色の例外は配色だけで、動きには及ばない | `style.css` の `.mj-video-btn:hover` の前のコメント、同 §2・§12「第3段」 |
      - | `theme-color` | 入れない（全ページ共通値を置けない。別の機会に検討、#271） | `docs/new-site-design.md` §12（2026-09-12 判断） |
      - | `data-bs-theme` | 採用しない。独自トークンと `@media (prefers-color-scheme)` で完結させる | 同 §12 |
    - 同（後。「外部依存」「作り込み」「新サイトの基本の形」の行は変えていない。「ダークモード」の行は「トーン」に統合した）:
      - | トーン | 静か・装飾を削ぐ。基本は OS の明暗に従い、明暗の両方で色を決める（下の「新サイトの色」）。濃色の固定は番組の系統だけ（下の「濃色固定の例外」） | `docs/decisions/site-review.md` 2026-12-09（D4） |
      - | 選手一覧と写真 | 表が基本。写真は広く使ってよいが、写真が無い・読めないときの代わりの表示を必ず用意する | `docs/decisions/site-review.md` 2026-12-09（D7） |
      - | 画面設計の原則 | ヒューマンインターフェース ガイドラインから採用した項目（下の「画面設計の原則」） | 退役した `docs/new-site-design.md` §2 から移した（2026-12-09） |
      - | スパークライン | 使わない（順位表の各行に小さな折れ線を埋め込む案は、好みに合わず不採用）。リーグ内の成績推移は、独立した大きなグラフにする | 退役した `docs/new-site-design.md` §2 から移した（2026-12-09） |
      - | 動き | 意味のある動きだけ、短く。`prefers-reduced-motion` で止める。自動再生はしない。濃色の例外は配色だけで、動きには及ばない | `docs/decisions/site-review.md` 2026-12-09（D5） |
      - | 押した手応え | 方針（未実装）: 1つの規則にまとめて全部品に当てる。地の色を `--mj-n-pressed` にし、写真が主役のカードだけ写真を薄くする。縮める動きはやめる。tap highlight はサイト全体で消す。hover は `hover: hover` のときだけ。共通のクラスとテストで確かめる。濃色のページの押した色と写真が主役のカードの扱いは、見本を並べて後で決める。Bootstrap を外す段の後に行う | `docs/decisions/site-review.md` 2026-12-09（D6） |
      - | `theme-color` | 方針（未実装）: 入れる（系統ごとに明暗2色）。プレビューを iPhone で見てからマージする。Bootstrap を外す段に同梱する（#271）。色は見本を並べてから決める | `docs/decisions/site-review.md` 2026-12-09（D9） |
      - | `data-bs-theme` | 採用しない。独自トークンと `@media (prefers-color-scheme)` で完結させる | 退役した `docs/new-site-design.md` §12 |（出典の「同」が指す行が変わったため書き直しただけ）
    - docs/notes/design.md「1. トーンと方針」の下に「### 画面設計の原則」の小節を足した（new-site-design.md §2 の一覧をそのまま移し、最後の項目の「既存の方針（外部ドメインを増やさない、作り込みすぎない）と同じ考え方」を「外部ドメインを増やさない方針と同じ考え方」にした。「作り込みすぎない」は D1 でやめたため）
    - docs/notes/design.md「4. 部品」（前: 行なし／後）: | カードの末尾の行 | 文字は本文の色。行どうしの違いは矢印の向きだけ。青は文の中のリンクだけに使う | カード（統一は Bootstrap を外す段の後） | `docs/decisions/site-review.md` 2026-12-09（PRP のチャットの決定） |
    - docs/notes/ogp.md「タイトルの決め方（帰り道の実例）」（前: 行なし／後、先頭に）: **ページごとに内容が分かるタイトルを付ける**（検索結果で、探しているものだと分かる形にする。素っ気ない語や、ページの間で重なる語だけにしない。段の規則は #283。退役した `docs/new-site-design.md` §3 から移した）
    - docs/notes/redirects.md 冒頭の箇条（前: 行なし／後、先頭に）: **URL の構造は保つ。** 検索エンジンに載っている URL を変える改善は慎重にし、変えるときは旧 URL からの対応表（`_redirects` の 301）を同じ変更で作る（後回しにすると漏れる。退役した `docs/new-site-design.md` §7・§9 から移した）
    - docs/notes/static-generation.md「生成スクリプトの構成（lib/page.py）」（前: 行なし／後、先頭に）: **`scripts/lib/sheets.py` はすべての生成スクリプトがスプレッドシートを読む共通の入口なので、改修するときは汎用性を保つ**（特定のページの都合を入れない。退役した `docs/new-site-design.md` §9 から移した）
    - docs/notes/chat-side-operations.md「平野さんの判断とマージの許可」（前）: **平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み、選択肢の説明に平野さんが言っていない仕様を足さない。** 足すなら「チャット側の案」と分けて書く
    - 同（後）: **平野さんに選択肢を出す前に docs/decisions/ の分野のファイルを読み、主題の語で docs/decisions 全体も検索して、既決があれば示したうえで置き換えるかを伺う。選択肢の説明に平野さんが言っていない仕様を足さない。** 足すなら「チャット側の案」と分けて書く（分野の違うファイルの既決を見落とさないため）
    - docs/notes/chat-routines.md「指示の種類ごとの確かめ」（前）: 平野さんに選択肢を出す前: 主題の語で docs/decisions を検索し、既決があれば示したうえで置き換えるかを伺う（`docs/notes/chat-side-operations.md` の「分野のファイルを読む」に加えて。分野の違うファイルの既決を見落とさないため）（後: 消した）
    - CLAUDE.md「禁止事項」（前）: `gh-pages` ブランチに触らない（docs/handover.md「gh-pages ブランチは触らない」）（後: 消した）
    - docs/handover.md 2章（前）: | 旧環境 | GitHub Pages。**無効化済み**（#84）。`gh-pages` ブランチは4章 |（後）: | 旧環境 | GitHub Pages。**無効化済み**（#84） |
    - docs/handover.md 4章「gh-pages ブランチは触らない」（前）: 移行前の GitHub Pages の内容を、移行前の実装の記録として凍結したまま残す（更新しない）。GitHub Pages は無効化済みで配信されていない（#84）。（後: 節ごと消した）
    - docs/handover.md 3章「タスク管理」（前）: **「新サイト送り」（#296 の子にして保留する手続き）はやめた。** 新しい issue を #296 の子にしない。#296 の本文と今の子は1件ずつ振り直す（4章）（後）: **「新サイト送り」（#296 の子にして保留する手続き）はやめた。** #296 は閉じた。全体の直しの親は #734
    - docs/handover.md 6章（前）: | `docs/new-site-design.md`・`docs/astro-migration-study.md` | 退役（別のスタックで作り直す前提の設計・調査）。経緯としてだけ読む。今も有効な決まりはほかの文書へ移す |（後: 消した）
    - docs/handover.md「最終更新」の3行を、この指示の3件（gh-pages の廃止・6章の退役の行・3章の #296 の行）に入れ替えた（.claude/rules/guide-docs.md の「直近の変更3行以内」）
  - 移した5つの決まりの移し先:

    | 決まり | 元（docs/new-site-design.md） | 移し先 |
    |---|---|---|
    | URL の構造を保つ | §7「URL構造」・§9「URL構造を変える改善は慎重に」 | docs/notes/redirects.md 冒頭の箇条 |
    | ページごとに内容が分かるタイトル | §3「タイトルの重要性」 | docs/notes/ogp.md「タイトルの決め方」の先頭（案の design.md ではなく、`<title>` の決め方がある ogp.md を選んだ） |
    | スパークラインは使わない | §2「スパークラインは使わない」 | docs/notes/design.md「1. トーンと方針」の表 |
    | 画面設計の原則 | §2「画面設計の原則」 | docs/notes/design.md「1. トーンと方針」の下の小節 |
    | `sheets.py` の汎用性を保つ | §9 | docs/notes/static-generation.md「生成スクリプトの構成（lib/page.py）」の先頭 |

  - 上限のある3文書のバイト数（前 → 後）: CLAUDE.md 21615 → 21510、docs/handover.md 23063 → 22487、docs/notes/chat-side-operations.md 23064 → 23254（+190。純増の検知のしきい値 23552 以下なので警告は出ない見込み）。ほかに docs/notes/chat-routines.md 42147 → 41837
  - **hook と skills.md の `gh-pages`**: `.claude/hooks/mj-git-guard.py` の `gh-pages` への push の判定と docs/notes/skills.md の表の行は変えていない。どちらも理由に「gh-pages に触らない（handover.md）」と書いてあり、handover.md の節を消したので参照先が無くなった。ブランチを消した後に判定ごと外すか（hook・テスト〈scripts/tests/test_git_guard.py〉・skills.md を変える指示）、残して理由の文言だけ直すかを伺いたい
  - 範囲の外の食い違い（直していない）: `style.css` の `.mj-video-btn:hover` の前のコメント「transitionを付けない方針を踏襲」は D5 と合わない（他の部品は `transition` と reduced-motion の止めを持つ）。scripts/generate_video_wayhome.py・scripts/generate_wayhome_episodes.py のコメントが退役した new-site-design.md を指している
  - 範囲の内で残したもの: design.md の濃色固定の例外の表・§2 の濃色トークン・濃色のコントラスト・トークンの命名の行の出典は new-site-design.md §12 のまま（決定の文面で書き換える対象ではないため）。docs/notes/video-wayhome.md・docs/lighthouse-baseline.md の参照は経緯の記述なので残した
  - 着手前に見るべき未マージのブランチの重なりを、コミットの後に確かめた（手順1の順を守れなかった）。push したのは work/1209-srv だけで、cloudflare には入れていない
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0bb6056）: https://github.com/retroeater/mj-logs/tree/main/guide/a0bb6056

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0bb6056/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
