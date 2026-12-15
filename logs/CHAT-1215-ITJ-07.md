# CHAT-1215-ITJ-07

- 着手日時: 2026-12-15
- 対象issue: #415
- ブランチ: work/1215-itj
- 着手時HEAD: d11817bce2

## 指示

【Claude作成】Claude Code 向け指示：シートを直した後の表記ゆれを走査し直し、saikyo のコメント2件を直して、#415 を閉じる Chat-Ref: CHAT-1215-ITJ-07 マージ: 承認済み（チャットで）。ただし「止まる条件」のマージの条件を1つでも満たさなければマージせずに止まる（コメントだけの直しで、平野さんがこの条件でのマージを単独の問いで認めた。#372 の例外）。報告の「マージ」の項に、入れた範囲（`<前>..<後>`）を書く 貼る時機: いつでも（CHAT-1214-ITJ-06 は完了しマージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1215-itj を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1215-itj の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1215-itj を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#415（選手名の異体字を全ページでそろえる）を締める。平野さんがシートの表記ゆれを直したので、CHAT-1214-ITJ-02 の走査をもう一度走らせて、残った組が見込みどおりかを確かめる。ITJ-06 の自己レビューの提案2件（コメントの書き方）を直す。残りの提案は「やらない」と決めて decisions に書き、#415 を閉じる。
決定（2026-12-14〜15、平野さん）

* 「櫻井良輔」と「桜井良輔」は同じ人（第1期チャンピオンズリーグ〈2001年度後期〉4位の「桜井良輔」と、鳳凰戦 17期後期〜23期前期〈2000〜2006年〉の「櫻井良輔」は、時期と在籍期間が一致する）。シートは平野さんが「櫻井良輔」に直した（「タイトル」F2769、「連盟プロ以外」A534、SNS の B1733）
* 「高橋健次」「北條恵美」「髙橋勇」の表記も平野さんが直した（ITJ-02 の組6・組1・組7）
* シート「別名」の、字体だけ違う3行（日髙志穂・松嶋桃花・髙橋信夫）はそのまま残す（2026-12-14）
* ITJ-06 の自己レビューの提案2件（`assets/saikyo.js` の 688行の「簡略化:」の理由の書き方、`assets/search_match.js` の2行目の使う側の書き方）は、この指示で直す
* ITJ-03 の2回目の自己レビューの提案2・3・4・6（#415 のコメント「2回目の自己レビューの提案」）と、ITJ-04 の「ここへ移す提案」（1回目のレビューの提案3）は「やらない」。理由: 今のデータでは起きないか、起きても答えが変わらない。データが変われば、ITJ-04 のテスト（大会どうし・名簿と大会で表記違いが0）で気づける。docs/decisions に理由とともに書く
* この指示のマージは「止まる条件」のマージの条件ですべて確かめられたら行う。走査が見込みどおりなら #415 を閉じる

前提（チャット側。平野さんの決定ではない）

* 走査の見込み（チャット側。ITJ-02 の結果〈mj-logs の logs/CHAT-1214-ITJ-02.md「字体違いの表記ゆれ」、組7〉と平野さんの直しから）: 組1（北条恵美）・組4（桜井良輔）・組6（高橋健次）・組7（高橋勇）は、字体違いの表記が消える。残るのは、組2（日高志穂）・組3（松島桃花）・組5（高橋信夫）の別名タブの行と、「（伏せた値）」の行だけ。「（伏せた値）」は、空白の有無など字体でない違いの長い値と見ている（要確認。セルの位置で中身の種類〈空白・記号など〉を見て、値は書かない）
* 走査は `check-sheets-reader.yml` の入力 `variants`（ITJ-02、cloudflare に入っている）を cloudflare で手動実行する。コードは変えない
* 直す2行（チャット側が cloudflare c5a19a10 で読んだ。着手時に確かめ直し、食い違えば止まる）:
   * `assets/saikyo.js` 688行の「簡略化:」の行。ITJ-06 の提案1のとおり、写しが実際に効く2つの場面（キャッシュに残った古い saikyo/vs/ の HTML が新しい saikyo.js を読むとき・search_match.js の読み込みに失敗したとき。写しが無いと ReferenceError で動かない）を理由に足す。「次の一手」は実物に合わせて直す。`簡略化:` の語は変えない
   * `assets/search_match.js` 2行目のコメント。使う側の「assets/saikyo.js(個人成績)」を、対戦成績も含む書き方に直す
* JS の版の印がファイルの中身から作られるなら、再生成で saikyo/ などのページの版の印が変わる（要確認）

手順

1. #415 に着手中のコメントを残す（本文・状態・ラベルは変えない）。`check-sheets-reader.yml` を cloudflare で入力 `variants` を付けて手動実行し、結果をログの `## 経過` に表で全部書く。「前提」の見込みと突き合わせる。
2. 2行のコメントを直す（コードの行は変えない）。決定の「やらない」6件（ITJ-03 の提案2・3・4・6、ITJ-04 の1回目の提案3、と ITJ-06 の2件を直したこと）を docs/decisions の分野のファイルに書く。テストを回し、関係するページを再生成して差分を種類ごとに数える。
3. CLAUDE.md の自己レビューの後、下の条件を満たせばマージする。走査が見込みどおりなら、#415 に締めのコメント（入れた Chat-Ref の一覧 ITJ-01〜07、残した別名の3行、「やらない」にした提案と理由へのリンク）を書き、`状況:` のラベルを外してから閉じる（CLAUDE.md「issueの着手ルール」）。

止まる条件

* 「前提」の2行が実物と違う
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が、この指示で変える行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* セッションからの手動実行が 403 で拒まれた: 平野さんに https://github.com/retroeater/mj/actions/workflows/check-sheets-reader.yml の「Run workflow」（ブランチは cloudflare、`variants` にチェック）を頼む文を報告に書いて止まる
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して成功なら止まらない
* 走査の結果が見込みと違う（字体違いの表記の組が、別名の3組と「（伏せた値）」のほかに残る、など）: コメントの直しは条件を満たせばマージしてよい。ただし #415 は閉じずに、残った組を全部書いて止まる
* マージの条件（1つでも外れたらマージせずに止まる）:
   * 差分のうち JS は2つのコメントの行だけ（`git diff` でコメントでない行が0）
   * `python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` がすべて通る
   * 再生成の差分が、JS の版の印とシートの変化で説明できる行に収まる（想定外の行は全部書いて止まる）
   * 差分の範囲が `assets/saikyo.js`・`assets/search_match.js`・版の印が変わったページ・`docs/decisions/`・`docs/logs/` に収まる
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）
* マージ後の check-run の失敗・push 検知の再生成の失敗は、今回の変更によるものなら止まる。無関係なら原因を報告に書いて残りを進めてよい。本番の反映が15分で確かめられなければ「未確認の項目」に回して完了にする

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions の分野のファイルへ）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-ITJ-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d11817bc）: https://github.com/retroeater/mj-logs/tree/main/guide/d11817bc

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d11817bc/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
