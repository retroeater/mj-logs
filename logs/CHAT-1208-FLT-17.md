# CHAT-1208-FLT-17

- 着手日時: 2026-12-08
- 対象issue: #722（閉じたまま）
- ブランチ: work/1207-flt-order
- 着手時HEAD: 7f34e2516

## 指示

【Claude作成】Claude Code 向け指示：Mつくの一覧を連盟プロの後に並べ、コメント2か所と docs を直して、条件を満たせば作り直しの順番の変更（CHAT-1207-FLT-15・1208-FLT-16）を cloudflare へマージする
Chat-Ref: CHAT-1208-FLT-17
マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。2026-12-08 00:42 に平野さんが、この条件でのマージをほかの問いと分けて認めた）
貼る時機: いつでも（CHAT-1208-FLT-16 は判断待ちで止まっている。FLT-12〜16 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1207-flt-order の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1207-flt-order を続けて使う（CHAT-1207-FLT-15・1208-FLT-16 の変更の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-FLT-16 の判断待ちへの回答。作業ブランチ work/1207-flt-order に、Mつくの一覧の並び・コメント2か所の書き換え・docs の直しを足して、cloudflare へマージする。

### 決定（2026-12-08、平野さん）
- FLT-16 の判断待ち1は A: Mつくの一覧（`mtsuku`）も `RUN_LAST` で pro/ の後に並べる（00:41。2026-12-08 00:09 の「pro/search.json を読むページは pro/ の後に並べる」に揃える）。study・exam の一覧は出力に効かないので足さない（Code の報告のとおり）
- FLT-16 の判断待ち3は A: `lib/pro_search.py` 4行目の `簡略化:` を「pro/ より先に動くページ（輪の組）は前の生成の索引を読む」の趣旨に絞り、`generate_pro_pages.py` 11行目の「ほかのページの後に作る」を「読むページの後に作る」の趣旨に直す（00:41。コードは変えず、コメントの行だけ）
- FLT-16 の判断待ち4: docs/notes/static-generation.md の良栄の行の「シート「R_良栄」」を「スプレッドシート「R_良栄」」に、同じセルの ryoei-world.md への参照の重複を1つに直す（00:42、チャット側の提案を了承）
- テストが通り、前後の表で作り直すページの集合が変わらず順番だけが変わり、差分が `scripts/regenerate.py`・生成スクリプトのコメントの行（`簡略化:` の削除と上の2か所の書き換え）・docs・テストだけで、新しい輪が見つからなければ、マージしてよい（00:42）

### 前提（チャット側。平野さんの決定ではない）
- FLT-16 で「手順のずれ: #722 の着手のコメントがコードを変えた後になった」とあった。今回は #722 へのコメントを手順1の最初に書く
- マージ後の自動の作り直し（regenerate-page.yml）は、`scripts/regenerate.py` や生成スクリプトの変更で選ばれるページがあれば動く（シートを読む）。その差分は止まる条件に当てない（今回の変更による差分かどうかで見る）

## 手順
1. #722 に着手をコメントする（閉じたまま）。CHAT-1208-FLT-16 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1208-FLT-17` を足す。上の決定の形に直す（`RUN_LAST`・並びの検査・コメント2か所・docs）
2. 確かめ: テスト。`all` と各生成スクリプトだけが変わったときの `--changed` の `run_order()` の結果を、変更の前（origin/cloudflare）と後で出し、ページの集合が同じで並びだけが変わったことをログに載せる。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 止まる条件に当たらなければ、スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから、CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする（読み書きするかどうかは Code がワークフローとスクリプトで確かめる）。マージ後、本番の `Workers Builds: mj` が success であることを確かめ、#722 に SHA と `Chat-Ref: CHAT-1208-FLT-17` をコメントする（閉じたまま）

## 止まる条件（1つでも当たればマージせずに止まる）
- 前後の表で、作り直すページの集合が変わる（増える・減る）
- 決定に書いた組（title/・live/、pro_pages と7ページ）のほかに、順では解けない読み合い（輪）が見つかった
- 差分に、`scripts/regenerate.py`・生成スクリプトのコメントの行（`簡略化:` の削除と決定の2か所の書き換え）・docs・テスト以外が入る（生成スクリプトのコードが変わる、生成物が変わる）
- 自己レビューで直す必要のある指摘が出て、2回の往復で解けない。ただし、指摘が docs・コメントの文言の直しだけなら、直してよい（直したものを報告に書く）
- 決定に無い形を選ぶ必要が出た
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `scripts/regenerate.py` の同じ行・関数、または書き換えるコメントの行を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしは docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。取り込んだ後はテストと前後の表の確かめをやり直す
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-FLT-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 00e55663）: https://github.com/retroeater/mj-logs/tree/main/guide/00e55663

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/00e55663/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00e55663.md
