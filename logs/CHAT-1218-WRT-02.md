# CHAT-1218-WRT-02

- 着手日時: 2026-12-18
- 対象issue: #365
- ブランチ: work/1218-wrt-2
- 着手時HEAD: eff74071cc

## 指示

【Claude作成】Claude Code 向け指示：WRC リーグ第20期を貼った JWRC タブを確かめ、jwrc/ などを再生成して本番に出す（#365） Chat-Ref: CHAT-1218-WRT-02 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たさないときだけ本番の再生成を行う） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-wrt-2 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1218-WRT-01 の TSV を平野さんが「JWRC」タブに貼ったので、シートを生成と同じ経路で確かめ、JWRC タブを読むページ（jwrc/ ほか）を再生成して本番に出す（#365）。CHAT-1218-WRT-01 の続き。
決定（2026-12-18、平野さん）

* CHAT-1218-WRT-01 の TSV（93行）を JWRC タブに貼った。「合計」の列は、貼った後に既存の行の数式をコピーして数式にそろえた（2026-10-15 の「合計は数式の列」のまま）
* 第20期の93行の「表示」は Y にした（2026-10-15〈CHAT-1015-MCK-13〉の「Y にするのは平野さん」の手順で、貼った直後に Y にした）
* 貼った値が下の見込みと合えば、平野さんがログを見る前に本番の再生成まで進めてよい（check と照合が平野さんの確認の代わり）

前提（チャット側。平野さんの決定ではない）

* 見込みの値は CHAT-1218-WRT-01 のログの `## 経過`「(a)」「(c)」の表が正（ここに数を写さない。照合はその表と比べる）。目安: 第20期は93行・「通過」30行（1〜30位）・「敗退」63行・合計の和 1,637.1・「表示」は93行とも Y
* 「表示」が Y の行の数は `JWRC.rows`（1,000〜4,000）の範囲に収まる見込み（要確認。第19期までの Y の行の数＋93）
* JWRC タブを読むページ（再生成の対象）は `regenerate.py` から洗い出す（jwrc_pages・WRC の質問データ・pro_pages などの見込み。要確認）。WRC-R の反映（CHAT-1211-WRE-01）では pro/ を一緒に再生成して、無関係な書籍・記事の更新が6ページ確認なしで出た。今回は差分を種類に分けて許す種類を決め、ほかが出たら止める（docs/notes/chat-routines.md「生成物を含む変更の止まる条件」）
* 既存の JWRC・生成物に無い名前が12人（CHAT-1218-WRT-01 の「(b)」）。うち2人（楊旭暉・エドウィン）はプロの名簿の生成物にも無い。生成で止まる・警告が出るかは check の結果で見る
* `JWRC.result_urls` の第20期は 118137.html で入っている（CHAT-1218-WRT-01 の「(d)」）

手順

1. CHAT-1218-WRT-01 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1218-WRT-02` を足す。スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。`regenerate.py` で JWRC タブを読むページを洗い出してログに書き、`regenerate-page.yml` を作業ブランチ work/1218-wrt-2 の ref・入力 `check`・`target_page` にそのページで手動実行する。止まるページ・警告をすべてログに書く。
2. 同じ対象を cloudflare の ref・`dry_run: true` で手動実行し、変わるファイルの一覧（`git diff --numstat`）を全件ログに書き、種類に分ける: (i) jwrc/ と WRC の質問データ（第20期の行が入る・時点が「第20期終了時点」になる） (ii) pro/ のうち第20期に出た93人のページと、それに伴う索引・サイトマップ (iii) それ以外（第20期に出ていない選手の pro/ のページ、ほかの大会・ほかのシート〈書籍・記事など〉の更新による差分）。(iii) が1件でもあれば、本番の再生成をせずに止まる。
3. 止まる条件に当たらなければ、同じ入力で `dry_run: false` を cloudflare の ref で手動実行する。コミットの後、生成物の第20期を CHAT-1218-WRT-01 のログの「(a)」「(c)」の表と照らす（人数・1位と最下位・「結果」の数・合計の和・第1〜5節の人数）。食い違えば再生成のコミットを revert して止まる。合えば本番（`?v=<未使用の値>` 付き）で jwrc/ の期別の第20期と、1位 町田志織の個人成績に第20期の行が出ることを確かめてログに書き、#365 に結果をコメントする（本文・状態・ラベルは変えない）。

止まる条件

* 手順1の check で止まるページがある（理由をすべて書く）
* 手順2の dry_run で (iii) の差分が1件でもある（全件をログに書く）
* 「表示」が Y の行の数が `JWRC.rows` の範囲の外
* 手順3の照合で、CHAT-1218-WRT-01 の「(a)」「(c)」の表と1つでも食い違う（revert してから止まる）
* 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は合計45分まで
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（作業ブランチの変更はログだけ）
* 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-WRT-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0.: このログの「指示」欄の末尾は、指示文の最後の行と一致
- Chat-Ref の重複: `CHAT-1218-WRT-02` のコミット 0件（`WRT` はこのセッションの WRT-01 で使ったもの）
- 作業ブランチ: `work/1218-wrt-2` はローカル・リモートとも無かったため `git checkout -b work/1218-wrt-2 origin/cloudflare`（起点 eff74071cc。WRT-01 のログと決定は cloudflare に入っている）
- #365: Open。最後の着手中コメントはこのセッションの WRT-01 のもの
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 4行ともある。「マージ:」は「承認済み（チャットで。…）」で、「承認済み（条件つき）」ではない。コード・ワークフローは変えない（生成物は cloudflare の ref の再生成でコミットされる）
- 続きの本数: WRT-01 → WRT-02 の2本目
- CHAT-1218-WRT-01 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-WRT-02` を足した

### 手順1: JWRC タブを読むページ

`scripts/regenerate.py --list` の32ページと生成スクリプトを見た:

- JWRC タブを直接読む: **jwrc_pages**（`generate_jwrc_pages.py` = `generate_houou_pages.py` を `JWRC` で動かす）・**ask_data_jwrc**（`generate_ask_data_jwrc.py`、`houou.using(houou.JWRC)`。`regenerate.py` の依存は ask_data・houou_pages のスクリプト）
- jwrc/ の生成物を読む: **pro_pages**（`jwrc/ask-players.json` から出場期数など。`RUN_LAST` で jwrc_pages の後に作る）
- pro/ の生成物をさらに読むページ（top_page・quiz_pages・ryoei_pages・番組のページなど）は対象に入れない。JWRC の値を直接は持たず、毎朝の取り込み（update-live-channel.yml が pro/・top などを作り直す）で追いつく。入れると第20期と無関係な差分（今日の一問など）が混ざる
- → 対象: `jwrc_pages ask_data_jwrc pro_pages`（`regenerate.py` が RUN_LAST の順に並べる）

実行中の run の確かめ（起動の前、REST の `actions/runs?status=…` で in_progress・queued・waiting・pending・requested を見た）:

- queued が1件だけ: 47899610594「候補の調べもの」（research-candidates.yml、2026-12-07 に起動、ジョブ 0件のまま。一度も始まっていない）。シートを読み書きする実行は動いていないので起動した

## 報告

- 状態: 対応中
- ブランチ: work/1218-wrt-2
- ログ: https://github.com/retroeater/mj/blob/work/1218-wrt-2/docs/logs/CHAT-1218-WRT-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-wrt-2
- 確認用URL: なし
- マージ:
- issue: #365
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj eff74071）: https://github.com/retroeater/mj-logs/tree/main/guide/eff74071

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/eff74071/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eff74071.md
