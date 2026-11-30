# CHAT-1130-PRP-25

- 着手日時: 2026-11-30
- 対象issue: #641・#644
- ブランチ: work/1130-prp-pre
- 着手時HEAD: 8ef3ae52c

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦・女流桜花・WRC リーグ・WRC-R の個人成績の名前の面を、最強戦と同じ形（写真はリンクなし、SNS のアイコン）にそろえ、プレビューで止まる
Chat-Ref: CHAT-1130-PRP-25
マージ: 判断待ちで止まる（平野さんがプレビューを見てから、別の指示でマージする。公開の前に入れる変更を同じブランチに重ねてから、まとめて確認する）
貼る時機: CHAT-1130-PRP-23 の完了または判断待ちの後（0章で確かめる。同じブランチを続けて使うため。PRP-23 と同じセッションでも、新しいセッションでもよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1130-prp-pre を続けて使う（公開の前に入れる変更を1つのプレビューでまとめて確かめるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-23 のログの `## 報告` を読み、状態が完了か判断待ちで、PRP-23 の変更が origin/work/1130-prp-pre にあることを確かめる（無ければ何もせず止まる）。PRP-23 のログの状態の末尾に ` / 続き: CHAT-1130-PRP-25` を足して push する。

## 目的
個人成績のページの名前の面（選手の名前と写真が出る部分）の形が、最強戦とほかの4大会で分かれている（CHAT-1130-PRP-21 のレビューの表の S6）。pro/ の公開の後は「写真＝連盟プロの個別ページ、アイコン＝SNS」の役割で全部をそろえたいので、先に4大会を最強戦と同じ形にする。この指示では pro/ へのリンクは足さない（それは公開のブランチ work/1101-prp-pub にある）。

### 決定（2026-11-30、平野さん）
- S6: 鳳凰戦・女流桜花・WRC リーグ・WRC-R の個人成績の名前の面を、最強戦と同じ形にする。写真の X へのリンクを外し、X・note・YouTube の SNS のアイコンを出す
- 公開中の4大会のページの見た目が変わるので、プレビューで止めて、平野さんが見てからマージする
- 進め方: 公開の前に入れられる変更をまずすべて入れてプレビューで確認し、問題が無ければ本番に反映する

### 前提（チャット側。平野さんの決定ではない）
- 今の形（PRP-21 の表の S6 の行。要確認）: 4大会は `assets/league.js` の `renderPlayer()`（cloudflare の 639〜655行目あたり）で写真が `https://x.com/` へのリンク、アイコンなし。最強戦は `assets/saikyo.js` の `snsIcons()`（957行目あたり）・`renderPlayer()`（977行目あたり）で、写真はリンクなし、アイコンは pro/ と同じ `scripts/lib/sns_icons.py` の形
- SNS の ID は、最強戦と同じ読み方（「プロ」シートと SNS ブック〈`sns.fetch_pros()`〉）で4大会の生成（`scripts/generate_houou_pages.py` の `result_files()`、4大会共通）に通す。新しい読み取りの経路・名前の表は作らない（CLAUDE.md「コード規約」）
- アイコンの見た目・並び・読み上げ・在籍者でない人の扱い（ID が無ければアイコンを出さない など）は、最強戦の今の形にそろえる。最強戦の側のファイル（`assets/saikyo.js`・`scripts/generate_saikyo_pages.py`）は変えない。共通の部品に出す必要があるなら、出さずに報告する
- 変えるのは個人成績の名前の面だけ。順位変動・成績・ランキングなど、ほかの面の写真やリンクは変えない
- 公開のブランチ work/1101-prp-pub は同じ `renderPlayer()` に「slug があれば写真を /pro/ へ、無ければ X へ」を足している（PRP-19）。この指示の後、取り込み直しの指示で「slug があれば /pro/ へ、無ければリンクなし＋アイコン」に通し直す。その取り込みが楽になる形（写真のリンクの有無を1か所で決める）にしておく
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

## 手順
1. 最強戦の今の形（アイコンの HTML・CSS・データの持ち方）を読んで表にし、4大会の名前の面を同じ形にする。検査を足す（X・note・YouTube の ID がある人・一部だけの人・無い人・在籍者でない人。写真にリンクが無いこと。足した検査は修正前のコードで失敗することを確かめる）
2. `regenerate-page.yml` で4大会のページを作業ブランチに作り直す（`check` で止まらないこと）
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests`）。生成物の差分を種類ごとに数えた表（見込み: 4大会の個人成績のデータとページ。最強戦・pro/・live/・title/ は 0）。プレビュー（付かなければローカル）で、4大会それぞれの個人成績を1人以上（SNS が3つある人・無い人）と、最強戦の個人成績を並べて、360px と広い幅・ライトとダークで見る。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」を docs/decisions/houou.md に足す（pros.md から参照する）。#644 にコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 0章の確かめで、PRP-23 の変更が作業ブランチに無い
- 生成物の差分が4大会の個人成績のほかに出た（毎朝の生成などで動いた差分として分けられるものは除き、分けたものを書く。PRP-23 の pro/ の差分はそのまま残る）
- 最強戦の個人成績の見た目・データが変わる
- テストが1つでも落ちる、または `regenerate-page.yml` の `check` で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチ（work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- この指示では `cloudflare` へマージしない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、平野さんがプレビューで見るページと見どころを表で書く
- マージは冒頭の「マージ:」の行のとおり（しない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無い。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。#641・#644 は open
- CHAT-1130-PRP-23 のログの `## 報告` の状態は「判断待ち」。PRP-23 の変更（fbf408295・94757aadf・13bb6dd02・c7c0e8e4d）は origin/work/1130-prp-pre にある。PRP-23 のログの状態に「 / 続き: CHAT-1130-PRP-25」を足して push（15e1014f1）
- 作業ブランチ: ローカルの work/1130-prp-pre は origin/work/1130-prp-pre と同じ（8ef3ae52c）。`git checkout work/1130-prp-pre` → `git merge --ff-only origin/work/1130-prp-pre`（変化なし）。ログを先に push（985756588）
- `git merge-base --is-ancestor origin/cloudflare HEAD` が偽だったので `git merge origin/cloudflare` で取り込んだ（a93ca397c）。衝突は `docs/decisions/pros.md` の末尾の追記どうし1か所だけで、両方を残して解いた。解いた後の該当箇所:

```
## 2026-11-30（CHAT-1130-PRP-23）
（PRP-23 の決定の8行）

## 2026-11-30（CHAT-1130-PRP-24）

- S8 は、まず Code に実行の記録で事実を確かめさせ、…（PRP-24 の1行）
```

- 0章ゲート: 触るファイル（`assets/league.js`・`scripts/generate_houou_pages.py`・`scripts/lib/results.py`・テスト・`docs/notes/houou-top.md`）を変えている未マージの work/（work/1101-prp-pub・work/1130-prp-pre を除く）は無い（`style.css` の末尾の log/ の節を変える work/1028-lgn・work/1104-lgn-policy の2本は、この指示では `style.css` を変えないので重ならない）。#644 に着手中のコメント（issuecomment-7270155659）

### 1. 最強戦の今の形と、4大会の今の形（origin/cloudflare、取り込み後の a93ca397c）

| 項目 | 最強戦の個人成績 | 4大会の個人成績（直す前） |
|---|---|---|
| 写真 | リンクなし（`assets/saikyo.js` の `renderPlayer()` 977行目、`photo()` を置くだけ） | X の ID があれば `https://x.com/` へのリンク（`.mj-houou-player-link`、`assets/league.js` の `renderPlayer()` 644〜658行目） |
| SNS のアイコン | 名前の面の右の行の下に `<p class="mj-pro-icons">` と `<a class="mj-pro-sns">`（`snsIcons()` 957〜974行目）。並びは X・note・YouTube、ID のあるものだけ、1つも無ければ出さない。`target="_blank"`・`rel="noopener"`・`aria-label="X（新しいタブで開く）"`。中は 22px の svg | なし |
| アイコンの形 | ページの JSON の `data.s`（`players_data()` が `lib/sns_icons.py` の `SNS_ICONS` を入れる） | — |
| ID | `p[8]` = [X, note, YouTube]。X は卓の出場者の X ID、note・YouTube は `load_sns_ids()`（`sns.fetch_pros((NAME, NOTE_ID, YOUTUBE_ID), hidden=True)` の「表示」Y の人、ほかは `sns.lookup()`） | 成績 JSON（`houou/results/<名前>.json` など）の `x`（`load_profiles()` の `race_page.profiles_for()`） |
| CSS | `.mj-pro-icons`・`.mj-pro-sns`（`style.css` 5427〜5440行、全体に効く。最強戦だけ `body.mj-saikyo-n-page` の紺の字の上書き〈7013行〉） | — |

### 2. 実装（6682b1048）

- `scripts/lib/results.py`: `Profile` に `note`・`youtube`（末尾、既定 ""）。`player_data()` の `x` を `sns`（[X, note, YouTube]）に替えた
- `scripts/generate_houou_pages.py`（4大会共通）: `load_profiles()` で、最強戦の `load_sns_ids()` と同じ呼び出し（`sns.fetch_pros((pro_sheet.NAME, pro_sheet.NOTE_ID, pro_sheet.YOUTUBE_ID), hidden=True)`、無ければ `sns.lookup()`）で note・YouTube を今の名前（`book.resolve(name).current`）で引く。X は今までどおり。個人成績のページに `houou_sns`（`lib/sns_icons.py` の形）の JSON を焼く。**最強戦の `load_sns_ids()` と同じ処理を4大会の側に書いた（約10行）**: `generate_saikyo_pages.py` を変えない指示のため、共通の部品に出していない（判断が必要なことに書いた）
- `assets/league.js`（共有の部品）: 名前の面の写真は `playerPhoto()`（リンクなし、eager。写真の行き先はここ1か所で決める）、アイコンは `snsIcons()`（最強戦の `snsIcons()` と同じ形・並び・読み上げ。形はページの `houou_sns`）。node の検査用に `playerPhoto`・`snsIcons` を `module.exports` に足した。ほかの面（順位変動・ランキング・リーグ推移）の写真とリンクは変えていない
- `docs/notes/houou-top.md`: 名前の面の説明（写真はリンクにしない・アイコン）
- 使われなくなった `.mj-houou-player-link`（`style.css`）は残した（公開のブランチ work/1101-prp-pub の「slug があれば /pro/」が使う）

### 3. 検査

- `test_houou_pages.py`: `PlayerSnsTest`（`player_data()` の `sns` が3つ・一部・無しの形で、`x` が無いこと／個人成績のページに `houou_sns`）・`NameFaceJsTest`（node: 写真がリンクでない〈画像あり・無し〉・eager／アイコンが3つ・note だけ・無し・`sns` の無い古い JSON で出ない、行き先・読み上げ・新しいタブ）。既存の `player_data()` の形の検査を `sns` に直した
- `test_hidden_pros.py`: `SnsIdsTest`（「表示」Y の人は SNS ブックの note・YouTube、N の人は空、「プロ」にいない人は SNS ブック／レビューの後に足した: 成績の名前が旧名〈「別名」の登録名変更〉でも今の名前の値を引く）
- 修正前のコード（a93ca397c を `git archive`）に新しい検査を入れると FAIL 2・ERROR 4（旧名の検査は足す前の確かめ）
- 全体: `python3 -m unittest discover -s scripts/tests` 2,397件 OK

### 4. 生成（`regenerate-page.yml`、`target_page: houou_pages ouka_pages jwrc_pages wrcr_pages`）

- 起動の前に、動いている実行は私の push の「公開対象の検査」（スプレッドシートを使わない）だけだった。4大会の生成はスプレッドシートを読むだけで書かない
- `check: true`（run 46363347163）success → 本生成（run 46363466044）success、コミット 06e90857c

| 種類 | 件数 |
|---|---|
| houou/results/*.json | 715 |
| jwrc/results/*.json | 324 |
| wrcr/results/*.json | 191 |
| ouka/results/*.json | 178 |
| houou・ouka・jwrc・wrcr の players/index.html | 4（`houou_sns` の JSON が1行増えただけ） |
| sitemap-pages.xml | 1（上の4ページの lastmod が 2026-11-30 に。`update_sitemap_lastmod.py --from-git` が git から導いた値） |
| saikyo/・pro/・live/・title/ ほか | 0 |

- 成績 JSON 1,408件は、どれも `x` が `sns` に替わっただけ（ほかの値は同じ、`sns[0]` は前の `x` と同じ）。note あり 383・YouTube あり 176・3つとも 80・どれも無し 152
- 最強戦の側のファイル（`assets/saikyo.js`・`scripts/generate_saikyo_pages.py`・saikyo/ の生成物・`style.css`）は変わっていない

### 5. 見た目（プレビュー、06e90857c のビルド success）

- 鳳凰戦 HIRO柴田（3つ）・くさのいおり（無し）、女流桜花 伊達朱里紗（3つ）、WRC リーグ ケネス徳田（無し）、WRC-R 別府要（3つ）、最強戦 白鳥翔（X・YouTube）を、360px・1280px × ライト・ダークで見た（Playwright、UA に mj-internal。本番へのリクエストは0件）
- どのページも写真はリンクでない。アイコンは ID のあるものだけ、44px、色はライト rgb(29,29,31)・ダーク rgb(245,245,247) で最強戦と同じ。横スクロールなし。名前の面を並べた画像で、4大会と最強戦の形が同じことを目で確かめた

### 6. 差分レビュー（新しい文脈のサブエージェント、1回）

- 対象: 6682b1048 と生成物 06e90857c。観点: 現在名で引いているか・「表示」N と連盟外の扱い・古い JSON・`x` を消した影響・CSS・テスト・docs・最小の変更
- must-fix なし。should-fix 3件 → 直した（7fbe50fb5）: `houou-top.md` の成績 JSON の形が `x` のまま／`houou-top.md` の読み方の説明が実装と違う（N の人は空）／旧名で渡したときの検査が無い
- nit: `.mj-houou-player-link` が使われなくなった → 公開のブランチが使うので残した。検査の何もしない置き換え → 消した。「プロ」シートを2回読む → シートのキャッシュに当たるのでそのまま
- 直しはテストと docs だけなので、2回目のレビューはしていない
- レビューが確かめたこと: `x` を読むほかの所は無い（質問欄のデータは `rows` だけ、順位変動の `p.x` は別の JSON）。キャッシュの古い league.js と新しい JSON でも壊れない（写真がリンクなしで出るだけ）
- docs/decisions/houou.md に決定、docs/decisions/pros.md に参照（cb82e7344）

## 報告

- 状態: 判断待ち / 続き: CHAT-1130-PRP-26 / 続き: CHAT-1201-PRP-32
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1130-PRP-25.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: 鳳凰戦の個人成績で HIRO柴田 の名前の面に X・note・YouTube のアイコンが並び、写真を押しても X へ行かない
- マージ: 未（判断待ち。平野さんがプレビューを見てから別の指示で。PRP-23 と同じブランチ）
- issue: #641・#644
- 判断が必要なこと:
  - プレビューで見てほしいページと見どころ（下の表）
  - note・YouTube の ID を引く処理（約10行）を、最強戦の `load_sns_ids()` と同じ形で4大会の `load_profiles()` に書いた（最強戦の側のファイルを変えない指示のため、共通の部品〈例 `lib/sns.py`〉には出していない）。まとめるかは後の判断
  - マージの時機（公開の前に入れる変更を同じブランチに重ねてからまとめて確認、という進め方のとおり）

| 見るページ | 見どころ |
|---|---|
| 鳳凰戦の個人成績 `houou/players/?name=HIRO柴田` | 名前の面の下に X・note・YouTube のアイコン（押すと新しいタブ）。写真を押しても X へ行かない |
| 鳳凰戦の個人成績 `houou/players/?name=くさのいおり` | SNS の ID が無い人はアイコンが出ない |
| 女流桜花 `ouka/players/?name=伊達朱里紗`・WRC-R `wrcr/players/?name=別府要` | 同じ形（3つ） |
| WRC リーグ `jwrc/players/?name=ケネス徳田` | アイコンなし・写真はリンクなし |
| 最強戦 `saikyo/players/?name=白鳥翔` と並べて | 4大会と同じ形（最強戦は変わっていない） |
| 上を 360px と広い幅、ライトとダーク | アイコンの色（ライトは黒、ダークは白）・並び・崩れ |

- 未確認の項目: 本番での見え方（マージしていない）。実機での見え方
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47f7c6f5）: https://github.com/retroeater/mj-logs/tree/main/guide/47f7c6f5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/47f7c6f5.md
