# CHAT-1225-JWI-04

- 着手日時: 2026-12-25
- 対象issue: なし（公開の issue を起票する）
- ブランチ: work/1225-jwi
- 着手時HEAD: 931f737127

## 指示

【Claude作成】Claude Code 向け指示：WRC・WRC-R の順位変動の通過ラインに得点を出し、通過ラインの推移のページを未公開で作る
Chat-Ref: CHAT-1225-JWI-04
マージ: 判断待ちで止まる
貼る時機: CHAT-1224-JWI-02 の完了または判断待ちの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-jwi を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-jwi の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-jwi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
WRC・WRC-R で、通過に何点要ったかを分かるようにする。CHAT-1225-JWI-03 は貼る前に差し替えたため欠番。
決定（2026-12-25、平野さん。画面のイメージを見て回答）

* 「JPML」「WRC」「WRC-R」の改善案20個のうち、1（大会トップに「歴代優勝者」と「放送対局」の行を足す）・4（順位変動の「通過ライン」の帯に得点を出す）・9（通過ラインの推移を見せる）・17（個人成績のレーダーチャート）を採用する（1 と 17 は別の指示で行う。この指示では記録だけ）
* 同じく、3（期別から順位変動へのリンク）・8（期ごとの成績表ページ）・16（ランキングの絞り込み）は却下、10（個人成績での WRC と WRC-R の切り替え）は保留
* 13（ランキングに前の期からの順位の変化を出す）は、女流桜花のチャットで提案した形にそろえ、女流桜花のチャットで WRC・WRC-R の分もまとめて作る（この指示では記録だけ）

前提（チャット側。平野さんの決定ではない）

* 平野さんが見たイメージの中身（390px 幅、WRC）:
   * 4: 帯の文字を「通過ライン」から「通過ライン +80.2」に（第20期の最終の順位）。帯の色・高さは今のまま
   * 9: 題名「WRCリーグ 通過ライン」。上に折れ線（横は期、縦は得点。最新の期の点だけ値を書く）、下に新しい期からの一覧（期・通過ライン・通過の人数・出場の人数）
* 通過ラインの得点は、その期の通過の人のうち最下位の人の合計。チャット側が 2026-12-24 の生成物（順位変動のデータ）で数えた値: WRC 第20期 +80.2・第19期 +75.4・第1期 +69.1、WRC-R 第8期 +127.8・第1期 +61.6。同じにならなければ、違いを報告に書く
* チャット側の判断: 4・9 とも WRC と WRC-R の両方に入れる。jpml/ は共通の作りで入る形にし、成績の行が無い間は今の画面のまま変えない。鳳凰戦・女流桜花は変えない（鳳凰戦・女流桜花の画面に差分が出ないこと）
* チャット側の判断: 4 の得点は最後の節の順位のときだけ出し、途中の節では今の「通過ライン」のままにする（途中の節の得点は通過に要った点ではないため）
* チャット側の判断: 9 は独立したページにし、docs/new-page-checklist.md の段1（noindex・どこからも辿れない形）で作る。URL の名前は Code の案でよい。公開の issue を起票し、入口の置き場の案（大会トップの行・順位変動のページからなど）を並べて書く

手順

1. 4 を入れる。360px・390px（WebKit を含む。無ければ docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」のとおり入れて試す）と 1280px、明・暗で、得点の桁がいちばん多い場合の帯の文字の収まりを確かめる。
2. 9 のページを未公開の形で作る。通過ラインの計算は 4 と同じ関数から出し、計算の検査を1本残す。
3. 画像（4・9 を WRC と WRC-R で。明・暗）を作業ブランチの `docs/logs/CHAT-1225-JWI-04/` に置き、決定を docs/decisions に記録し、docs/notes/league-pages-compare.md と各大会の notes を合わせて直す。プレビューの確かめ方を最終報告に書いて止まる。

止まる条件

* 鳳凰戦・女流桜花の生成物に差分が出る
* 今ある帯の作りで収まらず、見た目の作り直しが要る（画像を付けて判断待ち）
* 同じ目的の open の issue がある
* 未マージの work/ ブランチが、この指示で変える関数・節の同じ行を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進められるなら外し、外したものと理由を報告に書く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-JWI-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dc43dfaf）: https://github.com/retroeater/mj-logs/tree/main/guide/dc43dfaf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/752431c2.md
