# CHAT-1214-CAV-05

- 着手日時: 2026-12-14
- 対象issue: #728
- ブランチ: work/1214-cav
- 着手時HEAD: db5848b700

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の告知の投稿（日時・URL・投稿文）を記録し、#728 にコメントする（後片付け） Chat-Ref: CHAT-1214-CAV-05 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1214-cav を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
カレンダーのページ /calendar/ の告知（docs/notes/page-announcement.md「進め方」の6の後片付け）。平野さんが X に投稿したので、投稿の日時・URL・投稿文を docs/notes/page-announcement.md に実例として記録し、「実例」の表の /calendar/ の行の「投稿は平野さん（未）」を直し、#728 にコメントで残す。これで /calendar/ の告知の期間（CHAT-1213-CAV-02 の着手〜投稿の完了）は終わり。
決定（2026-12-14、平野さん）

* /calendar/ の告知を X に投稿した。2026-12-14 18:00（予約投稿）、https://x.com/retroeater/status/2132400202610839643 。動画は第3版（古橋崇志の版、0:27）
* 投稿文は平野さんが書いた次の形（入力したとおり。2026-12-13 に決めたチャット側の案〈1行目「「カレンダー」を公開しました。」と4つの箇条〉を、投稿の時に平野さんが書き直した）:


```
リソース「カレンダー」をリニューアルしました。
https://ryoei.pro/calendar/

・推しの選手の出演予定を自分のカレンダーに
・連盟の予定表・放送対局・道場部ゲストなど
・Mリーグ・麻雀最強戦の試合日程も
・ひとたび登録したカレンダーは自動で更新
・iPhone・Android・PCのカレンダーに対応
```

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-14 18:22 に平野さんの投稿の画面の写しで確かめたこと: 投稿の時刻は「午後6:00・2026年12月14日」、文は上の形（リンクは「ryoei.pro/calendar/」と表示）、動画は 0:27 で最初のコマに題「カレンダー」「推しの予定を、自分のカレンダーに」が出ている。動画つきなのでカードは出ていない。投稿の URL は平野さんがチャットに貼ったもの（Code からは X の投稿を開いて確かめなくてよい）
* チャット側の案から変わった点（実例に書く材料）: 1行目が「「カレンダー」を公開しました。」から、メニュー名を付けた「リソース「カレンダー」をリニューアルしました。」に。箇条は4つから5つに（選手の出演予定を先頭に置き、連盟の行の名前〈予定表・放送対局・道場部ゲスト〉と「Mリーグ・麻雀最強戦の試合日程」を分けて書いた）
* チャット側が 2026-12-14 にその時点の mj-logs のガイドの写しで確かめたこと: docs/notes/page-announcement.md「投稿文の型」に「実例（連盟プロ pro/、2026-12-08 18:00、…」の形の実例が並び、「実例」の表に「カレンダー /calendar/（動画の確定 2026-12-13）」で始まる行があり、その行の2列目の終わりが「投稿は平野さん（未）」
* チャット側の判断: 足す場所は「投稿文の型」の実例の並びの最後（pro/ の実例の後）。書き方は、前の実例の形に合わせる。規則の行・「毎回確かめること」・「次に作る時に考える点」は変えない
* #728 は closed（2026-12-13 にチャット側が REST で確かめた）。コメントだけを書き、状態・本文・ラベルは変えない

手順

1. docs/notes/page-announcement.md の今の内容を読み、前提の2か所（「投稿文の型」の実例の並びと、「実例」の表の /calendar/ の行）があることを確かめる。無ければ止まる。
2. 「投稿文の型」に /calendar/ の実例を1つ足す（日時・URL・予約投稿・入力したとおりの文・チャット側の案から変わった点）。「実例」の表の /calendar/ の行の「投稿は平野さん（未）」を、投稿の日時と URL に置き換える（古い記述は消す）。決定は docs/decisions/page-release.md に足す。
3. #728 に着手中のコメントを書き、完了時に次の趣旨のコメントを1件書く: 「/calendar/ の告知を X に投稿した（2026-12-14 18:00、https://x.com/retroeater/status/2132400202610839643 、告知動画つき）。記録は docs/notes/page-announcement.md と docs/decisions/page-release.md。告知の期間は終わり」。コメントの末尾に Chat-Ref の行を付ける。

止まる条件

* 手順1の2か所のどちらかが無い、または「実例」の表の /calendar/ の行に既に投稿の日時・URL が書かれている（同じ URL が書かれているだけなら止めず、重ねて書かずに報告に書く）
* docs/decisions に、この投稿と矛盾する記録がある
* #728 に他のセッションの着手中コメントがあり、完了のコメントが無い
* 変更が docs/notes/page-announcement.md・docs/decisions/・docs/logs/ の外に及ぶ必要が出た（直さずに報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-CAV-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0: このログの「## 指示」欄の末尾は、指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 着手前の確認: 同じ Chat-Ref のコミット無し。識別子 CAV は同じ会話の続きで重複ではない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。#728 は closed（REST で確かめた）だが、記録だけの指示（docs と issue へのコメントだけ）なので進めた（docs/notes/branch-operations.md「指示文の issue の state」の例外）
- 作業ブランチ: `git fetch --prune origin` の後、origin/work/1214-cav もローカルも無かったので `git checkout -b work/1214-cav origin/cloudflare`（着手時 HEAD db5848b700）
- 手順1: docs/notes/page-announcement.md「投稿文の型」の実例の並び（最後は連盟プロ pro/ の実例）と、「実例」の表の /calendar/ の行（2列目の終わりが「投稿は平野さん（未）」、投稿の日時・URL は無い）があった
- 止まる条件の確かめ: docs/decisions で /calendar/ の告知を引き、この投稿と矛盾する記録は無い。#728 のコメントの最後は CHAT-1213-CAV-01 の着手中と完了で、他セッションの未完了の着手中は無い
- #728 に着手中のコメントを書いた（https://github.com/retroeater/mj/issues/728#issuecomment-7693855231 ）
- 手順2: 「投稿文の型」の pro/ の実例の後に /calendar/ の実例（日時・URL・予約投稿・入力したとおりの文・告知動画は第3版・チャット側の案から変わった点）を足し、「実例」の表の /calendar/ の行の「投稿は平野さん（未）」を「2026-12-14 18:00 に X へ予約投稿（URL）」に置き換えた。規則の行・「毎回確かめること」・「次に作る時に考える点」は変えていない
- 決定: docs/decisions/page-release.md に「2026-12-14（CHAT-1214-CAV-05）」の節を足した。あわせて、CHAT-1213-CAV-02 の節の「投稿文（平野さんが投稿する）」の行（チャット側の案のまま）に、README.md の書き方どおり「→ 置き換え: 2026-12-14（CHAT-1214-CAV-05）」を付けた（実際の投稿文が違うため）
- マージ: 最初の `git push origin work/1214-cav:cloudflare` は mj-git-guard の hook が止めた（docs/notes/page-announcement.md を含むので、そのコミットに check-assets の success が要る）。案内どおり check-assets.yml を作業ブランチで手動実行 → run 49254899967 success（56b001373d）。再 fetch で祖先の確かめが真、差は docs/notes/page-announcement.md・docs/decisions/page-release.md・docs/logs/CHAT-1214-CAV-05.md だけを確かめて push → `db5848b700..56b001373d`
- 手順3（完了）: #728 に完了のコメントを書いた（https://github.com/retroeater/mj/issues/728#issuecomment-7693911253 ）。#728 は closed のまま

## 報告

- 状態: 完了
- ブランチ: work/1214-cav
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-CAV-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-cav
- 確認用URL: なし
- マージ: 済（56b001373d）
- issue: #728（着手中と完了のコメント。closed のまま）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0bc40ac3）: https://github.com/retroeater/mj-logs/tree/main/guide/0bc40ac3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0bc40ac3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md
