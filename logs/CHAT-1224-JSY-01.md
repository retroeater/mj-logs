# CHAT-1224-JSY-01

- 着手日時: 2026-12-24
- 対象issue: #550、#535
- ブランチ: work/1224-jsy
- 着手時HEAD: 2408da9ee6e21ec3030de67e155f5b250ef9b9dc

## 指示

【Claude作成】Claude Code 向け指示：辞書シートの更新を本番に入れ、辞書のダウンロードを形式ごとに数え、`llms.txt` に Gboard を足す

Chat-Ref: CHAT-1224-JSY-01

マージ: 条件つき承認

貼る時機: 平野さんが「辞書」シートに64行を貼り、2行の読みを直した後（手順1の `check` の語数で確かめる。満たされなければ変更せずに止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-jsy を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-jsy の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-jsy を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
辞書（`resource_dictionary.html`）の語を増やし、どの形式がどれだけ使われているかを月次で見られるようにする。`llms.txt` の説明を今の対応形式に合わせる。

### 決定（2026-12-24、平野さん）
「辞書」の改善案20個（チャット側が出した。リポジトリに一覧は無い）への回答。
- 採用: 案1（読みの直し。發王戦「りゅうおうせん」と永井孝典「ながいこうすけ」は今のシートが正しいので直さない）・案2（基本用語の漢字表記を足す）・案3（別の読みを足す）・案4（称号と略称を足す）・案5（成績の用語を足す）・案7（`llms.txt` の辞書の行に Gboard を足す）・案8（形式ごとのダウンロード数を数える）・案12（Mリーグの選手の入れ替えを年1回点検する）
- 検討: 案6（ページの題を変える）・案9（2回目以降の更新手順を載せる）・案10（読みの食い違いの検査）・案11（Mリーグの人名の品詞）・案13（語を足した日にトップの新着へ出す）・案15（姓だけ・名だけの変換）・案17（専用の OGP 画像）・案19（オンラインでの自動反映）
- 案14（Mac・iPhone 対応、#535）: 検討。iPhone に対応したい。iPhone の Gboard でもよい
- 保留: 案16（他団体の選手を足す）
- 却下: 案18（ATOK 対応）・案20（意味も載せた用語集のページ）

### 前提（チャット側。平野さんの決定ではない）
- 「前2件は正しい」という回答を、發王戦・永井孝典は今のシートの読みが正しい、と読んだ（最高位戦の公式サイトの表記と本人の note の表記とも一致した）
- シートの変更の見込み: 一般用語 +61行・連盟用語 +3行（連盟プロ・Mリーグの行数は変わらない）。読みの直しは2行（一般用語の三色同刻「さんしょうどうこう」→「さんしょくどうこう」、Mリーグの ABEMAS「あべます」→「あべまず」）。2026-12-24 の cloudflare の `dic/` は一般用語 583・連盟用語 137・連盟プロ 1,097・Mリーグ 71、ページの語数 1,868 なので、貼った後は 644・140・1,097・71、1,932 の見込み
- チャット側の判断: 数えるのは形式のボタンを押した回数で、名前は `dic-msime`・`dic-google`・`dic-gboard`。送る値の種類は今と同じ（名前・系統・画面幅の区分）で、新しい種類の値は足さない
- チャット側の判断: `llms.txt` の行の形式の並びは「Microsoft IME・Google 日本語入力・Gboard」
- 案12 の年1回の予定は、チャット側がカレンダー「ryoei.pro」に作った。この指示では何もしない

## 手順
1. `regenerate-page.yml` を作業ブランチの ref・入力 `check`・`target_page: resource_dictionary` で手動実行し、カテゴリごとの語数が前提の見込みと合い、止まる理由が無いことを確かめる。合えば、作業ブランチで `resource_dictionary` を再生成する。`dic/` の差分は、足した行・直した行を全部ログに書く（連盟プロの差分は人数だけ）
2. 自ドメインの計測に、辞書の形式のボタンを押した数を足す。やり方は docs/notes/hit-worker.md「名前の足し方」のとおりで、同じ文書の「数えるもの」の表と、月次のコメント（形式ごとの数）にも足す。`resource_dictionary.js` の動き（保存と、保存の後の手順の表示）は変えない。#550 に、足した名前をコメントする（本文・状態・ラベルは変えない）
3. `llms.txt` の辞書の行の対応形式に Gboard を足す。#535 に、案14 の回答（iPhone に対応したい、Gboard でもよい。方法はチャット側が調べて伺う）をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
- 手順1の語数が、一般用語 644・連盟用語 140 と違う（行を貼り終えていない・2度貼った。どちらも何も変えずに、実際の語数を書いて止まる）。連盟プロ・Mリーグの数だけが違うときは、差の理由（在籍者の増減など）をログに書いて進む
- 三色同刻・ABEMAS の読みが直っていないだけのときは、止まらずに進み、`## 報告` の「未確認の項目」に書く
- 同じ論点の issue がある、#550 か #535 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが `assets/hit.js`・`workers/hit/`・`scripts/fetch_hit_counts.py`・`llms.txt` の同じ行・関数・節を変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 検査（`scripts/tests/js/hit.test.js`・`workers/hit/test/`・`scripts/tests/`）が通り、形式のボタン3つを押したときに名前が1つずつ送られ、ほかの場所を押しても送られないことを検査で確かめている
- マージの後、本番の受け口が新しい名前を受け取ること・ページの語数が変わったことを、記録を残さない形で確かめられる範囲で確かめる。15分で本番が古いままなら「未確認の項目」に回して完了にする
- 決定は docs/decisions/features.md（`llms.txt`・計測に関わる分は当たる分野のファイル）に足す
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-JSY-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2408da9e）: https://github.com/retroeater/mj-logs/tree/main/guide/2408da9e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2408da9e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2408da9e.md
