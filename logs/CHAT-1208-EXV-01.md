# CHAT-1208-EXV-01

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-exv
- 着手時HEAD: fee6977

## 指示

【Claude作成】Claude Code 向け指示：番組「プロテスト」（exam/）を、平野さんが動画のブックのシート「プロテスト」に足した動画で再生成し、本番（cloudflare）へ入れる Chat-Ref: CHAT-1208-EXV-01 マージ: 承認済み（チャットで。2026-12-08 13:25、平野さん。条件つき: 下の「止まる条件」に1つでも当たれば cloudflare の ref での再生成をせずに止まる） 作業ブランチ: クラウドセッションで実行する。work/1208-exv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-exv の作成と push、cloudflare の ref での `regenerate-page.yml` の手動実行（生成物の cloudflare へのコミット）を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
平野さんが番組「プロテスト」に動画を追加した（シート「プロテスト」に行を足した）。週次の `all` を待たずに exam/（一覧と各話）を作り直して本番に出す。生成のコードは変えない（データの追加だけ）。
決定（2026-12-08、平野さん）

* プロテストに動画を追加したので再生成する（13:03）
* 次の条件をすべて満たせば、確認なしで本番（cloudflare）まで進めてよい（13:25）: ① check の実行で止まる理由が0件 ② 差分が exam/ と sitemap-exam.xml だけ ③ 各話のファイルは増えるだけで消えない（増えた動画IDを表でログに書く）

前提（チャット側。平野さんの決定ではない）

* 生成は `regenerate-page.yml` の手動実行で、ページ名は `exam`（一覧）と `exam_episodes`（各話）。`target_page` に2つを空白区切りで渡せる（docs/notes/github-actions.md「regenerate-page.yml」の「複数ページは…配列で渡す」から。要確認。渡せなければ1つずつ2回実行する）
* 足した本数・動画IDはチャット側では分からない（平野さんは本数を言っていない）。今の本番の exam/ は12本（docs/notes/video-exam.md。要確認、今の cloudflare の exam/ の各話のファイル数で数える）
* タイトル・公開日・再生時間は /live の層1 `data/live_channel_raw.jsonl` から引き、層1に無い動画IDがあると生成が止まる（docs/notes/video-exam.md「構成」）。足した動画が今朝の取り込み（update-live-channel）より後に公開されたものなら、層1に無く止まりうる
* 出演者に「登録が無い人」「写真が読めない人」があっても止まる（同じ節の `prepare()`）

手順

1. 作業ブランチ work/1208-exv（origin/cloudflare から）の ref で、`regenerate-page.yml` を入力 `check` 付き・`target_page: exam exam_episodes` で手動実行する。止まる理由があれば、その一覧（動画ID・理由。人の名前は理由に出たとおり）をログに書いて止まる
2. 止まる理由が0件なら、cloudflare の ref で `regenerate-page.yml` を `target_page: exam exam_episodes`（check・dry_run なし）で手動実行する。コミットされた差分を見て、変わったファイルが exam/ と sitemap-exam.xml だけであること、exam/ の各話のファイルが消えずに増えていることを確かめる。増えた動画IDを表（動画ID・見出し・公開日・出演者の人数）でログに書く。一覧の「動画（全N本）」の N をログに書く
3. Workers Builds の成否を docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」のとおり確かめ、本番の https://ryoei.pro/exam/ と増えた各話の URL（どちらも `?v=<未使用の値>` を付ける）が 200 で、一覧に増えた動画のカードがあることを確かめる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件（1〜3のどれかに当たれば、cloudflare の ref での再生成〈手順2〉をせずに止まる）

1. 手順1の check で止まる理由が1件以上ある（層1に無い動画IDなら、翌朝の取り込みの後に出し直せるかを「判断が必要なこと」に書く）
2. 手順1の実行が success でない（一時的な接続の失敗・Sheets API の 429 は、失敗したジョブだけを1回再実行して success なら止まらない）
3. 増えた動画が0本と見込める（check の出力などで分かる場合）

* 手順2の後で、差分に exam/・sitemap-exam.xml 以外のファイルがある、または exam/ の各話のファイルが1つでも消えている: 戻さずに止まり、ファイルの一覧と理由の見立てをログに書く（チャット側が戻すかを判断する）
* 手順3で Workers Builds が失敗した、または本番が 200 でない: 止まって原因をログに書く
* cloudflare の ref での実行・push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（作業ブランチに生成物は入れない。作業ブランチの変更はログだけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-EXV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・`EXV` の重複なし（全ブランチの履歴・リモートの work/ を検索）。issue 指定なし。実装を含まない（データの追加だけ）ので0章ゲートの対象外。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。手順0: ログの「指示」欄の末尾は指示文の最後の行と一致
- 作業ブランチ: `origin/work/1208-exv` は無く、`git checkout -b work/1208-exv origin/cloudflare`（着手時 HEAD fee6977）
- 前提の確かめ:
  - `regenerate-page.yml` の `target_page` は `set -f` のうえ単語分割で `regenerate.py` に渡す（「複数ならスペース区切り」）ので、`exam exam_episodes` を1回で渡せる。実行でも「対象: exam, exam_episodes」と出た
  - cloudflare の exam/ の各話のファイルは12本（index.html を除く）。前提の12本と一致
  - check（`--check`）は `lib/exam.py` の `prepare()` を通り、「<N>本。」を出す。シートは読むだけ（書く処理なし）
- 起動前のスプレッドシートを読み書きする実行: in_progress・waiting は0件。queued に「候補の調べもの」（research-candidates.yml、2026-12-07T19:13Z 作成の workflow_dispatch）が1本あるが、ジョブが1つも始まっていない（9時間 queued のまま）。これは候補のシート（別のブック）を読み書きするもので、動画のブックのシート「プロテスト」には書かないため、起動を妨げないと判断した
- 手順1: run 47986672011（work/1208-exv、check、`exam exam_episodes`）→ success。結果:
  - exam: 通る（13本）/ exam_episodes: 通る（13本）。注釈「check: 止まるページなし」→ 止まる理由0件
  - シート「プロテスト」は13件。今の12本から1本増える見込み（止まる条件3に当たらない）
  - 警告は各ページ3件（「別名」の行を使わない、の3件で、プロテストの行とは別の名前の辞書の警告。止まる理由ではない）
- 手順2: 起動直前にも in_progress・waiting は0件（queued は上の1本のまま）。cloudflare は fee6977。run 47986859781（cloudflare、`exam exam_episodes`、check・dry_run なし）→ success（regenerate success、wayhome_prev・wayhome_notice は skipped）。コミット 44709c83de「chore: regenerate exam/index.html exam/ via GitHub Actions」（範囲 fee6977..44709c83de）
  - `git diff --name-status --no-renames fee6977 44709c83de`: `M exam/-PoeE0Bm2sE.html`・`A exam/bHrWitW4nCo.html`・`M exam/index.html`・`M sitemap-exam.xml` の4件だけ。D（削除）は0件。各話は12→13本
  - 増えた動画:

    | 動画ID | 見出し | 公開日 | 出演者の人数 |
    |---|---|---|---|
    | bHrWitW4nCo | 【2027年度後期プロテスト応募受付中！】Mリーガー白鳥翔プロにプロテストのことを聞きました！ | 2026年12月3日 | 2 |

  - 一覧の表示は「動画（全13本）」（N=13）
  - `exam/-PoeE0Bm2sE.html` の変更は、前の最新回からの「最新」の札を外し「次の動画」（bHrWitW4nCo）を足したもの。あわせて出演者の並びが「本田朋広・部谷幸則」→「部谷幸則・本田朋広」に変わった。`lib/exam.py` の `split_names()` はセルの「、」区切りの順のままで並べ替えないので、シートのその行のセルが書き換えられたと見る（行を足しただけ、の前提とは違うが、決定②③の範囲内。判断が必要なことに書いた）
- テスト: 44709c83de を一時の worktree に取り出し `python3 -m unittest discover -s scripts/tests` → Ran 2822 tests、OK
- 手順3:
  - `gh api "repos/retroeater/mj/commits/44709c83de/check-runs?filter=all"`: 「Workers Builds: mj」completed・success（同じ external_id の in_progress と2つ）。summary に Preview の URL は無い → 本番のビルド
  - 本番（UA に mj-internal、`?v=exv<時刻>`）: https://ryoei.pro/exam/ 200、https://ryoei.pro/exam/bHrWitW4nCo.html 200（題は新しい回のもの）、https://ryoei.pro/exam/-PoeE0Bm2sE.html 200
  - 本番の一覧は「動画（全13本）」で、カード `<a class="mj-video-card-link" href="bHrWitW4nCo.html">` がある。本番の一覧の HTML は 44709c83de の exam/index.html と一致（diff なし）
- 差分のレビュー（新しい文脈のサブエージェント、1回）:

  | 指摘 | 扱い |
  |---|---|
  | 決定②③を満たす。新しい各話・一覧・サイトマップの形は既存と同じ（前後のリンク・最新の札・ItemList・件数4か所・lastmod） | 意図どおり（要修正なし） |
  | -PoeE0Bm2sE の出演者の並びの変化はコードでなくシートの書き換えで、意図どおりかの確認を推奨 | 判断が必要なことに書いた（セッションからシートの編集は確かめられない） |
  | top/index.html の番組の新着は同じシートを読み、まだ -PoeE0Bm2sE を載せている | 意図どおり（決定②の範囲外。top/ は毎朝の取り込み〈update-live-channel〉の最後の再生成の対象なので、翌朝に反映される見込み。未確認の項目に書いた） |
  | `llms.txt` の「動画12本の一覧」が13本と合わなくなった（手書き） | 判断が必要なことに書いた（決定②の範囲外の変更になるため直していない） |

- 作業ブランチの変更はログと決定（docs/decisions/exam.md）だけ。生成物は cloudflare の ref の実行で入った

## 報告

- 状態: 判断待ち / 続き: CHAT-1208-EXV-02
- ブランチ: work/1208-exv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-EXV-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-exv
- 確認用URL: なし（生成物は cloudflare の ref の実行で本番に直接入った。確認したのは本番の /exam/ と /exam/bHrWitW4nCo.html。この版の印は一覧の「動画（全13本）」）
- マージ: 済（44709c83de。cloudflare の ref の regenerate-page.yml の実行のコミット。ログと決定は追いの push で入れる）
- issue: なし
- 判断が必要なこと:
  - `llms.txt` のプロテストの行が「動画12本の一覧」のまま（今は13本）。直すかどうか（直すなら1行の別の指示）
  - シート「プロテスト」の既存の行（-PoeE0Bm2sE）の出演者の並びが「本田朋広、部谷幸則」→「部谷幸則、本田朋広」に変わっていた（各話の題・紹介文・写真カードの順が変わり本番に出た）。意図した書き換えか平野さんに確かめたい（ほかの回と同じ50音順にそろう形）
- 未確認の項目: トップ（top/index.html）の番組の新着は、まだ前の回（-PoeE0Bm2sE）。翌朝（2026-12-09）の取り込みの最後の再生成で bHrWitW4nCo に替わる見込み。チャット側が 2026-12-09 の朝の後に https://ryoei.pro/ の新着を見れば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 69ee22bd）: https://github.com/retroeater/mj-logs/tree/main/guide/69ee22bd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/69ee22bd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
