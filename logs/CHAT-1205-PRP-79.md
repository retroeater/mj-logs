# CHAT-1205-PRP-79

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: cf4b1cc20

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの「すべての…（N件）」の文言・書籍の「もっと見る」・所属の正式な書き方を直してマージする Chat-Ref: CHAT-1205-PRP-79 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1205-PRP-78 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
公開した pro/ の個別ページを平野さんが見て出た直しを入れる。
決定（平野さん、2026-12-05）

* 個別ページのリンクの文言
   * 「すべての決勝進出」→「すべての決勝進出（N件）」
   * 放送対局の面の「すべて（N件）」→「すべての放送対局（N件）」
   * 放送対局（実況・解説）の面の「名前で検索（N件）」→「すべての実況・解説（N件）」
* 書籍の面の「もっと見る」は青字にしない。ほかのページの「もっと見る」と見た目をそろえる
* 所属は「東京」→「東京本部」のように正式な書き方にする（「支部」「本部」の両方があるので対応表を使う）。対応はブック `1WpSXlEKHw5-GUIxH0G9eSW2TUHRh6oc56FX57jRNqOM` の「所属」シートを正とする
   * 替えるのは個別ページ（名前の面のチップと説明文の「（東京本部・34期）」の所）と比較ページ（pro/compare/）だけ。pro/ のトップの表の列と絞り込みは今の短い書き方のまま
* このマージは承認済み（上の条件つき）

前提（チャット側。平野さんの決定ではない）

* 件数 N は、そのリンクの先で出る件数と同じ数にする（今の「すべて（N件）」「名前で検索（N件）」の N と同じ作り方。決勝進出は個別ページで数えているのと同じ数）。0件のときは今と同じくリンクを出さない
* 「もっと見る」: サイトの中のほかの「もっと見る」（houou/・live/・トップなど）の class と見た目を `git grep` で調べ、書籍の面をそれにそろえる。ほかのページの間でも見た目が違えば、いちばん多い形に合わせ、違いをログに書く（ほかのページは直さない）
* 「所属」シート: 生成と同じ読み取りの経路（サービスアカウント）で読む。読めなければ止まる（平野さんにシートの共有を頼むため）。シートの列・行の形をログに書き、短い書き方→正式な書き方の対応表を、全件ログに表で書く（所属の名前だけ。選手の名前は書かない）。在籍者の所属の値で対応表に無いものがあれば、生成は止めずに今の短い書き方のまま出して警告し、ログに書く。シートの値は手で直さない
* 比較ページで所属から絞り込みへ移るリンク（PRP-70）の行き先は、今の短い値（`?place=`）のまま
* 説明文（meta description・og:description を含む）の所属も正式な書き方にする
* 新しくシートを読むので、読み取りの回数（Sheets API の 429、#662）が増えすぎないかを確かめる（ほかの読み込みとまとめられるならまとめる）
* 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-79）の節を足し、`docs/notes/pro-pages.md` を直す（読むシートが増えたこと）。#641 にコメントする

手順

1. 文言3つと「もっと見る」を直す。テストを直す・足す
2. 「所属」シートを読み、対応表で個別ページと比較ページの所属を正式な書き方にする。テストを足す（対応表に無い値・支部と本部）
3. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、生成物の差が pro/ の中だけであることを確かめる。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（阿久津翔太 `shota.akutsu.34` と、支部の選手を1人）で新しい形であることを確かめる

止まる条件

* 「所属」シートが読めない
* 上の手順3 のテストの止まる条件
* pro/ の外の生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はあるが、貼られた指示文では見出しから「作業ブランチの片付け」までが改行なしの1行につながっていた（中身の欠けは無い）。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-79.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp
- 確認用URL: 作業中
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a64d340e）: https://github.com/retroeater/mj-logs/tree/main/guide/a64d340e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a64d340e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5001d2a1.md
