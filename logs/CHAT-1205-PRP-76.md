# CHAT-1205-PRP-76

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: 51e822a43

## 指示

【Claude作成】Claude Code 向け指示：pro/ の検索欄の見出し・「順位を見る」・個別ページの説明文のリーグの書き方を直してマージする
Chat-Ref: CHAT-1205-PRP-76
マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること）
貼る時機: いつでも（CHAT-1205-PRP-75 は完了・マージ済み。P1 を待たない）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
2026-12-05 に公開した pro/ を平野さんが見て出た直し3点を入れる。

### 決定（平野さん、2026-12-05）
- 検索欄の見出し・説明の「選手を探す（名前・読み・ローマ字）」は「選手を探す」にする
- 個別ページの成績の行の「順位を見る」は出さない（2026-12-03 の「ランキングの表に載っている選手にだけ出す」を置き換え）
- 個別ページの説明文（画面の最初の一文 `mj-lead` と、meta description・og:description）の「鳳凰戦 A1。」の部分を、リーグの正式な書き方にして「所属」を付ける。頭の「日本プロ麻雀連盟の<名前>（<所属>・<入会期>期）。」は常に残す。後ろ（獲得タイトル・「大会ごとの成績…」）は今のまま
  - 例: 「日本プロ麻雀連盟の阿久津翔太（東京・34期）。第43期鳳凰戦A1リーグ所属。獲得タイトルは…」
  - 女流桜花にも居る人は「、」でつなぐ。例: 「第43期後期鳳凰戦XXリーグ、第21期女流桜花XXリーグ所属。」
  - 画面の一文と meta description・og:description は同じ文にそろえる
- このマージは承認済み（上の条件つき）

### 前提（チャット側。平野さんの決定ではない）
- 「選手を探す（名前・読み・ローマ字）」が出る所（見える文字・placeholder・aria-label など）を `git grep` で探して全部直す。pro/ の外のページ（houou/ などの検索欄）に同じ文字があれば、直さずにログに書く
- 「順位を見る」を出さなくなって使われなくなるコード・CSS・テスト（ランキングに載っているかの判定など）は外す
- リーグの書き方: 期の番号と前期・後期は、今の「鳳凰戦 A1」を出しているのと同じデータ（いまのリーグを決める関数）から作る。鳳凰戦の A1 のように1年を通して戦うリーグは前期・後期を付けず「第43期鳳凰戦A1リーグ」、前期・後期に分かれているリーグは「第43期後期鳳凰戦B1リーグ」の形（データで分かれ方を見る。決め打ちしない）。女流桜花も同じ考えで、データに前期・後期が無ければ付けない。リーグ名と「リーグ」の間に空白を入れない。どちらのリーグにも居ない人は、この一文を出さない
- 書き方の例を、鳳凰戦の A1・A2 以下・女流桜花だけ・両方・どちらも無しで各1人ずつ、slug と出来上がりの文でログに表にする（選手の属性の一覧にはしない）
- 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-76）の節を足し、`docs/notes/pro-pages.md` を直す。#641 にコメントする

## 手順
1. 3点を直し、テストを直す・足す（説明文の5つの場合、「順位を見る」が無いこと、検索欄の文字）
2. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し（`regenerate-page.yml`、target_page `pro_pages`）、生成物の差が pro/ の中だけであることを確かめる
3. 条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（阿久津翔太 `shota.akutsu.34` ほか1人）で説明文が新しい形であることを確かめる

## 止まる条件
- 上の手順2 のテストの止まる条件
- いまのリーグのデータから期・前期後期が決められない（書き方の案をログに書いて止まる）
- pro/ の外の生成物に差が出た
- 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
- 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- 待機は、同じセッションで合計45分まで延長してよい

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-76.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた

## 報告

- 状態: 中断（作業中）
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp/docs/logs/CHAT-1205-PRP-76.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1205-prp
- 確認用URL: 作業中
- マージ: 未
- issue: #641
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ab7c0c8e）: https://github.com/retroeater/mj-logs/tree/main/guide/ab7c0c8e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ab7c0c8e/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6c393be0.md
