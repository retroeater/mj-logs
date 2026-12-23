# CHAT-1223-ALY-05

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-aly-axe
- 着手時HEAD: 368a5537f2

## 指示

【Claude作成】Claude Code 向け指示：週次の運行に、アクセシビリティの自動検査（axe-core）を足す（案11）
Chat-Ref: CHAT-1223-ALY-05
マージ: 承認済み（チャットで）。ただし、作業ブランチでの run-weekly の手動実行（手順3。平野さんが画面で起動する）の成功を見てからマージする
貼る時機: いつでも（同じセッションで CHAT-1223-ALY-04 を実行したなら、その最終報告の後）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aly-axe を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aly-axe の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-aly-axe を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ページを変えたときに入り込むアクセシビリティの違反（名前の無いボタン、コントラストの不足など）を、週1回、機械で見つける。
決定（2026-12-23、平野さん）

* 案11 の自動検査は A: 週1回、週次の運行（run-weekly）で動かす。マージのたびには動かさない
* 検査の道具の axe-core を1つ、リポジトリに加える（サイトには公開しない）
* 費用が月 $0.1 ほど増える変更として、確認がすべて通ったら Code がマージしてよい

前提（チャット側。平野さんの決定ではない）

* 新しい依存として認められたのは axe-core だけ。Playwright などは足さない。ブラウザはランナーに入っている Chrome を使い、Node の標準の機能だけで動かす（ランナーの Chrome と Node の版で足りるかは（要確認））
* チャット側の試し（2026-12-23、axe-core 4.14.1、幅 390px、明るい配色と暗い配色、41ページ、WCAG 2.0〜2.2 の A・AA の規則）: 82回で約78秒。違反は、順位変動（/houou/race/）の5要素と、最強戦の卓のページの4要素の `label-content-name-mismatch` だけで、チャット側はどちらも誤検知とみている。ほかの規則の違反は0件
* axe-core のライセンスは MPL-2.0。ファイルの先頭の著作権の表示を消さず、ライセンスのファイルも一緒に置く
* 違反があったらジョブを失敗にして、朝の確かめで気づく形を考えている。常設 issue は作らない
* Dependabot は、置いたファイルの版を上げない。版と上げ方を文書に残す

手順

1. 検査を作る
   * 公開中のページの種類ごとに1ページ以上（404 を含む）を、リポジトリのファイルを手元で配信して、明るい配色と暗い配色で調べる。本番には要求を送らず、外部のドメインにもつながない
   * 日付やデータで消えうるページ（日ごと・回ごとのページ）は、URL を固定せずその時あるものから選ぶ。ページが開けない・axe が動かないときは、違反0件とせず失敗にする
   * 誤検知とみている2か所は、実物で誤検知かを確かめてから、規則とページと要素を絞って除く。規則ごと切らない
   * 違反があれば、ページ・配色・規則・要素の場所をログと実行サマリに出して失敗にする
   * テストを1本残す（違反のある小さなページで失敗し、除いた2か所と同じ規則の別の違反は見逃さないこと）
2. run-weekly に、ほかのジョブと独立に動く1つのジョブとして足す。書き込みの権限と Secret は渡さない。手動実行でも同じ検査をする。失敗が朝の確かめに出る道筋を実物で確かめ、結果をログに書く。関係する文書（docs/notes/github-actions.md の該当の項）に、ジョブの説明・所要時間・axe-core の版と上げ方・誤検知を除く書き方・外し方を足す
3. レビューと check-assets まで済んだら、マージせずに「判断待ち」で最終報告を出す。`## 報告` の「判断が必要なこと」には次の1件だけを書く: 「平野さんが https://github.com/retroeater/mj/actions/workflows/run-weekly.yml の Run workflow で、ブランチに work/1223-aly-axe を選び、scheduled は付けずに起動する。成功を確かめたらマージしてよいか」。その後、同じセッションに `マージ可 CHAT-1223-ALY-05` が届いたら、その手動実行で足したジョブが成功し、所要時間が記録の範囲にあることを確かめてから、docs/notes/branch-operations.md「「マージ可」の1行を受けたとき」のとおりマージする

止まる条件

* axe-core のほかに新しい依存（npm・pip のパッケージ、CDN、新しい action）が要る
* 誤検知とみている2か所のほかに違反が出た、または2か所のどちらかが本物の違反だった（この指示ではページを直さない。ページ・規則・要素を報告に書く）
* 足したジョブの所要時間が、準備を含めて5分を超える（費用の見込みが変わる）
* axe-core などのファイルが公開の対象に入る（`.assetsignore` を確かめる）
* 差分が、`scripts/`（検査・axe-core とライセンス・テスト）・`.github/workflows/run-weekly.yml`・検査に要る設定ファイル・docs の外に出る。公開しているページ・CSS・JS が変わる
* 未マージの work/ ブランチが run-weekly.yml の同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 手動実行の失敗は、足したジョブの失敗なら止まる。ほかのジョブの失敗は、今回の変更と無関係だと確かめられれば、原因を報告に書いて進めてよい
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* 上の「決定」を docs/decisions/site-review.md に記録する。「前提」の内容は決定と分けて書く
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ALY-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 指示欄の末尾は一致。雛形の行は揃っている。同じ Chat-Ref のコミットは無し
- 同じ目的の issue・未マージの work/ ブランチは無し（#186 は実機の確認で別）。run-weekly.yml を変えている未マージのブランチも無し

### 作ったもの（作業ブランチだけ。未マージ）
- `scripts/check_a11y.mjs`: git にある公開対象の HTML を手元で配信し、入っている Chrome を標準のパイプ（`--remote-debugging-pipe`）で動かして axe-core に調べさせる。パッケージは要らない。外部の名前は引けなくしてある
- `scripts/vendor/axe-core-4.14.1/`: npm の `axe-core@4.14.1` の `axe.min.js`・`LICENSE`・`LICENSE-3RD-PARTY.txt`（著作権の表示はそのまま）。`.assetsignore` に `scripts` があるので公開されない
- ページの選び方: 同じ形のページが多い14の種類は、ファイルが最も大きいものを1枚（一問の日ごとのページは今日までの最も新しいもの）。種類の表に無いページはすべて調べる。今は57ページ

### 確かめたこと（要確認だった点を含む）
- ランナー: ubuntu-26.04、Node 24.24.0、Google Chrome 159（runner-images の一覧と run-daily の記録）。Node の標準の機能だけで足りる
- 所要時間: このコンテナで57ページ×明暗の114回が38秒。開けないページ・axe が動かないページは0
- 失敗が朝の確かめに届く道筋: 朝の確かめは run-weekly の実行全体の結論を見る。実例として、2026-12-21 の run 50660191347 はジョブ1つ（youtube の再生成）の失敗で全体が failure になり、06:00 に #506 へ「run-weekly.yml 失敗（failure）」のコメントが付いた。独立したジョブの失敗も同じ道を通る

### 出た違反（55件 = 明暗の合計）

| ページ | 規則 | 要素 | 見立て |
|---|---|---|---|
| /ouka/race/（暗い配色だけ、1件） | color-contrast | `.mj-race-band.play-down`（「入替戦」の帯） | **本物**。字 #f5f5f7 と地 #7dd3fc で 1.53:1（基準 4.5:1）。画像でも読みにくい |
| /houou/race/（5要素） | label-content-name-mismatch | `button.mj-race-nd`（節のボタン） | 誤検知。見える字は「第1節」、名前は「第1節の終わりへ」で、見える字を含む。塗りのための同じ字の `.fill`（aria-hidden）を外すと0件になる |
| /ouka/race/（8要素）・/jwrc/race/（5）・/wrcr/race/（5） | 同上 | 同上 | 誤検知。/houou/race/ と同じ `assets/league_race.js` が作る同じボタン。前提には /houou/race/ しか書かれていない |
| 最強戦の卓 /saikyo/2023/20231209-s1-c.html（4要素） | 同上 | `a.mj-saikyo-card`（選手のカード） | 誤検知寄りだが、言い切れない（下） |

- 「入替戦」の帯の原因: `style.css` の `.mj-houou-race .mj-race-band.play-down` は字の色が `var(--mj-race-ink)` で、これが `var(--mj-n-text)`（暗い配色では白）になっている。コメントには「濃い字 #0e1116 で 11.34:1」とあり、作ったときの意図とずれている。上側の帯 `.play-up`（地 #fdba74）も同じ書き方で、計算では 1.55:1 になる（今回の57ページには、暗い配色で出ていない）。どちらも、字を #0e1116 に固定すれば足りる見込み
- 最強戦の卓のカード: 名前は「桑田憲汰の個人成績」で、見える字は選手の名前と帯の「1位 通過」。選手の名前は含まれるが、「1位 通過」は含まれない（部品を外す試しで、帯だけを残しても指摘が出て、名前だけを残すと出ない）。「1位通過」はリンクのすぐ後ろの読み上げ用の字で伝わる。帯を部品の名札とみなすかどうかで判断が分かれる

### 止めたところ
- 止まる条件「誤検知とみている2か所のほかに違反が出た」に当たったので、手順1の残り（除く書き方・テスト）と手順2・3 には進んでいない。ページは直していない

## 報告

- 状態: 判断待ち / 続き: CHAT-1223-ALY-06
- ブランチ: work/1223-aly-axe
- ログ: https://github.com/retroeater/mj/blob/work/1223-aly-axe/docs/logs/CHAT-1223-ALY-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aly-axe
- 確認用URL: なし（ページは変えていない）
- マージ: 未（止まる条件「2か所のほかに違反が出た」に当たった）
- issue: なし
- 判断が必要なこと:
  - 1. 本物の違反が1件: 女流桜花の順位変動（/ouka/race/）の「入替戦」の帯が、暗い配色で 1.53:1（規則 color-contrast、要素 `.mj-race-band.play-down`）。推奨: 帯の字を濃い色 #0e1116 に固定して直す（上側の `.play-up` も同じ直し）。直してから検査を週次に入れる
  - 2. 同じ節のボタンの誤検知が、/houou/race/ のほかに /ouka/race/・/jwrc/race/・/wrcr/race/ にも出る。推奨: 4ページとも、この規則とこのボタンに絞って除く
  - 3. 最強戦の卓のカードは、見える字「1位 通過」がリンクの名前に入っていない。推奨: 選手の名前は含まれ、順位もすぐ後ろで読み上げられるので、誤検知として除く／ほかの案: リンクの名前に順位を足して直す
- 未確認の項目:
  - ランナーの上での動作と所要時間（ワークフローに入れていないので、動かしていない）。続きの指示で、作業ブランチの手動実行で確かめる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7710c010）: https://github.com/retroeater/mj-logs/tree/main/guide/7710c010

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7710c010/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
