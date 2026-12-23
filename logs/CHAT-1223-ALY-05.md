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

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
