# CHAT-1203-TRP-04

- 着手日時: 2026-12-03
- 対象issue: #706
- ブランチ: work/1203-trp
- 着手時HEAD: 27f094895

## 指示

【Claude作成】Claude Code 向け指示：検索欄に自前の消去の ✕ を付ける（#706、books/ を除く7ページ）、プレビューで止まる Chat-Ref: CHAT-1203-TRP-04 マージ: 判断待ちで止まる 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-trp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-trp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-trp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#706: ブラウザが `type="search"` に付ける消去の ✕ に頼っている検索欄は、iPhone の Safari で ✕ が出ない。鳳凰戦などの個人成績の検索欄と同じ自前の ✕ に替え、どの端末でも同じ ✕ が出るようにする。プレビューまで作って止まる。
決定（2026-12-03、平野さん）

* 対象は books/ を除く、ブラウザの ✕ に頼っている検索欄すべて（title/・live/・wayhome/・mtsuku/・study/・exam/・saikyo/vs/）。books/ はリニューアル（BKS 系列）の中で同じ形にしてもらう
* ✕ の見た目と動きは、鳳凰戦などの個人成績の自前の ✕（`.mj-houou-clear`）にそろえる。ブラウザの ✕ は PC でも消し、どの端末でも自前の ✕ だけにする（端末を見分ける処理は作らない）
* マージはプレビュー（PC と iPhone）を見てから決める

前提（チャット側。平野さんの決定ではない）

* CHAT-1203-TRP-03 のログ（`## 経過` の「前提との食い違い」）の洗い出し: ブラウザの ✕ に頼っている欄は title/・live/（`mj-saikyo-n-search-input`）、books/・wayhome/・mtsuku/・study/・exam/（`mj-filter-input`）、saikyo/vs/（`mj-saikyo-n-vs-input`）。自前の ✕ を持つ欄は `mj-houou-search-input`（saikyo/players/ ほかの選手ページ・pro/・log/）で、`style.css` でブラウザの ✕ を消している。#706 の本文にも一覧がある。今の実物で洗い直し、増減があればログに書く（要確認）
* `mj-filter-input` は books/ と共有している。books/ の見た目と動き（ブラウザの ✕ を含む）は今のまま残す（class 単位で ✕ を消すと books/ からも消えるので、対象のページだけに効く形にする）
* 自前の ✕ の出す・隠すの条件（文字があるときだけ出すか）、押した後のフォーカス（キーボードが開くか）、押した後に検索の結果を空に戻す処理は、`.mj-houou-clear` の実物の動きに合わせる（関数と行番号をログに書く）。title/ の「最近見た選手」（TRP-01・02）は、✕ で欄を空にしたときに出る動きを保つ
* #252「検索 input を type="search" にする」（open）は別の論点で、今回は触らない
* books/ を変える未マージの work/ ブランチ（BKS 系列）があるかもしれない（要確認）

手順

1. 確かめて `## 経過` に書く（食い違えば止まる）: #706 の Open/Closed（Closed なら止まる）／対象の欄の洗い直し（ページ・class・ファイル）／`.mj-houou-clear` の作り（HTML・CSS・JS の場所と行番号、動き）／`git branch -r --no-merged origin/cloudflare` の各ブランチが、この指示で変えるファイルの同じ行・関数・節を変えていないか
2. 決定のとおり作る。テストを回し、docs/notes/self-review.md のとおりレビューする。作業ブランチに push してプレビューを用意し、対象の各ページで次を `## 経過` に書く: 文字を入れると ✕ が出る／✕ で欄が空になり、ページが検索前の表示に戻る／PC の Chrome でブラウザの ✕ が二重に出ない／books/ が変わっていない（ブラウザの ✕ が今のまま出る）／title/ で ✕ の後に「最近見た選手」が出る。幅 360px と PC 幅、明るい配色と暗い配色
3. docs を直す: 検索欄の部品を説明する docs/notes/ の該当の節（design.md など。実物で探す）に、自前の ✕ にそろえたことを書く（追記先の今の内容を読み、矛盾して判断が要るときだけ止まる。同じ趣旨の記述は置き換え・拡張してよい）。docs/decisions/ の該当の分野に上の決定を足す。#706 に着手中のコメント（本文・状態・ラベルは変えない）

止まる条件

* 手順1の前提が実物と食い違う、#706 が Closed、他セッションの着手中コメントがある
* 未マージの work/ ブランチが変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* 差分が次の範囲を超える: 対象7ページの検索欄の HTML（生成スクリプトとテンプレート）・CSS・JS、それらのテスト、生成物の対象ページ（同じ JS・CSS を読むほかのページで、読み込みの版の値だけが変わるものは許す）、上の docs、ログ。books/ の見た目や動きが変わる差分が出たら止まる
* スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
* テストが落ちる（今回の変更で落ちると分かっているテストは直してよい）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（確認用 URL は最終報告の「確認用:」の行。ログには書かない。報告に対象ページのパスの一覧を書く）
* マージは冒頭の「マージ:」の行のとおり（プレビューで止まる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-TRP-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: `CHAT-1203-TRP-04` のコミットはどのブランチにも無い。`TRP` は TRP-01〜03 と同じ系列（最初の指示ではない）
- 作業ブランチ: リモートの `work/1203-trp`（6979de9cd）はマージ済み（`origin/cloudflare` の祖先）。ローカルの `work/1203-trp` も同じ 6979de9cd で `origin/cloudflare` の祖先のため、docs/notes/cloud-sessions.md「作業ブランチの用意」の「ローカルにあり origin/cloudflare の祖先」に当たり、`git merge --ff-only origin/cloudflare` で 27f094895 に進めた（`checkout -B` は使っていない）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けていない（指示文は改行が詰まった形で貼られた。そのまま写した）
- 0. 「指示」欄の末尾は指示文の最後の行と一致

## 報告

- 状態: 対応中
- ブランチ: work/1203-trp
- ログ: https://github.com/retroeater/mj/blob/work/1203-trp/docs/logs/CHAT-1203-TRP-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-trp
- 確認用URL: なし
- マージ: 未
- issue: #706
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 27f09489）: https://github.com/retroeater/mj-logs/tree/main/guide/27f09489

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/27f09489/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
