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

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 878ef43e）: https://github.com/retroeater/mj-logs/tree/main/guide/878ef43e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/878ef43e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
