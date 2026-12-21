# CHAT-1221-TSC-01

- 着手日時: 2026-12-21
- 対象issue: なし（起票する）
- ブランチ: work/1221-tsc
- 着手時HEAD: b221798f

## 指示

【Claude作成】Claude Code 向け指示：「タイトル戦」の掲載対象の拡大を検討する issue を起票する
Chat-Ref: CHAT-1221-TSC-01
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-tsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-tsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
title/（タイトル戦）に載せる大会を広げる検討の issue を新しく立てる。あわせて、載せる大会を「区分×状態」ではなく「表示 Y/N」で決める形に変えることも検討する。この指示では起票だけを行い、コード・シート・docs は変えない。
決定（2026-12-21、平野さん。検討の方向として。確定は issue の検討の後）

* Mトーナメントを title/ に追加したい
* 發王戦・日本オープン・RMUクラウンは要検討
* 「タイトル戦」シートで載せる大会を、「区分×状態」ではなく「表示 Y/N」で決めるようにしたい。「区分」は「主催」に名前を変えて参考の項目にし、「状態」の「継続」は廃止する
* コスモビューティーグランプリは正式なタイトル戦ではなく番組（イベント）なので、title/ の対象外として整理する
* 検討の後に対象外とした大会の行は、「タイトル」シートから削除する（先にバックアップを取る）
* BIG1カップ・RMUクラウンなどは今も続いている、他団体が主催し連盟プロも出られる大会。以前は title/ に載せていたが、今は載せていないので「タイトル」シートの更新を続けていない（掲載を決めたら、抜けている回を補う必要がある）

前提（チャット側。平野さんの決定ではない）

* 今の仕組み（チャット側が読んだもの）
   * docs/notes/title-pages.md の 7〜11行目: title/ が扱うのは「タイトル戦」タブの区分=連盟 かつ 状態=継続 の大会だけ。それ以外の大会はページ・`title/search.json`・歴代・入口・`sitemap-title.xml` に出さない
   * 同じ文書の 167行目付近: 区分・状態の空欄・想定外の値は警告。200行目付近: 「タイトル戦」タブを変えると「タイトル」タブとの整合で生成が止まることがある
   * 「自動掲載」の列は live/ の掲載を自動にする大会を指す列（docs/decisions/live.md の 2026-11-16 の節〈CHAT-1116-LVP-21・22〉、`scripts/lib/live.py`〈要確認〉）。title/ の出し分けには使っていない（要確認）。「タイトル」タブにも行ごとの「表示」列（Y/N）が既にある
* 平野さんが 2026-12-21 に送った「タイトル戦」シートの値（チャット側が読んだもの）: 区分=連盟以外・状態=継続 は Mトーナメント・日本オープン・發王戦・麻雀最強戦・BIG1カップ・RMUクラウン。区分=連盟・状態=終了 は 皓王戦・チャンピオンズリーグ・グランプリ。「タイトル」シートに發王戦の行は無かった（#470 の時点〈2026-09-29〉には第23期の行があった。消した経緯は要確認）
* 関係する issue（チャット側が REST で検索した。2026-12-21）: #687（open、/live: コスモビューティーグランプリを新しいタイトル戦として載せる。未決に「タイトル戦の一覧に足すか」がある）、#470（closed、第23期發王戦の順位）、#222（closed、title/ の新構成）。同じ論点の open issue は見つからなかった
* issue の題の案: 「タイトル戦（title/）の掲載対象を広げる・掲載を表示 Y/N で決める形に変える」
* 本文の案（実物に合わせて直してよい）: 「平野さんの方向（2026-12-21）」（上の決定の欄をそのまま写す）／「今の仕組み」（下の手順2で調べたもの）／「論点」／「関係する issue」／「進め方（チャット側の案）」
   * 論点の案:
      * 新しい「表示」の列と「自動掲載」（live/）の関係。分けたまま置くか、1列にするか
      * 「タイトル」タブの行ごとの「表示」列と名前が重なる。列名を変えるか
      * 区分を「主催」に変え、状態をやめるときに直すコード・テスト・docs の箇所（下の手順2の一覧）
      * 發王戦・日本オープン・RMUクラウンの採否と、その基準（例: 連盟プロが出場できるか、決勝の記録が揃うか）
      * 載せる大会の「タイトル」シートの抜けている回の補充（BIG1カップは第28回〈2025〉まで、RMUクラウンは第15期〈2023〉まで。チャット側が平野さんのファイルで読んだもの）
      * コスモビューティーグランプリを対象外として整理するとき、#687 をどうするか（閉じる／題を「/live に番組として載せる」に直す 等）。決めるのは平野さん
      * 対象外とした大会の行を「タイトル」シートから消す前のバックアップの取り方と、消した後に生成が止まらないか（「タイトル」タブとの整合の検査）
   * 進め方の案: (1) 採否の決定 (2) 列の作り替え（シートとコードを同じ指示で。暫定の読み替えを入れるなら外すきっかけを決める） (3) Mトーナメントほかの追加と行の補充 (4) 対象外の行の削除（バックアップの後）
* ラベルの案: 「分野: データ」「対象: title」。どちらかが無ければ付けずに報告に書く

手順

1. 同じ論点の issue を、クローズ済みとコメントの決定まで含めて検索する（検索語の例: 区分・状態・自動掲載・連盟以外・他団体・Mトーナメント・發王戦・RMU・BIG1・日本オープン・コスモビューティー）。上の前提に無い同じ論点の open issue があれば、起票せずに止まって報告する。未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`）が「タイトル戦」タブの読み方を変えているかも確かめ、ログに書く
2. 「タイトル戦」タブの「区分」「状態」「自動掲載」を読んでいるコード・テスト・docs の箇所を洗い出す（ファイルと関数・行番号の表。title/・live/・jpml_pros・pro/・トップなど、呼び出し元も含める）。title/ が「自動掲載」を使っていないことと、Mトーナメント（期の表記=年）を載せたときの期ページの名前の形（麻雀最強戦の `2021.html` と同じになるか）も確かめる
3. 1・2 の結果を本文に入れて issue を起票する。題・本文は上の案をもとにする。本文の「平野さんの方向」は決定の欄を写し、チャット側の案と分けて書く。シートの ID・URL は書かない（ブックは「R_タイトル戦_マスタ」）

止まる条件

* 手順1で、同じ論点の open issue がある
* 手順2で、前提の「今の仕組み」と食い違う（例: title/ が「自動掲載」も読んでいる、区分・状態を読んでいない）。食い違いは本文に書き、起票の前に止まる
* コード・シート・docs/decisions・docs/notes を変える必要が出た（この指示では変えない。ログだけ）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。起票した issue の番号と、手順2の表の全件をログにも書く
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-TSC-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致する
- Chat-Ref の重複: `git log --all --grep CHAT-1221-TSC` 0件。識別子 TSC: `git log --all -E --grep 'CHAT-[0-9]{4}-TSC-'` 0件、`docs/logs/CHAT-*-TSC-*.md` の追加 0件（`git fetch --unshallow` の後）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 指示文の issue の state: 起票の指示で、着手・コメント・クローズの対象の issue は無い（#687・#470・#222 は経緯の参照）
- 作業ブランチ: `origin/work/1221-tsc` もローカルも無し → `git checkout -b work/1221-tsc origin/cloudflare`（着手時 HEAD b221798f）
- ガイド文に規則を足す指示ではない（表の確認は対象外）

### 手順1: 同じ論点の issue

REST の `search/issues`（`repo:retroeater/mj is:issue <語>`。題・本文・コメントが対象）で、区分・状態・自動掲載・連盟以外・他団体・Mトーナメント・發王戦・RMU・BIG1・日本オープン・コスモビューティー・「タイトル戦 表示」・主催 を引いた。

- 同じ論点（title/ の掲載対象を広げる／掲載を「区分×状態」以外で決める）の open issue は無い
- 関係するもの:
  - #222（closed）本文「他団体の大会（区分=連盟以外）をどこまで載せるか: 当面は載せない（2026-09-18 決定）」。slug の一覧に `Mトーナメント m-tournament / 日本オープン nihon-open / BIG1カップ big1-cup / RMUクラウン rmu-crown / 麻雀最強戦 saikyo / 發王戦 ryuou` がある。最強戦は「区分=連盟以外のため title/ に無い（2026-09-29 確認）」
  - #497（closed）「JPMLリーグ」を「タイトル戦」タブに追加（大会を足す手順の前例）
  - #687（open）コスモビューティーグランプリを /live に載せる
  - #470（closed）第23期發王戦の順位
  - #455（closed）`/title/<slug>` の 301 を大会ごとに `_redirects` へ手で書く
- 「コスモビューティー」は検索で0件（#687 の題にあるが、語の切り方で当たらない）。#687 は番号で直接読んだ
- 指示文の前提に無い同じ論点の open issue は無い → 止まる条件に当たらない

未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare`、10本）の差分（`git diff --no-renames --name-only origin/cloudflare...<b>`）で、`generate_title_pages.py`・`lib/live.py`・`lib/live_layer3.py`・`research_candidates.py`・`docs/notes/title-pages.md`・`scripts/tests/test_title*` を変えているものは無い。

- `work/1219-srv-icon`: title/ の生成物を含むが、変えたのは `scripts/lib/page.py`（ICO の sizes）で「タイトル戦」タブの読み方は変えていない
- `work/1221-aic-titles`: `workers/ask` だけ。「5大会の外のタイトル戦」を ask の予定のデータ（title/ の大会名）と `data-profile.json` の `titles` から答える。タブは読まないが、title/ に載る大会が増えると ask が答える大会も増える（間接の依存）

### 手順2: 「区分」「状態」「自動掲載」を読む箇所

シートの値は読めなかった（`SHEETS_READER_SA_KEY` が環境に無い。`lib/sheets.py` の `SheetsReadError`。確かめはワークフローで行う決まり、docs/notes/sheets-reader.md）。下はコードと docs だけから書いた。行番号は cloudflare b221798f。

#### コード（区分・状態）

| ファイル | 関数・箇所 | 行 | 読み方 |
|---|---|---|---|
| scripts/generate_title_pages.py | モジュールの docstring | 11 | 「扱うのは区分=連盟 かつ 状態=継続 の大会だけ」 |
| 同 | `EXPECTED_HEADERS[TAB_TAIKAI]` | 58 | 必須の見出し `大会名・slug・表示順・区分・状態`（欠けると止まる） |
| 同 | `NAMED_HEADER_TABS` | 65 | 「タイトル戦」は見出しの名前で列を読む（「自動掲載」の列があっても止まらないため、#362） |
| 同 | `KUBUN_JPML`・`KUBUN_OTHER`・`STATUS_ACTIVE`・`STATUS_ENDED` | 87–88 | 値「連盟」「連盟以外」「継続」「終了」 |
| 同 | `Taikai`（`kubun`・`status`・`is_shown`） | 208–226 | `is_shown` = 区分が連盟 かつ 状態が継続 |
| 同 | `load_taikai()` | 379–418 | 区分の空欄は「連盟以外」とみなし警告、想定外の値・状態の空欄/想定外は警告。413 行で表示する大会の slug 空欄の扱い |
| 同 | `check_unshown_rows()` | 441 | 表示しない大会の行は警告の対象外 |
| 同 | `load_periods()` | 488 | 表示しない大会の行は `hidden_entries` へ（期にまとめない。行の検査はする） |
| 同 | `taikai_body()` の docstring | 946 | 区分・状態の行は出さない（どの大会も連盟・継続、TP-14） |
| 同 | `prepare()` | 1343, 1357, 1379–1380 | `load_taikai` の呼び出し、`hidden_taikai`、記録の無い大会・載せる大会の一覧 |
| 同 | `member_row_counts()` | 1413–1418 | 期ページの行数と「表示する大会の表示=Y の行数」を照らす（食い違えば止める） |
| 同 | `main()` | 1465–1468 | 出力「非表示の大会(区分=連盟 かつ 状態=継続 以外)」と大会ごとの `kubun`・`status` |
| scripts/research_candidates.py | `date_targets()` | 421–426 | 調べもの C の対象を `is_shown` の大会に絞る |
| 同 | `load_rank_targets()`・`load_date_targets()` | 1593–1606 | `gtp.fetch_tab(TAB_TAIKAI)`・`gtp.load_taikai()` を呼ぶ |

live/（`scripts/lib/live.py` の `TITLE_HEADERS = ("大会名", "slug", "表示順")` 39行、`parse_titles()` 167行、`generate_live_pages.load_titles()` 332–333行）は区分・状態を読まない。jpml_pros.html は pro/ に置き換わっており、pro/・トップは「タイトル戦」タブを読まない（下の間接の依存）。

#### コード（自動掲載）

| ファイル | 関数・箇所 | 行 | 読み方 |
|---|---|---|---|
| scripts/lib/live_layer3.py | `AUTO_TITLE_HEADERS`・`fetch_auto_titles()` | 52–53, 90–94 | 「タイトル戦」の `大会名・自動掲載`。列が無い・重複は ValueError |
| 同 | `fetch_matches()` | 97–102 | 【3】と【2】を合わせるときに `fetch_auto_titles()` を呼ぶ |
| 同 | `merge_records()` | 156–176 | 掲載が空欄で大会が自動掲載 Y なら【2】の「掲載（自動）」を使う |
| 同 | `pending_rows()` | 310–321 | 保留の行（自動掲載 Y の大会だけ） |
| scripts/append_live_layer3_candidates.py | `prepare_notice()` | 105–118 | 保留の知らせ（列が読めなければ知らせだけ止める） |
| scripts/generate_live_pages.py | `load_videos()` 付近 | 339–340 | `live_layer3.fetch_matches(layer2)` |
| **scripts/generate_title_pages.py** | **`read_layer3()`** | **1321–1324** | **`live_layer3.fetch_matches(layer2, …)` を呼ぶ → 期ページの「放送」の節に出す行が「自動掲載」で決まる** |

#### 間接の依存（title/ の生成物を読むもの。載せる大会が変わると中身が変わる）

| ファイル | 関数・箇所 | 行 | 読むもの |
|---|---|---|---|
| scripts/generate_pro_pages.py | `load_titles()`・`title_wins()` ほか | 103, 424–425, 1160–1170, 1374 | `title/search.json`（獲得タイトル・決勝進出の件数） |
| scripts/generate_top_page.py | 決勝の出来事 | 53, 110–111, 308 | `title/search.json` と期ページの決勝日 |
| scripts/generate_ask_data.py | `finals_data()` | 141–160 | `title/search.json` の鳳凰戦だけ（ほかの大会は使わない） |
| scripts/generate_ask_data_schedule.py | `contest_of()`・`aliases_of()`・`contest_ids()` | 59–81 | `title/search.json` の大会名。`contest_ids()` の docstring に「最強戦は title/ に無い」 |
| scripts/lib/wayhome.py | `load_period_paths()` | 393–399 | `title/search.json` の期ページ（帰り道の題から期ページへ） |
| scripts/generate_live_pages.py | `title_period_section()` | 967–978 | リポジトリにある title/ の期ページへの節 |
| workers/ask/src/ask.mjs | 選手の決勝 | 1479 | `/title/?q=` への案内 |
| scripts/tests/test_title_redirects.py | `test_each_taikai_has_trailing_slash_redirect` | 26–31 | `title/` の大会のディレクトリごとに `_redirects` の 301 が要る（大会を足すと1行要る） |

#### テスト

| ファイル | 箇所 | 行 |
|---|---|---|
| scripts/tests/test_title_tab_headers.py | 「自動掲載」の列があっても同じ値を読む・「状態」が欠けたら止める | 40–52 |
| scripts/tests/test_title_check.py | `taikai_row()`（区分・状態の既定値）、`load_taikai` の検査、`is_shown` の擬似 | 32, 48–68, 122–123 |
| scripts/tests/test_research_candidates.py | `taikai()`（`kubun`・`status`）、他団体の大会を外す | 795–812 |
| scripts/tests/test_descriptions.py | `Taikai(kubun=…, status=…)` | 41 |
| scripts/tests/test_title_years.py | `Taikai(kubun=…, status=…)` | 23 |
| scripts/tests/test_live_layer3.py | `fetch_auto_titles()`・`merge_records(auto_titles=…)`・`pending_rows` | 282–321 |
| scripts/tests/test_append_live_layer3_candidates.py | 「自動掲載」が読めないときの知らせ | 48–58 |

#### docs

| ファイル | 箇所 |
|---|---|
| docs/notes/title-pages.md | 「ページと生成」7–11行（区分=連盟 かつ 状態=継続）、「生成を止める条件と警告」167行（区分・状態の警告）、「シートを直すときの注意」200行（「タイトル戦」タブは区分・状態の正本） |
| docs/notes/static-generation.md | 374行（表示・区分・状態のように表示対象が変わる列を出力に出す） |
| docs/notes/live-channel-write.md | 219行（「自動掲載」が Y の大会） |
| docs/notes/live-page-design.md | 207行（帝王戦の「自動掲載」） |
| docs/decisions/live.md | 2026-11-16 の節（306–339行。「自動掲載」の列を足した・title/ と jpml_pros の生成の直し）、517・526行（チャンピオンズリーグを N）、369・387・632・642行（紅龍戦）、851行 |
| docs/decisions/wayhome.md | 243行 |
| #222 本文（issue） | 34・37・43・78・101・137・153・170・196行（区分・状態・連盟以外の扱い） |

#### 確かめたこと

- title/ の大会の出し分け（ページ・`title/search.json`・歴代・入口・`sitemap-title.xml`）は `Taikai.is_shown`（区分×状態）だけで決まり、「自動掲載」は使っていない。前提のこの点は合う
- **ただし title/ の生成は「自動掲載」を間接に読む**: `prepare()` → `read_layer3()` → `live_layer3.fetch_matches()` → `fetch_auto_titles()`。期ページの「放送」の節に出す行（【3】の掲載が空欄の行を【2】の自動の値で載せるか）が「自動掲載」で決まる。列が無ければ title/ の生成も止まる（ValueError）
- 区分・状態は読んでいる（上の表）
- Mトーナメントの期ページの名前: `Period.path` は `<slug>/<期>.html`、期は「期」列の数字（`load_periods()` が数字以外を止める）。期の表記が「年」なら題は `Mトーナメント2025`（`expected_title()` の `KIND_YEAR`）、ファイルは `title/m-tournament/2025.html`。麻雀最強戦の `title/saikyo/2021.html` と同じ形になる（slug は #222 の一覧の `m-tournament`）。「タイトル」タブの今の行の期の表記はシートを読めず確かめていない。旧表 `jpml_titles.html`（廃止の直前 b6dacbedfc^）には「Mトーナメント2023〜2026」の題があり、年の形と合う
- 載せたら `_redirects` に `/title/m-tournament  /title/m-tournament/  301` が要る（`test_title_redirects.py`）
- 決定の欄の「BIG1カップ・RMUクラウンなどは…以前は title/ に載せていた」: title/ は公開（2026-09-28）から区分=連盟以外を載せていない（#222 の 2026-09-18 の決定）。載せていたのは旧表 `jpml_titles.html`（2026-09-30 に廃止、b6dacbedfc）で、BIG1カップ・RMUクラウン・日本オープン・發王戦・麻雀最強戦の題があった
- 「タイトル」シートに發王戦の行が無い件: シートを読めず確かめていない

### 止まる判断

止まる条件「手順2で、前提の『今の仕組み』と食い違う（例: title/ が『自動掲載』も読んでいる…）。食い違いは本文に書き、起票の前に止まる」に当たると判断した。前提の「title/ の出し分けには使っていない」は合うが、title/ の生成は期ページの放送の行のために「自動掲載」を読む。論点の「『表示』と『自動掲載』を1列にするか」に効くため、起票の前に止めた。

あわせて、CLAUDE.md「作業ログ」は判断待ちの最後の push で指示の「決定」を `docs/decisions/title.md` に足すよう求めるが、指示文は「docs/decisions を変える必要が出た」を止まる条件にしている。どちらに従うかを判断待ちにし、docs/decisions は変えていない。

### 起票する本文の案（起票していない）

題: タイトル戦（title/）の掲載対象を広げる・掲載を表示 Y/N で決める形に変える
ラベル: 分野: データ・対象: title（2026-12-21 に REST の labels で両方あることを確かめた）
見出しはログの節と紛れないよう2段下げて書いた（起票の時に `####` を `##`、`#####` を `###` に戻す）

```markdown
title/（タイトル戦）に載せる大会を広げることと、載せる大会を「タイトル戦」シートの「区分×状態」ではなく「表示 Y/N」で決める形に変えることを検討する。ブックは「R_タイトル戦_マスタ」。

#### 平野さんの方向（2026-12-21。検討の方向として。確定はこの issue の検討の後）

- Mトーナメントを title/ に追加したい
- 發王戦・日本オープン・RMUクラウンは要検討
- 「タイトル戦」シートで載せる大会を、「区分×状態」ではなく「表示 Y/N」で決めるようにしたい。「区分」は「主催」に名前を変えて参考の項目にし、「状態」の「継続」は廃止する
- コスモビューティーグランプリは正式なタイトル戦ではなく番組（イベント）なので、title/ の対象外として整理する
- 検討の後に対象外とした大会の行は、「タイトル」シートから削除する（先にバックアップを取る）
- BIG1カップ・RMUクラウンなどは今も続いている、他団体が主催し連盟プロも出られる大会。以前は title/ に載せていたが、今は載せていないので「タイトル」シートの更新を続けていない（掲載を決めたら、抜けている回を補う必要がある）

#### 今の仕組み（2026-12-21、cloudflare b221798f のコードを Claude Code が読んだもの）

- title/ に載る大会は「タイトル戦」シートの区分=連盟 かつ 状態=継続 の大会だけ（`generate_title_pages.Taikai.is_shown`）。それ以外はページ・`title/search.json`・歴代・入口・`sitemap-title.xml` に出さない。#222 の「他団体の大会は当面載せない（2026-09-18）」の形
- 「以前は載せていた」のは旧表 `jpml_titles.html`（2026-09-30 に廃止）。title/ は公開から区分=連盟以外を載せていない
- 「自動掲載」は大会の出し分けには使っていない。ただし title/ の生成は `read_layer3()` → `live_layer3.fetch_matches()` → `fetch_auto_titles()` で「自動掲載」を読み、期ページの「放送」の節に載せる行（【3】の掲載が空欄の行）を決めている。列が無ければ title/ の生成も止まる
- live/ は「タイトル戦」シートの大会名・slug・表示順と「自動掲載」を読み、区分・状態は読まない
- 「タイトル戦」シートの見出し `大会名・slug・表示順・区分・状態` は必須（`EXPECTED_HEADERS`）。「区分」を「主催」に変える・「状態」を消すと、コードを同時に直さない限り title/ の生成が止まる
- Mトーナメントの期ページは、期の表記が「年」なら `title/m-tournament/<年>.html`（麻雀最強戦の `title/saikyo/2021.html` と同じ形）。`_redirects` に `/title/m-tournament` の 301 を1行足す（`scripts/tests/test_title_redirects.py`）

##### 区分・状態・自動掲載を読む箇所

（ログ CHAT-1221-TSC-01 の「手順2」の表をここに写す: コード〈区分・状態〉・コード〈自動掲載〉・間接の依存・テスト・docs）

#### 論点

- 新しい「表示」の列と「自動掲載」（live/。title/ の期ページの放送の行にも効く）の関係。分けたまま置くか、1列にするか
- 「タイトル」タブの行ごとの「表示」列と名前が重なる。列名を変えるか
- 区分を「主催」に変え、状態をやめるときに直すコード・テスト・docs の箇所（上の表）。見出しの検査があるので、シートとコードは同じ指示で変える
- 發王戦・日本オープン・RMUクラウンの採否と、その基準（例: 連盟プロが出場できるか、決勝の記録が揃うか）
- 麻雀最強戦を載せるか（区分=連盟以外・状態=継続。saikyo/ との重なりは #222 で「統合は後日検討」。ask の `contest_ids()` は「最強戦は title/ に無い」を前提にしている）
- 載せる大会の「タイトル」シートの抜けている回の補充（BIG1カップは第28回〈2025〉まで、RMUクラウンは第15期〈2023〉まで。チャット側が平野さんのファイルで読んだもの）
- コスモビューティーグランプリを対象外として整理するとき、#687 をどうするか（閉じる／題を「/live に番組として載せる」に直す 等）。決めるのは平野さん
- 対象外とした大会の行を「タイトル」シートから消す前のバックアップの取り方と、消した後に生成が止まらないか（「タイトル」タブとの整合の検査、`member_row_counts()`）
- 載せる大会が増えると、pro/ の獲得タイトル・トップの決勝の出来事・ask の「5大会の外のタイトル戦」・帰り道の期ページへのリンクも増える（`title/search.json` を読むため）

#### 関係する issue

- #222（closed）title/ の新構成。他団体の大会は当面載せない（2026-09-18）
- #497（closed）JPMLリーグを「タイトル戦」タブに足した（大会を足す前例）
- #687（open）/live: コスモビューティーグランプリ
- #470（closed）第23期發王戦の順位
- #455（closed）`/title/<slug>` の 301

#### 進め方（チャット側の案）

1. 採否の決定
2. 列の作り替え（シートとコードを同じ指示で。暫定の読み替えを入れるなら外すきっかけを決める）
3. Mトーナメントほかの追加と行の補充
4. 対象外の行の削除（バックアップの後）

Chat-Ref: CHAT-1221-TSC-01
```

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-TSC-02
- ブランチ: work/1221-tsc
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-TSC-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-tsc
- 確認用URL: なし
- マージ: ログと決定のみ（ログだけ。docs/decisions は変えていない）
- issue: なし（起票していない。本文の案は `## 経過` の「起票する本文の案」）
- 判断が必要なこと:
  - title/ の生成は、大会の出し分けには「自動掲載」を使わないが、期ページの「放送」の節に載せる行を決めるために「自動掲載」を読む（`read_layer3()` → `live_layer3.fetch_matches()` → `fetch_auto_titles()`）。止まる条件の例に当たると読んで起票の前に止めた。この食い違いを本文の「今の仕組み」に書いた案（`## 経過`）のとおり起票してよいか
  - 「決定」の欄を `docs/decisions/title.md` に足すか。CLAUDE.md「作業ログ」は判断待ち・完了の最後の push で足すよう求めるが、指示文は docs/decisions を変えないとしている（今回は足していない）
- 未確認の項目:
  - シートの値（「タイトル戦」の区分・状態、「タイトル」の Mトーナメントの期の表記、發王戦の行の有無、BIG1カップ・RMUクラウンの最終の回）は確かめていない。`SHEETS_READER_SA_KEY` が環境に無く、シートは読めない（docs/notes/sheets-reader.md）。起票の後に、列を作り替える指示でワークフロー（`--check`）で読む
  - 「決定」の欄の最後の行（BIG1カップ・RMUクラウン…「以前は title/ に載せていた」）は平野さんの判断ではなく事実の記述と読める。載せていたのは旧表 `jpml_titles.html` で、title/ には載せたことがない（`## 経過`「確かめたこと」）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b221798f）: https://github.com/retroeater/mj-logs/tree/main/guide/b221798f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md
