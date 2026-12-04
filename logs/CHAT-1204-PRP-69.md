# CHAT-1204-PRP-69

- 着手日時: 2026-12-04
- 対象issue: #641・#695
- ブランチ: work/1204-prp（マージ済みのローカルが origin/cloudflare と同じ。差なし）
- 着手時HEAD: 177dcdf8f（= origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：pro/ の比較ページの選び方を最強戦の形にそろえ、検索の照合の規則を1か所にまとめ、放送対局の日付を案 D にしてマージする Chat-Ref: CHAT-1204-PRP-69 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、公開中のページの生成物が変わらず、鳳凰戦・女流桜花・WRC・WRC-R・最強戦・タイトル戦の検索で同じ語に同じ選手が引ける〈まとめる前と後で照合の結果が同じ〉こと、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1204-PRP-68 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1204-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1204-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1204-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開の前に入れると決めていた残りのうち、3つを入れる（2026-12-04 の平野さんの決定の順の2つ目）。pro/ は未公開のまま。
決定（平野さん）
比較ページ（2026-12-04）

* 選手の選び方を最強戦の対戦成績（saikyo/vs/）と同じ形にする: 左右に選手名の入力欄を2つ置き、間に VS のアイコン（32px）。「選手を選ぶ」の文字は外す
* 2つの入力欄の薄い文字（プレースホルダー）は、左右とも「選手名」
* 入力欄を押したときに「最近見た選手・お気に入り」を候補の先頭に出す今の動きは残す。今の「変更」のボタンは、入力欄の形に替わるなら外してよい（入力欄で選び直せるため） 検索の照合（2026-12-03）
* pro/ のトップの検索欄で打つと表も絞られる動きは残す。照合の規則（`assets/league.js` と `assets/pro.js` の2か所）は1か所にまとめる 放送対局の日付（#695 の pro/ 側、案 D。2026-12-03）
* 個別ページの放送対局の並びは、最後の動画の日付の順。日付は最初と最後の両方を出す。書き方は CHAT-1203-LVP-75 で live/ に入った日付の幅の書き方の関数を使う（同じ年は後ろの年を省く・月は残す・年をまたぐときは両方に年・同じ日は1つ） このマージは承認済み（上の条件つき。2026-12-04）

前提（チャット側。平野さんの決定ではない）

* 比較ページの入力欄の部品は、saikyo/vs/ の入力欄と同じものを使う（作り直さない）。選んだ後に入力欄に何を出すか（名前・写真）は saikyo/vs/ にそろえる。URL の `?a=`・`?b=` で選んだ状態で開ける今の動きは保つ
* 照合のまとめ: まとめる前に、`league.js` と `pro.js` の照合の違い（ひらがな・カタカナ・ローマ字・空白・旧名など）を表にしてログに書き、違いがあるときは、どちらにそろえたかを書く（公開中のページの結果が変わる方向にはそろえない。変わるなら止まる）。条件の「同じ語に同じ選手が引ける」は、各ページの索引に対して、代表の語（姓・名・読み・ローマ字・旧名・1文字）で照合の結果を前後で比べるテストで確かめる
* 日付の関数は、LVP-75 で入った関数を `git grep` で探して使う（同じ処理を pro/ に書き写さない）。見つからなければ止まる
* 記録: `docs/decisions/pros.md` に 2026-12-04（CHAT-1204-PRP-69）の節を足す。`docs/notes/pro-pages.md` を直す。`docs/new-page-checklist.md`「localStorage の規約」のキーの一覧に、`mj:recent-players:title`（TTL の伝言、2026-12-03）と、まだ載っていない `mj:recent-players:<slug>` のキーを足す（文書だけ）。#695 に pro/ 側が入ったことをコメントする

手順

1. 比較ページ: 選手の選び方を saikyo/vs/ の形にする。テストを直す・足す
2. 検索の照合: 違いの表を作り、照合の規則を1か所にまとめる。前後の照合の結果を比べるテストを足す
3. 放送対局の日付: 個別ページの放送対局の並びと日付を案 D にする。テストを直す・足す
4. 確かめとマージ: テストを全部回す（AI 検索の player・redo などのテストが、鳳凰戦の第43期後期・WRC-R の第8期の成績が入ったことで落ちた場合は、落ちたテストの名前をログに書いて止まる。AIC に知らせるため）。作業ブランチの ref で pro/ と、`league.js` を使うページを作り直し、公開中のページの生成物が変わらないことを確かめる（サイトマップの `<lastmod>` の揺れが出たら、origin/cloudflare の版に戻すコミットで消す）。比較ページを 390px の明るい配色で1枚スクリーンショットに撮り、`docs/logs/CHAT-1204-PRP-69/` に置く。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の pro/ が noindex のままかを確かめる

止まる条件

* 上の手順4 のテストの止まる条件
* 照合をまとめると、公開中のページの検索の結果が変わる
* LVP-75 の日付の幅の関数が見つからない
* 公開中のページの生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1204-PRP-69.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1204-prp
- ログ: https://github.com/retroeater/mj/blob/work/1204-prp/docs/logs/CHAT-1204-PRP-69.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1204-prp
- 確認用URL: なし
- マージ: 未
- issue: #641・#695
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 177dcdf8）: https://github.com/retroeater/mj-logs/tree/main/guide/177dcdf8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/177dcdf8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3a03d456.md
