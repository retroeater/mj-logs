# CHAT-1214-SUG-09

- 着手日時: 2026-12-14
- 対象issue: #752
- ブランチ: work/1214-sug
- 着手時HEAD: dc829a1285

## 指示

【Claude作成】Claude Code 向け指示：SUG-08 の続き。saikyo/vs の「戻る」で「変更」の途中のまま残る件を直し、全ページを再生成して確かめてから cloudflare へマージし、#752 を閉じる（段4の仕上げ）
Chat-Ref: CHAT-1214-SUG-09
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1214-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1214-sug を続けて使う（CHAT-1214-SUG-08 の成果物を直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1214-SUG-08（saikyo/vs の部品への移行、log/・calendar/ の消すボタンの手当、写さない検査の許可リストを空にする）の判断待ちに答え、残りの直しを足して cloudflare へマージし、候補の部品を1つにまとめる issue #752 を閉じる。

### 決定（2026-12-14、平野さん）
- SUG-08 のプレビューを iPhone の Safari で、SUG-08 の `## 報告` の操作①〜⑦（saikyo/vs/・log/・calendar/）で確かめ、問題なし（18:47）
- この指示のマージは条件つきで承認済み（18:47）。条件は下の「止まる条件」のとおり（テストがすべて通る・全ページの再生成の差分が見込みの範囲・打つたびの重さが SUG-08 と同じ水準・直しのレビューに要修正が無い）。1つでも外れたらマージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断（SUG-08 の「判断が必要なこと」への答え）:
  - レビューの提案 (a)（「戻る」で戻ったとき、カードが「変更」の途中〈検索欄〉のまま残る）は直す。部品の pageshow（persisted のとき）で、「変更」の途中なら元の選手に戻す。saikyo.md「2026-10-23（CHAT-1023-HTH-09）」の「変更は欄の外へ移ると元に戻る」に合う形として扱う。検査を1本足す
  - レビューの提案 (b)（値の入った欄に戻っても候補を出さない）は直さない。ほかのページと同じ形（部品は空欄のときだけ focus で描く）
  - 移して変わった動き（2件以上で選ばずに Enter を押しても先頭を選ばない・Tab は候補へ移らない・候補を長押しで新しいタブに開けない）はそのままでよい（平野さんが iPhone で確かめた形）
- 重さの「同じ水準」の判定: SUG-03 と同じ測り方（同じ手元のサーバで、origin/cloudflare の worktree とこのブランチを交互に8回。saikyo/vs/「佐」「さとう」）で、部品と saikyo.js のスクリプトの時間の中央値が移す前より 5ms を超えて増えない、かつフレームの最大の中央値が移す前より 15% を超えて増えないこと
- 全ページの再生成の差分の見込み: saikyo/vs のページの `<script>` の行と、書籍の節（「書籍」シートを平野さんが 2026-12-14 に元に戻したので、トップと pro/ の個別ページで書籍の節が戻る見込み。SUG-07・SUG-08 の報告のとおり）。それ以外のページ・行に差が出たら見込みの外（再生成の時点のシートの変更による差は、ページ名と行数を書いて見込みの内とする）
- 未マージの作業ブランチ（2026-12-14 夕方、チャット側が mj-logs から見たもの。要確認）: work/1214-srv（CHAT-1214-SRV-57、style.css の saikyo/ の系統の整理。SUG-08 の `.mj-saikyo-n-suggest-item` の4規則を知ったうえで進めている）、work/1213-top（TOP-86〜、style.css）。style.css で衝突したときは、止まる条件の解き方に従う。SUG-08 で足した saikyo/vs の候補の規則が消える形の解き方は選ばない

## 手順
1. 着手前の確かめ（食い違いはログに書いて進め、止まるのは「止まる条件」に当たったときだけ）:
   - CHAT-1214-SUG-08 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1214-SUG-09` を足す
   - #752 の状態とコメントを確かめ、着手中のコメントを書く
   - `git branch -r --no-merged origin/cloudflare` の各ブランチと cloudflare の差に、assets/suggest.js・saikyo.js・log.js・calendar.js・style.css・scripts/tests/ が入っているかを表にする（前提の2本の扱いを含む）
2. 直す:
   - 前提の (a) の直しと検査。検査は、直しを外すと落ちることを確かめる
   - 新しい文脈のサブエージェントに、この指示の差分（SUG-08 の後の新しい差分）をレビューさせる（docs/notes/self-review.md。往復は「収束」の上限まで。生成物・画面・データを変えない要修正は直して上限内で再レビューし、変えるものと上限超えは直さずに止まる）
3. 確かめてマージする:
   - origin/cloudflare を取り込む（衝突は止まる条件のとおり）
   - テスト: `node --test scripts/tests/js/*.test.js` と `python3 -m unittest discover -s scripts/tests` がすべて通る。写さない検査の許可リストが空のまま通ること
   - ヘッドレス Chromium（390×844・hasTouch）で、saikyo/vs/ の「変更」を押して候補を出したまま別のページへ移り、「戻る」（bfcache をまねる。SRV-42 の `## 経過` の方法）でカードが元の選手に戻ることを確かめる。SUG-08 で確かめた操作（saikyo/vs/・log/・calendar/）を回し直し、SUG-08 と同じ結果になること
   - 重さ: 前提の「同じ水準」の測り方で測り、表にする
   - 作業ブランチで regenerate-page.yml を all で1回手動実行し（docs/notes/github-actions.md「ワークフローを手動実行するとき」）、差分が前提の見込みの範囲か確かめる。書籍の節が戻ったかを書く（戻っていなくても止まらない。run と時刻を書く）
   - docs/decisions に、この指示の「決定」と前提のチャット側の判断を足す
   - 止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする。マージ後に本番で saikyo/vs/ の候補の行の id が `mj_suggest_` の形になっていること、トップと pro/ の個別ページ（書籍のある選手を1人）で書籍の節が出ていることを確かめる
   - #752 に、4つの段のまとめ（各段の Chat-Ref とマージの SHA・部品に移したページ・消えた差〈SRV-32 の (b)13・24〜33〉・残したもの〈写真の srcset の関数のまとめは別の指示で扱う〉）をコメントして閉じる

## 止まる条件
- #752 が閉じている、または他のセッションの着手中のコメントがある
- 未マージの work/ ブランチが assets/suggest.js・saikyo.js の vs の部分・log.js と calendar.js の欄の部分を変えている（style.css だけなら止まらずログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- テストが1つでも落ちる
- 重さが前提の「同じ水準」を超えた（ページ・文字・値を書いて止まる）
- 全ページの再生成の差分が前提の見込みの外に出た
- 直しのレビューの要修正が生成物・画面・データを変える、または往復の上限を超えた
- 変える範囲が、assets/suggest.js（pageshow の直しだけ）・saikyo.js（vs の「変更」を元に戻す部分だけ）・scripts/tests/・取り込みの衝突を解いた箇所・再生成されたページ・docs/notes の当たる文書・docs/decisions・docs/logs の外に出た
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。重さの表は全件で書く
- #752 は、マージと本番の確かめが済んだら、手順3 のまとめをコメントして閉じる（止まったときは閉じず、状態のコメントだけ書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1214-SUG-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 指示欄の末尾

指示欄の最後の行は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。

### 1. 着手前の確かめ

- 同じ Chat-Ref のコミット: `git log --all --grep CHAT-1214-SUG-09` は0件。work/1214-sug はリモートにあり、HEAD は dc829a1285（SUG-08 の報告）で origin と一致。`merge-base --is-ancestor origin/cloudflare HEAD` は偽（下の 3 で merge で取り込んだ）
- CHAT-1214-SUG-08 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1214-SUG-09」にした（0bbc28bc83）
- #752: open。最後のコメントは SUG-08 の状態のコメント（7684366867、このセッション）。他セッションの着手中は無い。着手中のコメントを書いた（7695029887）
- 未マージのブランチ（`git branch -r --no-merged origin/cloudflare`、cloudflare との差のうち対象のファイル）:

| ブランチ | 最後のコミット | 対象のファイルの差 | 扱い |
|---|---|---|---|
| work/1103-ryo5 | 2026-11-03 | scripts/tests/test_survey_ryoei_photos.py | 対象の箇所と重ならない |
| work/1115-rsc-autowrite | 2026-12-01 | scripts/tests/test_research_candidates.py | 同上 |
| work/1130-prp-pre | 2026-11-30 | なし | — |
| work/1204-prp-nenpyo | 2026-12-04 | scripts/tests/test_pro_pages.py・style.css | style.css だけ（止まらない） |
| work/1209-aic-fail | 2026-12-09 | なし | — |
| work/1212-fcs-pub | 2026-12-12 | scripts/tests/test_houou_forecast.py・test_houou_pages.py | 重ならない |
| work/1214-rsc-o | 2026-12-14 | scripts/tests/test_research_candidates.py | 重ならない |
| work/1214-rsc-prof | 2026-12-14 | scripts/tests/test_research_candidates.py | 重ならない |
| work/1214-srv | 2026-12-14 | style.css（style.min.css を含め6ファイル） | 前提の1本。style.css だけ（止まらない）。差に `mj-saikyo-n-suggest-item` は出てこない（`grep -c` で0） |
| work/1214-sug | 2026-12-14 | （このブランチ） | — |

  前提のもう1本 work/1213-top（と work/1213-top2）は `--merged origin/cloudflare` に入っており、未マージではない（前提と違う。止まる条件には当たらない）。
  assets/suggest.js・saikyo.js の vs の部分・log.js・calendar.js を変えている未マージのブランチは無い。

### 2. 直す（レビューの提案 (a)）

- assets/saikyo.js の対戦成績の bind に `restore` を足した（ba37f99a8e）。部品の pageshow（persisted）が WebKit が欄を空にした後（setTimeout 0）に呼ぶ。「変更」の途中で欄にフォーカスがあれば blur し、`restoreCard(side, false)` で元の選手のカードに戻し、null を返す（欄の値は戻さない）。部品は close → render するが、欄にフォーカスが無いので候補は出さない。assets/suggest.js は変えていない（既存の `restore` の口で足りた）
- 検査: scripts/tests/js/suggest_pages.test.js に「saikyo/vs: 「変更」の途中で離れて「戻る」(bfcache)で戻ると、元の選手のカードに戻し候補を出さない」を足した。直しを外した saikyo.js では `not ok 22`（pass 24・fail 1）、戻すと pass 25・fail 0
- 自己レビュー（新しい文脈のサブエージェント、1回目。対象は dc829a1285..ba37f99a8e の assets/・scripts/）: 要修正0件、提案1件

| 指摘 | 扱い |
|---|---|
| 提案: 足した検査は左だけに選手がいる形なので、「候補を出さない」（左の一覧が hidden）は直しが無くても真になる。直しの肝を見ているのは `activeElement` の1点。両側に選手がいる形で始めれば一覧の確かめも直しを外すと落ちる（ただし VS_DATA に t・m を足す手当が要る） | 見送り（直しを外すと `activeElement` の確かめで落ちることは確かめた。self-review.md「収束」のとおり、書き方の提案は #752 のコメントに移す） |

  レビューの確かめ（要点）: 左右の restore は自分の欄だけを見る。「変更」の途中でない側は blur も restoreCard もしない（移す前と同じく close → render）。blur が起こす focusout の restoreCard と restore 本体の restoreCard は二重でも冪等。往復は1回で収まった。

### 3. 取り込み・確かめ

- origin/cloudflare（144 コミット）を merge で取り込んだ（2ff0926a9a）。衝突は docs/decisions/site-review.md の末尾への追記どうしだけ（HEAD の SUG-08 の節と cloudflare の ITJ-01〜05・RSC-61〜63・SRV-56 の節）。branch-operations.md の決まりどおり両方の節を残し、cloudflare の節（ITJ-01、RSC-61、RSC-62、RSC-63、ITJ-02、SRV-56、ITJ-03、ITJ-04、ITJ-05）の後に SUG-08 を置いた。解いた後の該当箇所:

  ```
  ## 2026-12-14（CHAT-1214-ITJ-05）
  ...
  - 作業中の回答: なし

  ## 2026-12-14（CHAT-1214-SUG-08）
  ...
  - 状態: 判断待ち（プレビューで止まった。iPhone での確かめ）
  - 作業中の回答: なし
  ```

  衝突の印は0（`grep -c '^<<<<<<<\|^>>>>>>>\|^======='` が 0、`git diff --check` は出力なし）。assets/saikyo.js・style.css・style.min.css・scripts/generate_saikyo_pages.py・scripts/tests/test_saikyo_vs.py は自動で混ざった（cloudflare 側の saikyo.js の差は playerKey の照合〈#415〉で、vs の候補の部分と重ならない）。`python3 scripts/build_style_min.py` で style.min.css を書き直して差0、`.mj-saikyo-n-suggest-item` の規則は style.css・style.min.css とも4つ残っている
- テスト（取り込み後）: `node --test scripts/tests/js/*.test.js` は tests 189・pass 189・fail 0。`python3 -m unittest discover -s scripts/tests` は Ran 3335 tests・OK（skipped=1）。写さない検査は SUG-08 で許可リストの仕組みごと無くしたまま（test_suggest_component.py の `test_only_component_writes_options` が suggest.js だけを許す）
- 操作の表（ヘッドレス Chromium、390×844・hasTouch・isMobile、作業ツリーを 127.0.0.1 で配り外のホストは止める。SUG-08 の表に「戻る」の2行を足した。取り込み後の木で回した）:

| ページ | 操作 | 結果 | 見たもの |
|---|---|---|---|
| saikyo/vs/ | ひらがな「なつめ」 | OK | 0件 |
| saikyo/vs/ | ひらがな「かつまた」 | OK | 1件 |
| saikyo/vs/ | ひらがな「さとう」 | OK | 4件(上限8)・行の id mj_suggest_1_0 |
| saikyo/vs/ | 変換中の Enter | OK | 移らず候補は出たまま |
| saikyo/vs/ | 変換中の Esc | OK | 候補も欄の語もそのまま |
| saikyo/vs/ | Tab | OK | 候補を閉じて次へ(saikyo_vs_left_clear) |
| saikyo/vs/ | 候補を出したまま消すボタン(page.tap) | OK | 欄は空・フォーカスは欄のまま・候補は閉じる |
| saikyo/vs/ | ↑↓ と Enter | OK | 1件目を選び ?name= へ移って読み直す |
| saikyo/vs/ | 選ばずに Enter(2件以上) | OK | 移らない |
| saikyo/vs/ | 1件の Enter | OK | 候補1件 → 選ぶ |
| saikyo/vs/ | 右の欄に触れる | OK | 同卓者 8件・右端 2回 |
| saikyo/vs/ | 指で候補の行を押す(page.tap) | OK | ?name=A,B へ移り勝敗を出す |
| saikyo/vs/ | 「戻る」 | OK | 1人目のページ・候補は閉じたまま |
| saikyo/vs/ | Esc の2段(「変更」の途中) | OK | 1回目: 候補だけ閉じる / 2回目: 元の選手に戻る |
| saikyo/vs/ | 「変更」で候補を出して欄の外(題名)を押す | OK | 候補を閉じて元の選手に戻る |
| saikyo/vs/ | 「変更」で候補を出したまま離れて「戻る」(bfcache をまねる) | OK | 元の選手のカードに戻り候補は閉じる(フォーカス body) |
| saikyo/vs/ | 実際に別のページ(log/)へ移り「戻る」 | OK | Chromium の bfcache は効かず読み直し・元の選手のカード・候補は閉じる |
| saikyo/vs/ | 「変更」で候補の行を指で(page.tap) | OK | 選び直して ?name= へ移る |
| log/ | 欄に打ってから消すボタンを指で(page.tap) | OK | 欄は空・フォーカスは欄のまま(log_search) |
| calendar/ | 欄に打ってから消すボタンを指で(page.tap) | OK | 欄は空・フォーカスは欄のまま(cal_players_q) |

  JS のエラー: なし。SUG-08 の18件は SUG-08 と同じ結果（件数 0・1・4・8 も同じ）。
  bfcache のまね方は SRV-42 の `## 経過` のとおり（「変更」を押して「さとう」と打つ → pagehide → 欄を空にする処理を setTimeout 0 で予約 → pageshow（persisted））。直す前（dc829a1285 を別の worktree で配った）では同じ行が NG（カードは検索欄のまま、フォーカスも欄）で、続く操作が例外になった。

- 重さ（同じ手元のサーバで、前 = origin/cloudflare の worktree、後 = 取り込み後の作業ツリー。saikyo/vs/ を交互に8回。打った後の 50ms 超のフレームの最大〈max〉とその窓のスクリプトの時間〈LoAF の script〉、CDP の ScriptDuration の増分〈sd、部品と saikyo.js を含むページ全体のスクリプトの時間〉。単位 ms。写真は読む）:

| 回 | 文字 | 前 max | 前 script | 前 sd | 後 max | 後 script | 後 sd | 件数 前/後 |
|---|---|---|---|---|---|---|---|---|
| 1 | 佐 | 0 | 0 | 8.2 | 0 | 0 | 5.3 | 8/8 |
| 2 | 佐 | 0 | 0 | 10.8 | 0 | 0 | 1.6 | 8/8 |
| 3 | 佐 | 0 | 0 | 6.8 | 0 | 0 | 2.9 | 8/8 |
| 4 | 佐 | 64 | 25 | 27.9 | 0 | 0 | 3.3 | 8/8 |
| 5 | 佐 | 0 | 0 | 13.4 | 0 | 0 | 4.2 | 8/8 |
| 6 | 佐 | 0 | 0 | 12.8 | 0 | 0 | 4.1 | 8/8 |
| 7 | 佐 | 0 | 0 | 8.9 | 0 | 0 | 3.3 | 8/8 |
| 8 | 佐 | 0 | 0 | 8.0 | 0 | 0 | 3.8 | 8/8 |
| 1 | さとう | 0 | 0 | 10.6 | 0 | 0 | 3.6 | 4/4 |
| 2 | さとう | 0 | 0 | 8.2 | 0 | 0 | 3.8 | 4/4 |
| 3 | さとう | 0 | 0 | 5.4 | 0 | 0 | 3.4 | 4/4 |
| 4 | さとう | 0 | 0 | 12.3 | 0 | 0 | 3.7 | 4/4 |
| 5 | さとう | 0 | 0 | 16.0 | 0 | 0 | 2.9 | 4/4 |
| 6 | さとう | 0 | 0 | 5.8 | 0 | 0 | 3.5 | 4/4 |
| 7 | さとう | 0 | 0 | 8.0 | 0 | 0 | 4.3 | 4/4 |
| 8 | さとう | 0 | 0 | 6.7 | 0 | 0 | 3.5 | 4/4 |

  中央値: 佐 max 0→0・sd 9.9→3.6、さとう max 0→0・sd 8.1→3.5。スクリプトは +5ms を超えて増えず、フレームの最大も増えない（同じ水準の内）。手元のサーバと worktree は片付けた。

- 全ページの再生成: regenerate-page.yml を work/1214-sug で all・dry_run なしで手動実行（run 49263713025、2026-12-14T10:19:37Z に起動、10:27 ごろ success）。コミット fa1f24b5d8 の差は4ファイル・6行:
  - rh_results_detail.html 3行: 共演者の名前の字体（北条 → 北條 が2行、高橋 → 髙橋 が1行）。シートの変更による差として見込みの内
  - workers/ask/data.json 1行（JSON の1行）: players のキーが「髙橋健次」から「高橋健次」へ（名前の字体。シートの変更による差として見込みの内）
  - sitemap-pages.xml 1行（rh_results_detail.html の lastmod）、sitemap-saikyo.xml 1行（saikyo/vs/ の lastmod。SUG-08 で手で入れた `<script>` の行のコミットから導いた日付）
  - saikyo/vs のページの `<script>` の行: 差なし（SUG-08 で手で入れた行と生成が一致）
  - 書籍の節: 差なし。取り込んだ cloudflare にすでに戻っていた（トップの `id="top_books"` は 4835d871a2〈2026-12-14T01:59:17Z の再生成〉、pro/ の個別ページは d2e298da48〈01:19:55Z〉。作業ツリーで index.html に「書籍」4か所、`pro/*/index.html` で「書籍」を含むのは37件）
  - 見込みの外の差は無い
- 再生成のコミットを取り込んだ後のテスト: node は pass 189・fail 0、python は OK（skipped=1）
- docs/notes: saikyo-page-design.md「対戦成績」の1段目と static-generation.md「候補の部品」の saikyo/vs/ の行に、「戻る」で「変更」の途中なら元の選手のカードに戻すこと（`restore`）を足した
- docs/decisions/site-review.md に SUG-09 の節を足した

### 4. マージと本番の確かめ

- check-assets.yml を work/1214-sug で手動実行（run 49265470549、head 88252c8846）: success
- push 直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` は真。`git push origin work/1214-sug:cloudflare` の出力: `0a4de745e8..88252c8846  work/1214-sug -> cloudflare`
- 88252c8846 の check-runs: Workers Builds: mj・mj-ask とも success。push で起きた regenerate-page.yml（run 49266033357）は success で、新しいコミットは無かった（10:35:50Z に確かめた）
- 本番（UA に mj-internal）:
  - https://ryoei.pro/assets/saikyo.js に今回の restore のコメントの行が出た（10:34:25Z）
  - ヘッドレス Chromium（390×844・hasTouch）で https://ryoei.pro/saikyo/vs/ の左の欄に「さとう」: 候補4件、id は `mj_suggest_1_0`〜`mj_suggest_1_3`（`mj_suggest_` の形）。JS のエラーなし
  - 書籍の節: https://ryoei.pro/ は「書籍」の見出し1・本の行（`class="mj-pro-book"`）156、https://ryoei.pro/pro/aki.nikaido.15/ は見出し1・本の行7
  - check-runs の success と上の取得は、本番の配信の確かめで、ブラウザでの見え方（iPhone の Safari）は含まない
- #752: 4つの段のまとめと、自己レビューの提案（足した検査の確かめ方）をコメントし（7695734081）、「状況: 待ち」のラベルを外して閉じた（2026-12-14T10:36:29Z）

## 報告

- 状態: 完了
- ブランチ: work/1214-sug
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1214-SUG-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1214-sug
- 確認用URL: なし（マージ済みのため本番で確かめた。saikyo/vs/ の候補の行の id が `mj_suggest_` の形、トップと pro/ の個別ページの書籍の節）
- マージ: 済（88252c8846。0a4de745e8..88252c8846）
- issue: #752（4つの段のまとめをコメントして閉じた。自己レビューの提案1件もコメントに移した）
- 判断が必要なこと: なし
- 未確認の項目: iPhone の Safari での「変更」の途中の「戻る」（bfcache）。ヘッドレスでは bfcache の戻りをまねて確かめた（Chromium では実際の bfcache は効かず読み直しになった）。平野さんが saikyo/vs/ を `?name=` で開き、「変更」を押して打ち、候補の行から別のページへ移って「戻る」で、元の選手のカードに戻り候補が出ていないことを見れば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 88252c88）: https://github.com/retroeater/mj-logs/tree/main/guide/88252c88

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/88252c88/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/db5848b7.md
