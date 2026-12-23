# CHAT-1223-ABT-04

- 着手日時: 2026-12-23
- 対象issue: #740・#746
- ブランチ: work/1223-abt
- 着手時HEAD: b3f9dadec7

## 指示

【Claude作成】Claude Code 向け指示：/about/ の文面を3か所直し、プレビューで止まる（#740・#746、CHAT-1223-ABT-03 の続き）

Chat-Ref: CHAT-1223-ABT-04

マージ: 判断待ちで止まる（未公開のページの公開・メニューへの掲載に当たるため）

貼る時機: いつでも（CHAT-1223-ABT-03 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-abt を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-abt への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-abt を続けて使う（ABT-03 までの公開の準備に足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
公開の前に `/about/` の文面の3か所を直し、平野さんがもう一度プレビューで確かめられるようにする。

### 決定（2026-12-23、平野さん）
- CHAT-1223-ABT-03 の報告への回答: 下の3か所を直し、公開の前にもう一度プレビューで止まる（直してそのまま公開する案・ⓘ を出さずに公開する案は選ばなかった）
- 「誤りの連絡先」に、アクセシビリティの連絡の1文だけを足す。方針や専用の節は作らない（ALY のチャットでの決定。#740 のコメントにある）
- この文面は、CHAT-1223-ABT-03 で記録した `/about/` の文面の決定のうち、下の3か所だけを置き換える

### 前提（チャット側。平野さんの決定ではない）
- 下の3つの文は、チャットで平野さんに見せたうえで上の回答をもらった。言い回しの最後の確かめはプレビューで行う
- 規約の原文にある「使う前に同意を求める」仕組みは足さない前提で平野さんに伺った。この点は満たさないまま残ると伝えてある
- ⓘ は ABT-03 のまま残す。公開の時期と、ⓘ を一緒に出すかは、プレビューの後に平野さんに伺う
- この指示は同じ系列の4本目（ABT-01 → 02 → 03 → 04）。残りは短い文の差し替えだけなので、進め方は変えない
- 未マージの work/ ブランチのうち、`navbar.js` や `/about/` を変えているものとの重なりでは止まらない。後からマージする側が合わせる

#### 文面（この3か所だけを差し替える。[ ] はリンクの文字。ほかの文は変えない）

1. 運営者の2つ目の段落
> 誤りや、読みにくい・操作しにくい所の連絡は X の [@retroeater] へ。公式の記録と違うときは、公式の記録が正しいです。

2. クレジットの YouTube の段落
> YouTube API Services で公開情報だけを取得しています。YouTube の情報を使うページを利用すると、[YouTube 利用規約] に同意したことになります。動画の画像は YouTube から直接表示するため、YouTube が Cookie などで端末の情報を扱うことがあります（[Google プライバシーポリシー]）。

3. クレジットの最後の段落
> 楽天・ABEMA・地図などの出典は、使うページに載せています。

- リンク先は今の定数（`YOUTUBE_TERMS_URL`・`GOOGLE_PRIVACY_URL`・`X_URL`）を使う

## 手順
1. `scripts/generate_about_page.py` の3か所を上の文に差し替えて作り直し、文面を比べるテストと、文面を前提にした文書を合わせる。直した YouTube の段落を、ABT-03 のログの照合表（Developer Policies III.A）ともう一度比べ、まだ足りない項目があれば文面は変えずに報告に書く
2. 取り込みの後、`/about/` とほかの1ページ以上で、幅 360・390・1280px、明暗、Chromium と WebKit で、横のはみ出しが無く、ⓘ が 44px 四方で押せることを確かめる。≡ のメニューに、取り込んだ行と「このサイトについて」の行が両方あることも確かめる
3. CHAT-1223-ABT-03 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1223-ABT-04` を足す。#740・#746 に着手中と結果のコメントを書く。テストと check-assets を通し、自己レビューの後、プレビューで止まる

## 止まる条件
- 上の文面に、今の動きと違う文がある（取り込みで `/about/` の文面や、YouTube・楽天・ABEMA・地図の使い方が変わっていたときを含む）
- 変更が、`/about/` とその生成・テスト・文書・ログのほかに及ぶ（取り込みの分と、ABT-01〜03 の分を除く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ABT-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md
