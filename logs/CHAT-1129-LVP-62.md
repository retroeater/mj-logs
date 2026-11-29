# CHAT-1129-LVP-62

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1129-lvp-tbl
- 着手時HEAD: ffb4b6703

## 指示

【Claude作成】Claude Code 向け指示：LVP-61 の続き（案C: 複数の卓を続けて配信した回戦の動画は「4人×卓の数」を認める。確かめが通れば LVP-59〜62 をマージし、live/・pro/ を作り直す） Chat-Ref: CHAT-1129-LVP-62 マージ: 承認済み（チャットで）。ただし手順2の確かめが通ったときだけ 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1129-lvp-tbl への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。CHAT-1129-LVP-61 の続きなので、リモートの work/1129-lvp-tbl を使う（LVP-59〜61 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1129-lvp-tbl origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
LVP-61 は、【3】の行3755（若獅子戦12期 ベスト16CD卓４回戦、`MDx0S4_qRfM`）を8人にしたことで「回戦の動画は4人」の決まりに当たり、b16-c・b16-d のページが消えるため、マージの前に止まった。平野さんが案C を選んだので、決まりを広げてから、LVP-61 の手順（生成物を戻す→マージ→live/・pro/ を作り直す→本番で確かめる）をやり直す。
決定（2026-11-29、平野さん）

* LVP-61 の案C: 同じステージの複数の卓を続けて配信した回戦の動画は「4人×卓の数」の対局者を認める。条件は、LVP-59 の分け方で卓ごとに4人に分かれること（LVP-48 の「回戦は4人」の決まりを広げる）。【3】の行3755 は8人のまま
* 手順2の確かめが通れば、そのまま LVP-59〜62 の直しを cloudflare へマージしてよい。マージの後、cloudflare で live/ と pro/ を作り直す（LVP-61 の決定のとおり。確かめ用の生成物は戻す）

前提（チャット側。平野さんの決定ではない）

* 広げる決まりの場所と書き方（LVP-48 の判定、`live_candidate.py`・`live_layer3.py`・`generate_live_pages.py` のどこか）は Code が実物で選ぶ。分かれないとき（ラベル無し・4人ずつにならない）は今の「4人」の決まりのまま（ページを出さない）
* 確かめ用の生成物は、LVP-59・60 の 096cb4d6c・1615fc9c3 と LVP-61 の 513f4f947、この指示で作るもの
* 桜蕾戦12期の行4197（`yjX-3duubqU`、回戦でない CD 卓の動画）は LVP-61 で問題なかったと見ている（要確認。LVP-61 のログの経過で確かめる）
* 朝のチャットから届いた伝言（LVP-55 を案2 で貼り直す）は、LVP-56・57 で済んでいる（チャット側の確かめ）。この指示では扱わない

手順

1. 案C を入れ、テスト（8人の回戦で2卓に分かれる・分かれない、4卓の16人）を足してテストを通す。docs/decisions/live.md（LVP-62 の決定。LVP-48 の決まりを広げたこと）と docs/notes/live-channel-write.md・live-page-design.md の該当の節を直す
2. 全ページの dry run で、LVP-61 で数えた差分との違いが若獅子戦12期 b16-c・b16-d（とそのトップ・期のページ・検索の行・pro/ の該当の選手）だけであることを確かめる。作業ブランチで live/ を生成し、プレビューで b16-c・b16-d がそれぞれの卓の4人（C: 早川健太・福良翔・安東郁敬・チャップマン、D: 伊藤佑樹・高橋大輔・鳴海拓斗・松岡優太）で出ること、実況・解説が両方に同じ1組であることを headless Chrome（375px と 1280px）で確かめ、表にする
3. 確かめが通ったら、LVP-61 の手順1〜3（確かめ用の生成物を戻す→テストと check-assets.yml→cloudflare へマージ→cloudflare で live/・pro/ を作り直し Workers Builds の成功まで→本番で LVP-61 の手順2のページと若獅子戦12期 b16-c・b16-d を確かめる→#362 にコメント）を行う

止まる条件

* 他セッションの着手中コメントが #362 にあり、まだ終わっていない
* 手順2の確かめが通らない（ページが出ない・卓の4人が違う・説明できない差分がある）。マージせずに止まる
* 案C の変更が、決まりの判定の数行とテストを大きく超える（50行を超えるなど）。案を書いて止まる
* 【3】の行3755・4197 の P 列が LVP-60 の表の「足したあとの P 列」と違う
* 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の build_individual の近くは LVP-56 の前提のとおり止まる理由にしない）
* テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-62.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1129-lvp-tbl は未マージで、cloudflare からの後れ0。#362 に他セッションの着手中なし（最後は LVP-61 の判断待ち）。着手中コメントを書いた。進行中の実行なし。未マージの work/ で live の生成を変えるのは work/1101-prp-pub だけ（前提のとおり）。冒頭の雛形の行の欠けなし
- 桜蕾戦12期の行4197（`yjX-3duubqU`）: LVP-61 の経過のとおり、b16-c は C 卓の4人、b16-d は D 卓の4人に分かれていた（回戦でない動画で、4人の決まりに当たらない）。P 列は LVP-60 の表のとおり
- 行3755 の P 列: LVP-61 の生成の警告で8名。今回の生成で、b16-c・b16-d に LVP-60 の表の C 卓・D 卓の4人がそのまま出たので、表のとおり

### 手順1: 案C を入れた（feat コミット）

- 場所: `build_video()` の回戦の人数の判定（LVP-48 の `GAME_PLAYERS`）。まとめ単位が同じステージの複数の卓なら「4人×卓の数」を通す（判定を `same_stage_tables()` に切り出し、`split_videos_by_table()` と共用）
- `load_videos()` で、卓ごとに分ける処理を本数の数え（`shared_units`）より前に移した。そのうえで `unsplit_multi_table_game()` が、4人でない回戦の行のうち卓ごとの4人に分かれなかったものを、警告「回戦の動画の対局者がN名（卓ごとの4人に分かれない）」で公開しない。卓が1つの回戦の動画は今までどおり4人だけ
- 規模: generate_live_pages.py +27 −5 行。テスト（MultiTableGamePlayersTest、4本）: 8人が2卓に分かれる、ラベルが無く分かれない（公開しない）、4卓の16人、卓が1つの8人（公開しない）。2356件 OK
- docs: live-page-design.md（回戦の動画の対局者の節）、live-channel-write.md（「【3】の扱い」に、同じステージの複数の卓の動画は1行のまま全部の卓の人を入れることと、回戦の4人×卓の数を足した）、decisions/live.md（LVP-62 の決定）

### 手順2: dry run・生成・プレビュー

- dry run（run 46248568413、compare_ref は LVP-61 の版 ffb4b6703）: 差分31件。個別26ページは、戻る wakajishi/12/b16-c・b16-d と、8人のだれかが対局者に出るページ（「他の対局」の件数）で、ほかに無い。ほかは live/index.html・live/wakajishi/12.html・live/wakajishi/index.html（本数）・data/live_pages.json・sitemap-live.xml（2ページが戻る）。行3755 の警告は消え、残る警告は行4436（第15期プロクイーン決定戦１回戦の5名、LVP-60 から出ている既存のもの）だけ
- 生成（run 46248698373、6aa187777）。Workers Builds 成功
- プレビュー（headless Chrome、375px・1280px、UA に mj-internal）:

| 確かめたこと | 375px | 1280px |
|---|---|---|
| 若獅子戦12期 b16-c | 200。対局者 早川健太・福良翔・安東郁敬・チャップマン、実況 内村翠・解説 渡辺史哉 | 同じ |
| 若獅子戦12期 b16-d | 200。対局者 伊藤佑樹・高橋大輔・鳴海拓斗・松岡優太、実況・解説は b16-c と同じ1組 | 同じ |
| 桜蕾戦12期 b16-c・d | c: 黒崎れむ・夏目一花・廣岡璃奈・倉田梨央 / d: 夏川夏未・長谷川夏音・李佳・山内梨乃香。実況 大和・解説 白銀紗希は両方に同じ | 同じ |
| 若獅子戦12期の期のページの行 | C 卓・D 卓がそれぞれの4人 | 同じ |
| 検索「第12期若獅子戦 鳴海拓斗」・「… 早川健太」 | 鳴海拓斗: b8-a・b16-d・b16 / 早川健太: b8-a・b16-c・b16（別の卓のページは出ない） | 同じ |
| 横のはみ出し | なし | なし |

  スクショ（scratchpad の pw62/）: wakajishi-12-b16-c-375.png など4ページ×2幅

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 05fa2841）: https://github.com/retroeater/mj-logs/tree/main/guide/05fa2841

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/05fa2841/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/11554cda.md
