# CHAT-1223-UIX-06

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-uix-live
- 着手時HEAD: 5cd454e831

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1223-UIX-03（放送対局の決勝の段・横スクロールバー）を cloudflare へマージする

Chat-Ref: CHAT-1223-UIX-06

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-live を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-live への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1223-uix-live を続けて使う（CHAT-1223-UIX-03 の2件をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1223-UIX-03 で判断待ちにした2件（/live/ の決勝の段を一番上に・横に送る段のスクロールバーを細く）を本番に入れる。

### 決定（2026-12-23、平野さん）
- CHAT-1223-UIX-03 の案8・6を、プレビューの形のまま cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
- チャット側で 2026-12-23 01:50 ごろに origin/cloudflare（f8dc10c20）との取り込みを試算した: 衝突なし。取り込んだ後の `live/index.html` の段は「決勝・ライブ・動画」の順
- 先に CHAT-1223-UIX-04（work/1222-uix）・CHAT-1223-UIX-05（work/1223-uix）がマージされていることがある。`style.css` はどれも変えるが、試算では3本の間に `style.css` の衝突は無い。どれが先でもよい
- 毎日の取り込みが `live/index.html` を作り直すので、時間がたつと `live/index.html` が衝突することがある（解き方は手順2）
- マージの後、`scripts/generate_live_pages.py` の変更を受けて `regenerate-page.yml` が live/ を作り直す見込み（範囲は実物で確かめる）。前の再生成より後のシートの変更も一緒に出る。それは想定どおりとして扱う
- 「動画」の段に残る決勝のカードは今のまま（平野さんに別に伺う）
- `scripts/promo_video/live/capture.mjs` は直さない（告知動画は作り終えている）

## 手順
1. CHAT-1223-UIX-03 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1223-UIX-06` を足す（`## 指示` 欄は変えない）。`docs/logs/CHAT-1223-UIX-03/` の画像のフォルダを消す
2. origin/cloudflare を取り込む。`live/index.html` だけが衝突したら、cloudflare 側を採ってから、CHAT-1223-UIX-03 と同じ方法（そのログの経過）で段を作り直す。ほかの衝突は下の「止まる条件」のとおりに解く。その後、段が「決勝・ライブ・動画」の順で、「ライブ」に決勝が0枚であることと、cloudflare 側の新しいカードが残っていることを確かめる
3. 全テスト（Python・JS）と check-assets（作業ブランチで手動実行）を通してから cloudflare へマージする。マージの後、本番の `/live/` の段の順と、`/live/`・`/log/` に新しい `style.min.css` が効いていることを、自動の再生成の後に確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする

## 止まる条件
- 取り込みで衝突した（手順2の `live/index.html` を除く）: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 取り込んだ後のテストか check-assets が落ち、原因がこの2件にあって、生成物・画面を変えないと直せない
- CHAT-1223-UIX-03 の2件に無い見た目の変更が要る
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 328c705f）: https://github.com/retroeater/mj-logs/tree/main/guide/328c705f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/328c705f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
