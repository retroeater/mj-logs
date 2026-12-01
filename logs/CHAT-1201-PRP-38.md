# CHAT-1201-PRP-38

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: 8cb84b846

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、末尾「/」の無い個別ページの URL の転送を確かめて入れ、公開の日の手順を今の形に直し、pro/ に関わる issue 10件の扱いの候補を挙げる。マージはしない Chat-Ref: CHAT-1201-PRP-38 マージ: 判断待ちで止まる（このブランチのマージが pro/ の公開になる。告知動画の後に、別の指示でマージする） 貼る時機: いつでも（PRP-37 と同じセッションでも、新しいセッションでもよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（公開の準備のため）。この指示では `origin/cloudflare` を取り込まない（PRP-37 で取り込んだ。次の取り込みは、AI 検索の指示か公開のマージの指示で行う）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-37 のログの `## 報告` を読み、状態が判断待ちで、取り込み直しが origin/work/1101-prp-pub にあることを確かめる（無ければ何もせず止まる）。PRP-37 のログの状態の末尾に `/ 続き: CHAT-1201-PRP-38` を足して push する。

目的
公開のブランチの取り込み直し（PRP-37）が済んだ。公開の前に残る作業のうち、AI 検索に関わらないものを片付ける（AI 検索の選手のカードと名簿は、AIC の直し〈CHAT-1201-AIC-56〉のマージを待って別の指示で行う）。番号は CHAT-1130-PRP-21 のログの「5. レビューの表」の番号。
決定（平野さん）

* 2026-11-30（L16）: 末尾の「/」の無い個別ページの URL を、まずプレビューで 404 かを確かめ、1行の規則で 301 にできれば公開のブランチに入れる。副作用があれば入れずに報告する
* 2026-11-30（E8）: 転送を入れた数週間後に、旧 `jpml_pros.html` を1件だけ URL 検査して 2026-11-12 の記録と比べる。公開の日の手順に1行足す
* 2026-11-15・11-30（O11）: Search Console の基準は、公開のマージの指示の冒頭で `fetch-gsc.yml` を手動で実行して取る（旧 `jpml_pros.html` への着地の件数も表にして残す）
* 2026-12-01（MCK のチャット経由）: pro/ に関わる issue 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416）の見直しは、#641 の指示で扱う。Code に「閉じる・題を直す・新サイト送りをやめる」などの候補を挙げさせ、平野さんが決める

前提（チャット側。平野さんの決定ではない）

* L16 の確かめ方: プレビューで `/pro/sho.shiratori.23`（末尾「/」なし）の応答を見る。すでに「/」付きへ送られていれば何も足さず、その旨を書く。404 なら、`_redirects` に1行の規則（`/pro/:slug` を `/pro/:slug/` へ 301 の形の見込み。書き方は docs/notes/cloudflare.md と title/ の既存の行に合わせる）を足して、次を全部プレビューで確かめる: `/pro/`・`/pro`・`/pro/search.json`・`/pro/plans.json`・`/pro/<slug>/`・`/pro/<slug>/index.html`・存在しない slug・`?q=` 付き。どれかが今と違う応答になるなら、入れずに戻して報告する。`_redirects` の行数・規則の数の上限（docs/notes/redirects.md）に響かないこと。`_redirects` 先頭の `/ /index.html 200` は消さない（CLAUDE.md「禁止事項」）
* 転送を足したら、転送の一覧（docs/notes/redirects.md）と、`_redirects` を確かめる既存のテストに足す（RDR の棚卸しの対象になる）
* 公開の日の手順の正は `docs/notes/pro-pages.md`「公開のマージ（#641）」と `docs/notes/pros-redirect-worker.md`。足す・直すもの: 冒頭で `fetch-gsc.yml` を手動実行して基準を取る（O11）／マージの指示でその時点の cloudflare をもう一度取り込む／P1（Workers Builds のプロジェクトを作る）の前にマージすると旧ページがそのまま出る（壊れはしない）こと／P1 の後に、API tokens の画面で `mj build token` が1本のまま（増えていない）ことを平野さんが見る（E12。値は申告値として書く）／転送の数週間後の旧ページの URL 検査（E8）／Workers の Spend limits に達すると転送の Worker も止まること（E11。PRP-37 で入れていれば重ねない）
* issue 10件の手がかりは、CHAT-1201-MCK-43 のログの `## 経過`「(5) の結果」の表（題・状態・最後の更新日・見直しの観点）。#159 のラベルは MCK の側（CHAT-1201-MCK-44）が変えるので触らない
* 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

手順

1. L16 を上の確かめ方で行い、応答の表（URL・足す前・足した後）を `## 経過` に書く。入れたなら、テストと転送の一覧を足す
2. 公開の日の手順の文書を上のとおり直す（追記先の今の内容を読み、同じ趣旨の記述は置き換える）。#641 の本文の「公開の日」の手順を文書に合わせる
3. issue 10件を読み（本文・コメント・ラベル・新サイト送り〈親 #296〉かどうか）、1件ずつ、今の状態・pro/ の公開で何が変わるか・扱いの候補（閉じる／題を直す〈直した題の案〉／新サイト送りをやめる／そのまま）・Code の見立て（見立てであって決定ではないと書き分ける）を表にして `## 報告` に書く。issue の状態・題・ラベル・本文は変えない。テスト（`python3 -m unittest discover -s scripts/tests`）と、新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」のうち docs/decisions に無いものを足す

止まる条件

* 0章の確かめで、PRP-37 の取り込み直しが作業ブランチに無い
* L16 の規則を足すと、上の確かめの URL のどれかが今と違う応答になる（規則は入れずに戻し、応答の表を書いて、手順2・3は進める）
* テストが落ちる（直せる範囲は直してよい。直せなければ止まる）
* この指示で変えてよいのは、`_redirects`・そのテスト・docs・#641 の本文とコメントだけ。issue 10件は読むだけ
* この指示では `cloudflare` へマージしない（完了の報告は「判断待ち」）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く
* マージは冒頭の「マージ:」の行のとおり（しない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-38.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-38.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 267606c8）: https://github.com/retroeater/mj-logs/tree/main/guide/267606c8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/267606c8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/77c0504c.md
