# CHAT-1201-PRP-41

- 着手日時: 2026-12-01
- 対象issue: #641
- ブランチ: work/1101-prp-pub
- 着手時HEAD: d3e4f865f

## 指示

【Claude作成】Claude Code 向け指示：公開のブランチで、pro/ のトップの表の見出しを固定し、5大会の個人成績の名前の面から SNS のリンクを外す
Chat-Ref: CHAT-1201-PRP-41
マージ: 判断待ちで止まる（プレビューを平野さんが見てから。このブランチのマージは pro/ の公開で、別の指示で行う）
貼る時機: いつでも（CHAT-1201-PRP-39 は判断待ちで済んでいる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1101-prp-pub の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1101-prp-pub を続けて使う（pro/ の公開のブランチで、公開の前に入れる変更を重ねているため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。
取り込みの衝突: 生成ページと docs/decisions・docs/logs の末尾の追記どうしは docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」のとおり。ほかの文書で両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1201-PRP-39 のログの `## 報告` の状態が「判断待ち」であることを確かめ、違えば止まる。

## 目的
平野さんがプレビューで公開のブランチを見た結果（2026-12-01）の直し2点を入れる。(1) pro/ のトップの表の見出しを、下へ送っても上に残す (2) 個人成績の名前の面から X・YouTube などのリンクを外す（写真から pro/ の個別ページへ行けるようになったため）。

### 決定（2026-12-01、平野さん）
- pro/ のトップの表の見出しの行（名前・所属・入会期・鳳凰・桜花）を、表を下へ送っても画面の上に固定する。公開のブランチに入れる
- 鳳凰戦・女流桜花・WRC・WRC-R・最強戦の5つの個人成績のページの名前の面から、X・note・YouTube などの SNS のリンクを外す。写真から pro/ の個別ページへ行け、個別ページの名前の面に SNS のリンクがあるため。2026-11-30 の S6 の「SNS のアイコンを出す」の部分を置き換える（写真の X へのリンクを外すのはそのまま）。pro/ の個別ページの SNS のリンクは残す
- CHAT-1201-PRP-39 の判断待ちへの回答: 個別ページの段位・性別のチップは今の形（2段目に同じ幅、並びは所属・入会期・誕生日・段位・性別）でよい。性別の表示は「男性」「女性」のまま（名簿の値は「男」「女」）
- 個別ページの AI 検索の例文は「例：これまでの成績は？」のままでよい
- プレビューの確認（2026-12-01）: 白鳥翔・魚谷侑未の個別ページ、live/ の対局ページ、title/ の期のページ、帰り道の回、段位・性別の絞り込みは OK。iPhone の Safari でも1ページ確かめた

### 前提（チャット側。平野さんの決定ではない）
- SNS のリンクを外すのは公開のブランチだけ。本番（cloudflare）の個人成績の写真は、まだ pro/ へリンクしていないので、本番だけで外すと SNS へ行く道が無くなる（要確認: 本番と公開のブランチの名前の面の違い）
- 2026-12-01 18:00 ごろ、チャット側が REST で未マージの work/ と cloudflare を比べた範囲では、`generate_pro_pages.py`・`generate_houou_pages.py`・`generate_saikyo_pages.py`・`assets/league.js`・`scripts/lib/sns_icons.py` を変えているのは work/1101-prp-pub だけだった（着手時に Code が確かめ直す）
- 名前の面の SNS のアイコンは `scripts/generate_houou_pages.py`・`scripts/generate_saikyo_pages.py` が `lib.sns_icons` を読み、`assets/league.js` も関わっていそう（要確認。開いた関数名と行番号をログに書く）。外した後に使われなくなる import・関数・CSS は消す。pro/ が使う `lib.sns_icons` 自体は残る
- 見出しの固定は CSS（`position: sticky`）で足りる見込み。画面の上の帯（ナビ）の下に止める位置合わせと、表を囲む要素の `overflow` で効かなくならないかを確かめる（要確認）。表の外枠の作りを変えないと効かないときは、変えずに止まって報告する
- 帰り道のタマシュ・エルドスの回（wayhome/o28svvuVI0M.html）は、チャット側がプレビューを見た範囲で写真もリンクも無い（「プロ」シートに居ない人には写真・リンクを出さない作りと見られる）。この指示では触らない

## 手順
1. 取り込みと確かめ: origin/cloudflare を取り込み、上の前提の「要確認」を実物で確かめる（食い違えば止まる）。`git branch -r --no-merged origin/cloudflare` の各ブランチと、変えるファイルの重なりを見る。CHAT-1201-PRP-39 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1201-PRP-41` を足す
2. pro/ のトップの表の見出しを固定する。プレビューで、幅 360px と 1280px の両方で、表を下へ送ったときに見出しが帯の下に残り、行と重なって読めなくならないことを確かめる。絞り込みのシート・検索欄・★の注記の動きが変わっていないことも確かめる
3. 5つの個人成績のページの名前の面から SNS のリンクを外し、全ページを作り直して差分を確かめる。プレビューで、白鳥翔（鳳凰戦・最強戦）と、女流桜花・WRC・WRC-R からそれぞれ1名の名前の面を見て、SNS のリンクが無く、写真から pro/ の個別ページへ移ることを確かめる。pro/ の個別ページの SNS のリンクは残っていることも確かめる

## 止まる条件
- 前提が実物と食い違う
- 見出しの固定に、表の外枠の作り（`overflow` を持つ要素・表の組み方）の変更が要る
- 作り直しの差分に、変えた2点と、取り込み・シートの新しいデータで説明できる変化のほかが出る（想定外の行を全部ログに書いて止まる）
- 未マージの work/ ブランチが変えるファイルの同じ関数・同じ節を変えている、または取り込みで衝突する（同じファイルの別の箇所なら止まらずにログに書く）
- スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューで平野さんが見るページと見どころを、PRP-39 と同じ表の形で書く（URL はパスだけ）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-PRP-41.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1101-prp-pub
- ログ: https://github.com/retroeater/mj/blob/work/1101-prp-pub/docs/logs/CHAT-1201-PRP-41.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1101-prp-pub
- 確認用URL: なし
- マージ: 未
- issue: #641
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f1bc2892）: https://github.com/retroeater/mj-logs/tree/main/guide/f1bc2892

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f1bc2892/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
