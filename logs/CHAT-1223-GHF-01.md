# CHAT-1223-GHF-01

- 着手日時: 2026-12-23
- 対象issue: #564
- ブランチ: work/1223-ghf-check
- 着手時HEAD: 41236e3e5999a390514ef44b8a7510c17bfff5e2

## 指示

【Claude作成】Claude Code 向け指示：check-assets の所要が延び直した原因を調べ、60秒以内に戻す

Chat-Ref: CHAT-1223-GHF-01

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ghf-check を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ghf-check の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-ghf-check を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
check-assets（マージ前の手動実行）は、CHAT-1220-WKP-74 で60秒以内に縮めたが、また60秒を超えている。60秒を超えると課金が2分になる。原因を調べて戻す（#564）。

### 決定（2026-12-23、平野さん）
- check-assets を60秒以内にする案を採る（docs/decisions/automation.md の CHAT-1223-WKP-81 の節の「検討: 7 check-assets を60秒以内に」を置き換える）

### 前提（チャット側。平野さんの決定ではない）
- Worker のテストが回る回は「2分の課金に収める」でよい（CHAT-1220-WKP-76 の決定）。この指示の「60秒以内」は、Worker のテストが回らない回を指す
- 済んでいる直し: `scripts/run_tests_parallel.py` の4プロセス化と `test_trailing_slash_redirects.py` の高速化（CHAT-1220-WKP-74。測った3回は 48・52・75秒、Python のテストの段は 28・28・50秒）。node のテストを同時に回す案は遅くなって取り消し済み。チェックアウトを浅くする案は、純増の確かめを飛ばすことになるので入れなかった
- 2026-12-23 02時台（JST）までの直近12回の成功（REST で読んだ）: ジョブは 62〜142秒で、12回とも60秒を超えた。Python のテストの段は 32〜57秒
- 延びた原因（テストの増加・特定の重いテスト・ランナーの速さのばらつき）は（要確認）
- チャット側の案: `ubuntu-slim`（1 CPU、単価は3分の1、15分の上限）で回す形も測って比べる。遅くなっても課金の分が3倍未満なら安いが、マージの待ち時間は延びる。ランナーを替えるかは平野さんが決めるので、この指示では替えない

## 手順
1. CHAT-1220-WKP-74〜76 のログ（消えていれば git の履歴か mj-logs）と直近の実行を読み、12/20 の直しの後から今までの所要の動きと、テストの件数・ファイルごとの所要の増えた分を表にする。原因を、テストの側とランナーの側に分けて書く
2. テストの件数と見る対象を減らさず、新しい依存も足さずに、重いテストを直す。直す前と後の件数（Python・JS・Worker）が同じことを確かめる
3. 作業ブランチで check-assets を3回手動実行し、所要と課金の分を書く。別に `runs-on` を `ubuntu-slim` にした形を1回だけ試して所要を書き、その変更は取り消してからマージする

## 止まる条件
- #564 に、check-assets の所要を扱う他セッションの着手中コメントがある
- 未マージの work/ ブランチが `scripts/run_tests_parallel.py` か check-assets.yml のテストの段、または直すテストの同じ関数を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 60秒以内に戻すのに、テストの削除・見る対象の縮小・新しい依存・ジョブの分割が要る（できた分はマージし、残りの案を「判断が必要なこと」に、減る分数の見込みを添えて書く）
- 差分が `scripts/tests/`・`scripts/run_tests_parallel.py`・`.github/workflows/check-assets.yml`・docs/notes・docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。冒頭の雛形の行: 欠けなし。同じ Chat-Ref のコミット・`GHF` の重複: なし。CLAUDE.md は起動時と origin/cloudflare で同じ
- #564 は open。check-assets の所要を扱う他セッションの着手中コメントは無い（同じ時に CHAT-1223-WKP-83 が着手中だったが、`timeout-minutes` を付ける指示で所要は扱わない）。着手中: https://github.com/retroeater/mj/issues/564#issuecomment-7961609979
- 未マージの `work/` ブランチ: `scripts/run_tests_parallel.py` を変えるものは無い。check-assets.yml は work/1223-wkp-timeout が `timeout-minutes: 20` の1行を足すだけ（テストの段ではない）。test_top_page.py・test_navbar.py は work/1221-top が変えているが、この指示で直す関数とは別の箇所。どれも止まる条件に当たらない
- 「マージ: 条件つき承認」の「止めるもの」: 当たらない（docs/notes は記録の置き換えだけで、規則は変えない）
- 前の決定との関係: CHAT-1220-WKP-75 の節に「node と git を使う Python のテストを軽くすること（b）はしない」、WKP-74 の案C に「node と Python のテストを1つの段にまとめる案は入れない」がある。今回の決定（60秒以内にする案を採る）と手順2（重いテストを直す）が新しいので、node を使うテストは直した。案C とは別で、同じ段に重ねたのは node のテストと pip のインストール（待ちが主）

### 手順1（所要の動きと原因）

REST で 12/20〜12/23 02:50（JST）の実行 169回とジョブのログを読んだ。下は WKP-74 の直しの後で、Worker のテストが回らない成功の回（133回）。「Python」は run_tests_parallel.py の出力の秒

| 日（JST） | 回数 | Python の件数 | JS の件数 | ジョブ 中央値（最小〜最大） | 60秒以下 | Python 中央値（最小〜最大） |
|---|---|---|---|---|---|---|
| 12/20 | 8 | 3,619 | 374 | 69秒（48〜80） | 2回 | 40.2秒（27.9〜51.8） |
| 12/21 | 38 | 3,626〜3,737 | 379〜388 | 70.5秒（54〜88） | 5回 | 41.8秒（29.6〜54.1） |
| 12/22 | 38 | 3,743〜3,829 | 388〜400 | 67.5秒（52〜83） | 5回 | 39.5秒（30.0〜55.5） |
| 12/23 | 49 | 3,831〜3,943 | 400〜441 | 72秒（56〜89） | 4回 | 43.2秒（31.6〜61.5） |

ほかの段の平均: チェックアウト 11〜12秒・node のテスト 5.5〜6.3秒・pip 4〜5秒。133回の課金は 250分

ファイルごとの増えた分（手元で WKP-74 のマージの版 33c60b3725 と今の版を、1ファイルずつ測った CPU の秒。子のプロセスを含む）:

| ファイル | 増えた秒 | 件数の増 | 中身 |
|---|---|---|---|
| test_pro_sns（新しい） | 2.4 | 32 | 全ページに正規表現を掛ける1件が 2.1秒 |
| test_doc_references（新しい） | 1.1 | 7 | 同じ文書を参照の数だけ正規化し直す |
| test_duplicate_definitions（新しい） | 1.1 | 7 | 全スクリプトの構文解析 |
| test_check_asset_limits | 1.0 | 5 | 全ページの gzip（#798） |
| test_search_match | 0.7 | 0 | 測りの揺れを含む |
| test_text_only_reading・test_external_row_mark・test_site_icon（新しい） | 1.5 | 21 | 全ページを読む |
| test_morning_report | 0.4 | 26 | — |
| 全体 | 約 87 → 94（約8%） | 323 | 178 → 187ファイル |

- **テストの側**: 12/20 から件数が 3,619 → 3,942（9%増）、手元の CPU 2 で 34.0秒 → 38.7秒。増えた分は約5秒で、延びの一部
- **前からあった無駄**（増えた分より大きい）: (1) node を使う13ファイルが、1件ごとに node を起動していた。(2) Python 3.14 では子のプロセスの既定の作り方が forkserver になり、4つの子がそれぞれ全モジュールを読み込み直していた。(3) テストの読み込みとコンパイルを親が1つのプロセスで済ませてから子に渡すので、ランナーで約5秒は1つの CPU しか使っていない。(4) `node --test` が CPU 2 では1本ずつだった（WKP-75 と同じ既定）
- **ランナーの側**: 速い回と遅い回の2つの山に分かれる。12/23 の49回は 32〜46秒（31回）と 52〜62秒（18回）に分かれて間が空き、work/1223-uix-band の2分違いの2回（51127434690・51127777567）も Python の段が 39秒と57秒。遅い回は4つのプロセスがそろって約1.4〜1.5倍遅いので、特定のテストではない。12/20 からあり（27.9 と 49.7秒）、この間に悪くなったとは言えない
- WKP-74 の測った3回のうち2回が速い側（48・52秒）だったため、60秒以内に収まったように見えていた。速い回でも余裕が8〜12秒しか無く、件数の増でその余裕が消えた

### 手順2（直したこと。5362595b33・c2b98509e1）

| 直し | 効き目（手元、直す前 → 後） |
|---|---|
| `scripts/tests/node_runner.py`（新しい）: プロセスごとに1つの node で順に回す。1本ごとに require の控えと globalThis を戻す。13ファイルの `node -e`・`node -` の起動をこれに替えた | test_top_page 7.5 → 0.7秒、test_title_js 5.5 → 1.1秒、test_pro_filter 3.5秒 → 0.3秒未満 など |
| run_tests_parallel.py の子を fork で作る | 読み込み直しが無くなる（38.7 → 33.5秒） |
| test_name_resolvers・test_convert_x_posts・test_doc_references: 同じ計算の結果を覚える | 2.7 → 0.8秒・2.0 → 0.9秒・1.1秒 → 約0.5秒 |
| test_pro_sns・test_page_body: 正規表現の前に、当たる文字が必ず含む字面を見る | 2.4 → 0.4秒 など |
| check-assets.yml: `node --test` を CPU の数だけ同時に。同じ段で pip のインストールと Python のコンパイルを重ねる | node のテスト 6.3 → 3.5秒。ランナーで 2つの段の計 約10秒 → 5〜8秒 |

- 足した依存・分けたジョブ・消したテストは無い
- 件数: Python は前からある 3,942件が同じ（ほかに node_runner.py の検査 test_node_runner.py の3件を足して 3,945件）・JS 441 → 441（check-assets で回る分）・Worker 488 → 488（`workers/` は変えていない）
- 失敗を隠さないことの確かめ（別の作業ツリーで、わざと落ちるテストを足した）: JS → 段のスクリプトが `::error::共通の部品のテストが落ちました` と exit 1、足さなければ exit 0。Python → run_tests_parallel.py が「失敗と誤り 1 件」で exit 1
- 直さなかったもの: test_fetch_redirect_counts の `test_non_bot_failure_is_noted_in_comment`（約2秒。実物のリポジトリの全履歴を読む。差し替えると、その読み取りを通るテストが無くなる）・test_sync_all_logs と test_regenerate（各4秒前後。実際のスクリプトを子のプロセスで呼ぶのが確かめの中身）

### 手順3（check-assets の手動実行）

直した後の3回（c2b98509e1）。直しの途中の2回（5362595b33）は 59・68秒で足りず、pip とコンパイルを重ねる直しを足した

| run | 結果 | ジョブ | 課金 | チェックアウト | node と pip | Python |
|---|---|---|---|---|---|---|
| https://github.com/retroeater/mj/actions/runs/51131218354 | success | 42秒 | 1分 | 10 | 5 | 21秒 |
| https://github.com/retroeater/mj/actions/runs/51131222382 | success | 45秒 | 1分 | 12 | 6 | 21秒 |
| https://github.com/retroeater/mj/actions/runs/51131227081 | success | 56秒 | 1分 | 11 | 8 | 30秒（遅い側のランナー） |

`ubuntu-slim`（55e18d14ea で1回だけ。a01692f575 で戻した）: https://github.com/retroeater/mj/actions/runs/51131563623 success、162秒 = 3分。Python のセットアップ 31秒（`ubuntu-latest` は 0〜1秒）・チェックアウト 18秒・node と pip 29秒・Python 76秒（CPU 1）。
単価が3分の1なので `ubuntu-latest` の1分と同じ費用（$0.006）で、待ちは約3〜4倍。60秒以内に収まる今は、替えても安くならない

レビューの直しと cloudflare の取り込みの後の、マージする版の3回（4e13118b8d）:

| run | 結果 | ジョブ | 課金 | node と pip | Python |
|---|---|---|---|---|---|
| https://github.com/retroeater/mj/actions/runs/51133852151 | success | 46秒 | 1分 | 7 | 21秒 |
| https://github.com/retroeater/mj/actions/runs/51133844131 | success | 49秒 | 1分 | 7 | 25秒 |
| https://github.com/retroeater/mj/actions/runs/51133848102 | success | 57秒 | 1分 | 8 | 36秒（遅い側のランナー） |

減る分の見込み（実測ではない）: 上の133回がすべて1分になれば 250 → 133分（117分、1日 約37分、月 約 $6〜7）

遅い側のランナーでは余裕が3〜4秒しか無い。直す前の遅い側には Python の段が 60秒を超えた回もあり、いちばん遅い回やテストが増えた後は、また60秒を超えうる

### レビュー（docs/notes/self-review.md、新しい文脈のサブエージェント）

1回目:

| 指摘 | 扱い |
|---|---|
| 要修正: node_runner.py で、出力が約64KBを超えると止まり続ける（今の最大は約16KB） | 直した（04da77fd7c。書き終わるまで同期で書く。検査を足した） |
| 要修正: node が死んだ後の `run_node` がすべて別の例外で落ちる | 直した（04da77fd7c。検査を足した） |
| 要修正: 部品の変数・`exitCode`・`uncaughtException`・`module.exports` が前の `node -e` と違う結果になりうる | 直した（04da77fd7c。検査を足した） |
| 提案: pip が落ちると node のログが出ない／標準エラーに前の1本の分が混ざる | 直した（04da77fd7c） |
| 提案: 決定の記録の置き換え | 入れた（4e13118b8d） |

2回目（04da77fd7c の差分だけ）: 要修正・提案ともなし

### マージ前の確かめ

- cloudflare の取り込み: 衝突なし（check-assets.yml は CHAT-1223-WKP-83 の `timeout-minutes: 20` の行が入った）
- 件数: Python は cloudflare 3,948 + test_node_runner.py の6件 = 3,954件（上の「3件」はレビューの前の数）。JS 441・Worker 488 は変わらない
- 差分は指示の範囲（scripts/tests/・run_tests_parallel.py・check-assets.yml・docs/notes・docs/decisions・docs/logs）の内

### マージ

- 検査の間に cloudflare が進んだため、取り込みと検査を2回やり直した（どちらも衝突なし）。98977c524e: https://github.com/retroeater/mj/actions/runs/51134307204 success 57秒（遅い側）。e2f3438386: https://github.com/retroeater/mj/actions/runs/51134644630 success **63秒（遅い側、課金2分）**
- その後に進んだ分はログ1本だけだったので、取り込んで push した。cloudflare へ `a72c328b32..424e9e9eb9`
- 直しがそろった後の8回: 42・45・46・49・56・57・57・63秒。60秒以内は7回（直す前は133回中16回）。遅い側の4回は 56・57・57・63秒
- 減る分の見込みの直し: 遅い側は 12/23 の49回のうち18回（37%）。その4回に1回が60秒を超えるとすると全体の約1割で、133回の課金は 250 → 約145分（1日 約33分、月 約 $6）。見込みで、実測ではない（遅い側は4回しか測っていない）
- 2026-12-23: 平野さんの回答は案A（このまま終える。CHAT-1223-GHF-04 で記録）。答える前の「判断が必要なこと」は次のとおりだった
    - 直した後の8回のうち7回は60秒以内、遅い側のランナーに当たった1回が63秒（課金2分）だった。残りをどうするか
      - 案A（推奨）: このまま終える。残る2分の回は約1割の見込みで、なくして減るのは 1日 約4分・月 約 $0.7
      - 案B: 子のプロセスを何度も起動するテスト（test_sync_all_logs・test_regenerate、各4秒前後）を、同じプロセスで呼ぶ形に作り替える。遅い側で数秒縮む見込み（減る分は案A の約4分が上限）。実際の起動のしかたを確かめる範囲が一部減る
      - 案C: `ubuntu-slim` へ替える。1回だけ測って 162秒 = 3分で、費用は `ubuntu-latest` の1分と同じ（2分の回だけ安くなる。減る分は案A の約4分が上限）。マージの待ちが約3倍になる

## 報告

- 状態: 完了
- ブランチ: work/1223-ghf-check
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-GHF-01.md
- 比較URL: https://github.com/retroeater/mj/compare/a72c328b32...424e9e9eb9
- 確認用URL: なし（ページの見た目・生成物を変えない作業）
- マージ: 済（424e9e9eb9）
- issue: #564（結果 https://github.com/retroeater/mj/issues/564#issuecomment-7962584738 ）
- 判断が必要なこと: なし（回答: 案A、2026-12-23）
- 未確認の項目:
  - 減る分は見込みで、マージ後のほかの指示の実行では確かめていない。テストが今の速さ（3日で約320件）で増えると、余裕はまた無くなる
  - CHAT-1220-WKP-75 の決定「node と git を使う Python のテストを軽くすること（b）はしない」のうち、node の分は今回の決定と手順2が新しいとみて直した（git の分は変えていない）
  - 仮置き: Python の件数は、node を使い回す部品の検査を6件足したので 3,948 → 3,954（前からあるテストの件数は同じ）／ほかの案: 検査を足さない／戻し方: test_node_runner.py を消す
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
