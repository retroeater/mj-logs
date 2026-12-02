# CHAT-1202-MHT-01

- 着手日時: 2026-12-02
- 対象issue: #671
- ブランチ: work/1202-mht
- 着手時HEAD: 07f2fb391

## 指示

【Claude作成】Claude Code 向け指示：#671 に「鳳凰位 歴代」の着地の結果と、称号をほかの大会へ広げる決定をコメントし、広げる候補の大会を一覧にする
Chat-Ref: CHAT-1202-MHT-01
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変えるのは docs/logs と docs/decisions/ だけ）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1202-mht〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1202-mht の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1202-mht を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1202-mht origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
朝の報告（2026-12-02）で、title/houou/ に「鳳凰位」を入れた効果（#671）が出ていたことを確かめた。平野さんが、ほかの大会にも称号を広げると決めた。#671 に結果と決定を書き、次の指示（実装）で使う大会の一覧を残す。コードも文書も変えない。

### 決定（2026-12-02、平野さん）
- 大会ページの title・説明文に称号を入れる形（HOLDER_TITLES）を、鳳凰戦のほかの大会にも広げる

### 前提（チャット側。平野さんの決定ではない）
- 広げる大会と各大会の称号（例: 十段位・王位）は、まだ決めていない。この指示で候補の一覧を作り、次の指示で決める。#671 は閉じない（広げる実装が済んでから閉じるか決める）
- 実装の入口は scripts/generate_title_pages.py の `HOLDER_TITLES = {"houou": "鳳凰位"}`（origin/cloudflare の 113行付近、「簡略化:」のコメントあり。シートに称号の列は無い）。朝のチャットが 2026-12-02 に origin/cloudflare で読んだ。食い違えば止まる
- 結果の数（朝のチャットが docs/gsc/2026-12-01/20261101-20261128/query-page.csv から読んだ。期間 11/1〜11/28）:

  | クエリ | ページ | クリック | 表示 | 掲載順位 |
  | --- | --- | --- | --- | --- |
  | 鳳凰位 歴代 | title/houou/ | 16 | 261 | 5.31 |
  | 鳳凰位 歴代 | houou/ranking/total/ | 3 | 166 | 8.39 |
  | 歴代鳳凰位 | title/houou/ | 1 | 89 | 7.3 |
  | 歴代鳳凰位 | houou/ranking/total/ | 1 | 51 | 8.59 |
  | 麻雀 鳳凰位 歴代 | title/houou/ | 0 | 34 | 5.59 |
  | 麻雀 鳳凰位 歴代 | houou/ranking/total/ | 0 | 20 | 8.75 |
  | 歴代 鳳凰位 | title/houou/ | 0 | 17 | 6.65 |
  | 歴代 鳳凰位 | houou/ranking/total/ | 0 | 10 | 8.6 |
  | 鳳凰戦 歴代 優勝者 | title/houou/ | 3 | 27 | 3.26 |
  | 鳳凰戦 歴代 優勝者 | houou/ranking/total/ | 0 | 5 | 9.4 |

  比べる値は docs/gsc/2026-11-01/title-effect.md の (2)（「鳳凰位 歴代」は表示 115 が houou/ranking/total/ に着地・クリック 0、title/houou/ は 0）

## 手順
1. #671 の題と状態を読む（題「「鳳凰位 歴代」の検索を title/houou/ へ着地させる（title に「鳳凰位」・ランキングからのリンク）」・open の見込み）。違えば止まる。直近7日に同じ趣旨（結果の数と広げる決定）のコメントがあれば、足さずに止まる。他セッションの着手中コメントがあれば止まる。issue の本文・状態・ラベルは変えない（着手中のコメントは書く）
2. query-page.csv の上の表の行を origin/cloudflare の実物で確かめる（数が食い違えば実物の値を使い、食い違いをログに書く）。あわせて generate_title_pages.py（と、それが読む大会の定義）から、title/ の大会の slug・大会名・HOLDER_TITLES に入っているかを全件で表にする。同じ query-page.csv で、各大会名の称号らしい語（「◯◯位」など）＋「歴代」を含むクエリの表示・クリック・着地ページが分かれば表に添える（無ければ「なし」）
3. #671 にコメントする。文面: 「【朝の報告からのフォロー（CHAT-1202-MHT-01、2026-12-02）】」＋結果の表（手順2で確かめた値、比べる値）＋決定（上の「決定」）＋大会の一覧の表（全件）＋頼むこと「広げる大会と称号を決めて実装する指示を、この issue の系列のチャットで作る」＋「返事はこの issue に。朝のチャットは追わない」

## 止まる条件
- 前提（HOLDER_TITLES の形、#671 の題・状態）が実物と食い違う
- 同じ趣旨のコメントが直近7日にある、他セッションの着手中コメントがある
- 未マージの work/ ブランチが scripts/generate_title_pages.py の HOLDER_TITLES を変えている（読むだけなので重なりはログに書いて進め、コメントにも書く。止まらない）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（決定は docs/decisions/ に足す）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1202-MHT-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子の確認: `CHAT-[0-9]{4}-MHT-` のコミット・ログはどちらも0件（重複なし）。work/1202-mht はローカル・リモートとも無く、origin/cloudflare（07f2fb391）から作った
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 0. 指示欄の末尾は指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 手順1: #671 の題は指示文どおり、state は open。最後のコメントは 2026-11-06（CHAT-1106-MFQ-06 の結果）で、直近7日に同じ趣旨のコメント・他セッションの着手中コメントは無い
- 前提: origin/cloudflare の `scripts/generate_title_pages.py` 113行が `HOLDER_TITLES = {"houou": "鳳凰位"}`、112行に「簡略化:」のコメント。一致
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）で、`git diff origin/cloudflare...<branch> -- scripts/generate_title_pages.py` に `HOLDER_TITLES` を含むものは無い
- 手順2: query-page.csv の10行は指示文の値とすべて一致（食い違いなし）。比べる値は title-effect.md (2) の 11-01 の行（「鳳凰位 歴代」→ houou/ranking/total/ 0・115・8.13、title/houou/ には着地なし）
- 大会の一覧: 大会はシート「大会」から読むため、origin/cloudflare の生成済み `title/<slug>/index.html` の `<title>` から slug・大会名を取った（21件）。HOLDER_TITLES に入っているのは houou だけ
- クエリの集計: 「歴代」と大会名・略称・称号らしい語を含むクエリを大会ごとに集めた（スクリプトは scratchpad、使い捨て）。称号（「◯◯位」）＋歴代は鳳凰位と十段位（「十段位 歴代」「麻雀 十段位 歴代」→ title/judan/ 0/11）だけ。大会名＋歴代は王位戦・女流桜花・プロクイーン・麻雀日本シリーズ・世界麻雀にあり、#671 の表の参考列に入れた。「理麗麻雀 歴代 優勝 者」は大会名でないため除いた
- 手順3: #671 に着手中（https://github.com/retroeater/mj/issues/671#issuecomment-7332848547 ）と本文（https://github.com/retroeater/mj/issues/671#issuecomment-7332848844 ）をコメントした
- 決定を docs/decisions/seo-bing.md に足した（#671 の決定がある分野）

## 報告

- 状態: 完了
- ブランチ: work/1202-mht
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1202-MHT-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1202-mht
- 確認用URL: なし
- マージ: 済（0547abf85、ドキュメントのみ）
- issue: #671
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d39eacad）: https://github.com/retroeater/mj-logs/tree/main/guide/d39eacad

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d39eacad/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d39eacad.md
