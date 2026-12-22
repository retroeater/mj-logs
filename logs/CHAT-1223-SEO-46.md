# CHAT-1223-SEO-46

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-seo
- 着手時HEAD: 182047f35

## 指示

【Claude作成】Claude Code 向け指示：Bing Webmaster Tools の改善案の採否（2026-12-23）を seo-bing.md に記録し、題の前に Keyword Research で検索数を見る項目を新しいページのチェックリストに足す

Chat-Ref: CHAT-1223-SEO-46

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-seo を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-seo の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-seo を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「Bing Webmaster Tools の改善案」のチャット（2026-12-23）で平野さんが決めた採否と、SEO のチャットでの女流桜花・鳳凰戦トップの題の扱いを docs/decisions/seo-bing.md に記録する。あわせて、採用した「題を決める前に Bing の Keyword Research で検索数を見る」を docs/new-page-checklist.md に1項目足す。変えるのは docs のみ（docs/decisions/・docs/new-page-checklist.md・docs/logs/）。

### 決定（2026-12-23、平野さん）
Bing の改善案（番号は Bing の改善案のチャットの番号）:
- 採用: 6 IndexNow を結果ページだけ自動で送る。先に手動の送信（12/24・12/25、Bing の改善案のチャットが行う）で効果を見てから作る。2026-09-30（CHAT-0930-BNG-03）の「IndexNow の自前送信（案 c: キーのファイル＋Actions）は行わない（#126）」を置き換える
- 採用: 12 `?name=`・`?year=` 付き URL の重複を整理する（SEO の改善案の 9・10 と同じ件。9 は #485・転送の棚卸し〈#568〉との分担を確かめてから）
- 採用: 13 最強戦2027のページを、日程の発表後すぐ出す（時期は未定。日程の入力が要る。最強戦の担当の系列へ渡すかは SEO の系列で決めてよい）
- 採用: 17 題を決める前に Bing の Keyword Research で検索数を見る
- 採用: 18 Bing の検索の数値を API で毎月保存する（API キーの発行と Secret の登録は平野さんの手作業）
- 保留: 4 最強戦の年度ページの題・7 放送対局の題に「動画」・8 選手ページの題（SEO の改善案の 6）・9 鳳凰戦と女流桜花のトップに現状の一文（AIO の改善案の 7）・10 `/pro/` の題・11 女流日本シリーズ2026の説明文・19 最強戦トップの外国語の表記
SEO のチャット（同日）:
- 女流桜花・鳳凰戦トップの題（SEO の改善案の 5。Bing の改善案の 3「女流桜花トップの題」を含む）は、Bing の Keyword Research で検索数を見てから始める。Bing の改善案のチャットで 3 を「保留」にしたことと、SEO の改善案で「最初は 1・3・4・5 から始めてよい」としたことの食い違いを、この形で解いた

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 記録先は seo-bing.md の新しい節「## 2026-12-23（CHAT-1223-SEO-46）」。置き換える前の行には、この文書の既存の書き方（「→ 取り下げ: …」の形）に合わせて「→ 置き換え: 2026-12-23（CHAT-1223-SEO-46）」を付ける。対象は CHAT-0930-BNG-03 の IndexNow の行。CHAT-0930-BNG-04 の「被リンク不足・IndexNow は対応なし」の行も IndexNow の部分が置き換わる（被リンクの依頼をしない方針は変わらない）ので、同じ形で注記する。書き方は実物と docs/decisions/README.md に合わせて変えてよい
- チャット側の判断: 新しいページのチェックリストの項目は、「作る段の確かめ」の title・meta description を決める項目（「title・meta description・h1・og:title…を決める」の行）の直後に、文案「題（title・h1）を決める前に、Bing Webmaster Tools の Keyword Research で候補の語の検索数を見る（2026-12-23 の決定）」を足す。同じ趣旨の記述が既にあれば足さずに既存を拡張する
- 知見 → 選んだ層 → 理由（チェックリストへの追記）:

| 知見（起きたこと） | 選んだ層 | 理由 |
|---|---|---|
| Bing の数値（〜2026-12-20 の3か月）で「女流桜花」は表示 163・クリック 0・平均 8.69位。題を検索数を見ずに決めてきた（Bing の改善案のチャットが 2026-12-23 に画面で読んだ。要確認） | 文書（docs/new-page-checklist.md「作る段の確かめ」） | 計算的センサー（テスト・hook・ワークフロー）は検索数を見たかを確かめられない。題を決めるのは新しいページを作る段なので、その段で必ず読むチェックリストが置き場 |

- Bing の改善案のチャットが 2026-12-23 に画面で読んだ調べもの（相対リンクが根の URL として読まれている件・Site Explorer の 404 の内訳・数値など）は、平野さんの採否がまだなので、この指示では記録しない（要確認）

## 手順
1. docs/decisions/seo-bing.md の今の内容と docs/decisions/README.md を読み、2026-12-23 の同じ決定の節が既に無いか確かめる。上の「決定」を新しい節に書き、置き換える前の行に注記する
2. docs/new-page-checklist.md の「作る段の確かめ」を読み、上の「前提」の文案で1項目足す
3. 変えたのが docs/decisions/seo-bing.md・docs/new-page-checklist.md・docs/logs/ だけであることを `git diff --stat origin/cloudflare` で確かめる

## 止まる条件
- seo-bing.md に、IndexNow・Keyword Research・最強戦2027 について、上の「決定」と矛盾する 2026-12-02 以後の決定がある（同じ趣旨の記述があるだけなら止めず、既存を置き換え・拡張して処理を報告に書く）
- CHAT-0930-BNG-03 の IndexNow の行が実物に無い・文言が大きく違う
- 未マージの work/ ブランチが docs/decisions/seo-bing.md の末尾か docs/new-page-checklist.md の「作る段の確かめ」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 差分に上の3つ以外のファイルが入る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SEO-46.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 347278a9）: https://github.com/retroeater/mj-logs/tree/main/guide/347278a9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/347278a9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/347278a9.md
