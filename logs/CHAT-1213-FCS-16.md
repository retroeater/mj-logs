# CHAT-1213-FCS-16

- 着手日時: 2026-12-13
- 対象issue: #376
- ブランチ: work/1213-fcs

## 指示

【Claude作成】Claude Code 向け指示：Ampai から第43期後期の第1〜3節の時点の表を後から取れるかを調べる（#376）
Chat-Ref: CHAT-1213-FCS-16
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-fcs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測で第43期後期は、取り込んだ第4節の時点しか選べない（CHAT-1211-FCS-09 のログ。計算した節は第4節だけ）。第1〜3節の時点の表を後から取り込めるかを判断するため、Ampai から第1〜3節の時点の表（その時点の累計・順位・昇級と降級の枠）を後から取れるかを調べる。調べるだけで、取り込み・コードの変更はしない。

### 決定（2026-12-13、平野さん）
- 期が終わって順位変動に第43期後期のデータが入れば、昇降級予測の第1〜3節の時点も埋まる（平野さんの認識）。そのため、Ampai から取れない場合は第1〜3節の取り込みはしない
- Ampai から第1〜3節の時点の表は取れないと平野さんは認識している。その確認をこの指示で行う

### 前提（チャット側。平野さんの決定ではない）
- 取り込みの仕組みは `scripts/import_houou_ampai.py`・`import-houou-ampai.yml`（docs/notes/github-actions.md の表の行）。Ampai の URL は Ampai のブックにあり、ログ・issue に URL を書かない（要確認）
- Ampai へ取りに行くのは平野さんの指示のときだけで1回ずつ（docs/decisions/houou.md の FCS の節）。この指示が平野さんの指示に当たる。取りに行くのは、調べに要る分だけ（期・前後・対象ごとに1回まで）にし、シートには書かない（`import-houou-ampai.yml` なら mode を dry にする）
- 見る点の案: (1) Ampai のページに節ごとの点（第1節・第2節…の列）があり、そこから第k節の時点の累計と順位を計算で出せるか (2) 枠（昇級・降級の人数）が節の時点で変わっていたかを Ampai から知れるか (3) 途中で抜けた選手の抜けた節が分かるか (4) Ampai に過去の節の時点の表を出す URL・切り替えがあるか。出せるとしても順位の同点の扱いなどで今の取り込みと合わない点があれば書く
- 平野さんの認識（順位変動に入れば埋まる）が、今のコード（`generate_houou_pages.py` の昇降級予測の生成で、進行中の期の取り込みと順位変動のデータのどちらを使うか）と合うかも、コードを読んで確かめる（関数名と行を添える）。合わなければ止まらずに報告に書く

## 手順
1. #376 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`scripts/import_houou_ampai.py` が Ampai のどの部分を読んでいるか（読む表・列）と、昇降級予測の生成が期の終わった後に順位変動のデータへ切り替わるかを、コードで確かめてログに書く
2. 前提の上限の範囲で Ampai を1回取りに行き（シートには書かない）、前提の (1)〜(4) を確かめる。取りに行った回数・方法（ワークフローの run など）・読めた列の見出しを `## 経過` に書く（選手名と点の値は書かない）
3. 結論を「取れる／取れない／一部取れる（何が足りないか）」で `## 報告` の「判断が必要なこと」に書き、#376 に結論を引用したコメントを書く

## 止まる条件
- #376 が Open でない、または他のセッションの着手中のコメントがある
- Ampai の URL が Ampai のブックに無い、または取りに行けない（取りに行けない理由をログに書いて止まる。別の手段で何度も取りに行かない）
- シートへ書き込む操作が要る形になった（書かずに止まる）
- 変わるのがログ（docs/logs/）のほかに及ぶ

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ログだけを cloudflare へ入れる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-FCS-16.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾が指示文の最後の行と一致
- 同じ Chat-Ref のコミット: なし（`git log --all --grep`）。`FCS` は続きの系列
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- #376: open。最新のコメントは CHAT-1212-FCS-13 の自分のもので、他のセッションの着手中のコメントは無い
- 作業ブランチ: `git fetch --prune` の後、`work/1213-fcs` はローカル・リモートとも無いので `git checkout -b work/1213-fcs origin/cloudflare`。ログを先に push（c35974f101）
- 着手中のコメント（7661578284）

### 手順1（コードで確かめたこと）

- `scripts/import_houou_ampai.py` が読むもの: Ampai のブック（`lib/ampai.py`、「Ampai」シートの タイトル戦・期・前後・リーグ・組・Ampai URL）から、期・前後・対象のリーグの URL を引き（`targets()`）、各リーグの成績のページを1回ずつ `requests.get` する（`main()` 160行）。ページからは `lib/houou_live.py` の `parse_members()`（43行〜）で、行ごとの `Member_rank__*`（順位）・`Member_name__*`（名前）・`Member_scoreValue__*`（合計ポイント）・`Member_gameCount__*`（試合数）と、帯の印 `RankingBorder_title__*`（「昇級」「決定戦」「降級」）だけを読む。節ごとの点は読まない（ページに無い。下の手順2）。消化した節は入力で受け、試合数（1節4試合）と突き合わせるだけ（`round_problems()`）
- 期が終わった後の切り替え: 平野さんの認識（順位変動に第43期後期が入れば第1〜3節の時点も埋まる）は今のコードと合う
  - `generate_houou_pages.py` の `load_live()`（1404行）は `houou_live.build_units(rows, set(periods), …)` を呼ぶ。`periods` は順位変動の元の「鳳凰」シートの期（`race_page.load_periods`、1289行）
  - `lib/houou_live.py` の `build_units()`（142行）は、順位変動にある期のキーの取り込みの行を飛ばす（153行 `if key in finished: continue`）。順位変動に `43-2` が入れば、進行中の期の表（asof 付き）は作られない
  - `forecast_index()`（1418行）は進行中の期に無いキーを過去の期として並べ、`forecast_prob_files()`（1527行）は `final_by_result(site.periods)` と `site.live` を合わせて確率を計算する。過去の期の表は asof が無いので、`scripts/houou_forecast_calc.js` の `calcRounds()`（183行）が第1節から最後の前の節（半期は第1〜4節）までを計算し、`assets/houou_forecast.js` の `roundsOf()`（104行）は第1〜5節を選べる
  - 計算の上限（`FORECAST_CI_UNITS = 100`）に対し、第43期後期の表は17（今の `houou/forecast/prob/43-2.json`）で収まる
  - 注意: (a) 切り替わるのは、順位変動の「鳳凰」シートに `43-2` の行が入り、houou/ を作り直したとき。期の途中で一部の節だけを入れても、その時点で取り込みの表は使われなくなる。(b) A1・A2（通期、キー `43-0`）は第43期の通期の行が入ったときに切り替わる

### 手順2（Ampai を1回取りに行った）

- 取りに行った回数: 1回、1ページ（第43期後期・B 以下・C2 だけ）。方法: `import-houou-ampai.yml` を work/1213-fcs で手動実行（run 49037611503、入力 `43 後 B 4`・only `C2`・mode `dry`。書き込みの鍵の認証の段は dry では動かない。シートには書いていない）。結果 success
  - 出力: 「C2: 48名 / 帯の印 ['昇級', '降級'] / 昇級 8名・降級 12名」「登録名に無い名前: 0名」「書いていません(--apply なし)。書くなら 48行」。試合数は 16試合が45名・12試合が3名（ページは第4節の時点のまま）
  - 今の取り込みは読み取った値だけを出し、HTML を出さない（取り出せないときだけ先頭を出す）。ページの構造は、CHAT-1210-FCS-01 の run 48492939768（2026-12-10、同じ C2 のページ、HTTP 200・83,507字）のログに残っている HTML の全文で確かめた（GitHub からログを取り寄せただけで、Ampai へは取りに行っていない）
- ページの構造（読めた部品・見出し。選手名と点は書かない）:
  - ページの上部のタブは「成績」（`/public/leagues/<id>/members`）と「卓一覧」（`/public/leagues/<id>/rooms`）の2つだけ（`PublicFrame_item__*`）。題は「第43期後期鳳凰戦C2リーグ」
  - 行ごとの部品: `Member_rank__*`・`Member_name__*`・`Member_role__*`（所属・期の文字）・`Member_scoreValue__*`・`Member_gameCount__*`・`MemberAvatar_*`。帯は `RankingBorder_title__*` が2つ（昇級・降級）
  - `__NEXT_DATA__` の JSON: 選手ごとに `id`・`name`・`iconUrl`・`userId`・`totalScore`（null）・`gameCount`・`labelTitle`・`labelColor`・`priority`・`manualOrder` など。リーグの設定（`initPoint`・`oka`・`uma` など）・`membersCount`・`roomsCount`・`latestRoom`（題の例「第4節1卓」と開始日時）。節ごとの点・過去の順位・枠の履歴の項目は無い
  - 節を選ぶ切り替え・クエリ・リンクは無い（ページ内のリンクは成績・卓一覧と静的ファイルだけ）
- 前提の (1)〜(4):
  - (1) 節ごとの点の列: 成績のページには無い（今の合計ポイントと試合数だけ）。第k節の時点の累計・順位は成績のページからは出せない。「卓一覧」（第k節n卓の単位）に卓ごとの点が出ていれば足し合わせて出せる見込みはあるが、卓一覧のページは読んでいない（今の取り込みは成績のページしか取りに行かず、読むにはコードを変えるか別の手段で取りに行くことになる。指示の範囲外なので確かめていない）
  - (2) 枠の時点ごとの変化: 帯の印は今の位置だけ。過去の節の時点の枠は Ampai から知れない
  - (3) 途中で抜けた選手: Ampai は抜けた選手を表から外す（CHAT-1210-FCS-03 の決定）。成績のページからは抜けた選手も抜けた節も分からない（前の取り込みとの比べでしか分からない）
  - (4) 過去の節の時点の表を出す URL・切り替え: 無い
  - 同点の扱い: 成績のページの順位は1〜人数で重ならない（期首順位で上下を付ける、仮置き4）。卓一覧から組み立てると同点の順位はこちらで決めることになり、Ampai の順位と合わないことがある
- `docs/decisions/houou.md` に FCS-16 の節を足した（CLAUDE.md「作業ログ」の決まり。止まる条件の「ログのほかに及ぶ」との食い違いは `## 報告` に書いた）

### 手順3（#376）

- 結論を引用したコメント（7661623016）。URL は書いていない

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 結論: **取れない**（成績のページから）。今の取り込みが読む Ampai の成績のページには、その時点の合計ポイント・試合数・順位と今の帯しか無く、節ごとの点の列・過去の節の時点の表の切り替え・枠の履歴・途中で抜けた選手の節はどれも無い（`## 経過`「手順2」の (1)〜(4)）。決定のとおり、第1〜3節の取り込みはしない形になる
  - 補足（未確認）: ページのタブの「卓一覧」（第k節n卓）に卓ごとの点が出ていれば、累計と順位だけは足し合わせて組み立てられる見込みがある。その時点の枠と途中で抜けた選手は分からず、同点の順位もこちらで決めることになる。確かめるなら、卓一覧のページを読む指示（コードを変えるか、1回取りに行く手段を決める）が要る
  - 平野さんの認識（順位変動に第43期後期が入れば第1〜3節も埋まる）は今のコードと合う（`lib/houou_live.py` `build_units()` 153行、`generate_houou_pages.py` `load_live()` 1404行・`forecast_prob_files()` 1527行、`scripts/houou_forecast_calc.js` `calcRounds()` 183行）。切り替わるのは順位変動の「鳳凰」シートに `43-2` の行が入って作り直したときで、期の途中で一部の節だけを入れてもその時点で取り込みの表は使われなくなる。A1・A2 は通期（`43-0`）の行が入ったとき
  - 指示文とガイド文の食い違い: 止まる条件「変わるのがログ（docs/logs/）のほかに及ぶ」と、CLAUDE.md「作業ログ」の「指示の完了時に決定節を `docs/decisions/<分野>.md` に足す」。CLAUDE.md の側に従い、`docs/decisions/houou.md` に FCS-16 の節を足した（ドキュメントのみ。コード・データは変えていない）

## 報告

- 状態: 完了
- 確認用URL: なし（ログと決定だけ）
- マージ: ログと決定だけを cloudflare へ入れる（下の追いの push）
- issue: #376（open のまま。本文・状態・ラベルは変えていない。コメント 7661578284〈着手中〉・7661623016〈結論〉）
- 判断が必要なこと: なし
- 未確認の項目: 卓一覧のページの中身（卓ごとの点が公開されているか）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
