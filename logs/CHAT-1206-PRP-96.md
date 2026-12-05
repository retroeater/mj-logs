# CHAT-1206-PRP-96

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-birthplace
- 着手時HEAD: 67a2068c5

## 指示

【Claude作成】Claude Code 向け指示：pro/ の出身地の追加（CHAT-1206-PRP-95）をマージする
Chat-Ref: CHAT-1206-PRP-96
マージ: 承認済み（チャットで。2026-12-06 08:10、平野さん「よい」）
貼る時機: いつでも（CHAT-1206-PRP-95 は判断待ちで止まっている。同じセッションに貼ってよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-birthplace の push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1206-prp-birthplace を続けて使う（CHAT-1206-PRP-95 の差分をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1206-PRP-95 で作った、pro/ に出身地を出す差分（個別ページのチップ・トップの絞り込みの「出身」・説明文）を cloudflare へマージする。

### 決定（2026-12-06、平野さん）
- PRP-95 の差分をマージしてよい（08:10）。PRP-95 の「判断が必要なこと」(3) で Code が選んだ形（出身の値の並びは所属と同じ人数の多い順、「海外」もほかと同じ1つの値〈チップは「海外出身」〉、空の選手 405名にはチップを出さない）は、この承認でそのまま採る
- CHAT-1205-PRP-94 の消す候補 #3（「プロ」の「出身地」の列）は取り下げる（pro/ が見出しで読むため。PRP-95 の (2)）

### 前提（チャット側。平野さんの決定ではない）
- チャット側は PRP-95 のログのフォルダの画面写真（360px 明るい配色の白鳥翔の個別ページ、絞り込みのシートの「出身」）を見た。チップは2段目の最後に「東京出身」、シートは「すべて」の後に47の値
- PRP-95 の (4): docs/notes/pro-pages.md の「検査」の一覧の行は work/1204-prp-nenpyo と重なるので触っていない。この指示でも触らない
- マージの後、push 検知の再生成は、生成スクリプトの変更で pro/ を作り直す見込み（要確認）。見込みは pro/ だけが変わる（sitemap の lastmod の揺れは除く）

## 手順
1. CHAT-1206-PRP-95 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1206-PRP-96` を足す（`## 指示` 欄は変えない）。origin/cloudflare を取り込み、`python3 -m unittest discover -s scripts/tests` と `node --test scripts/tests/js/*.test.js` を回し直す。取り込みで pro/ の生成・`assets/pro.js`・`style.css` に他の変更が入ったときは、pro/ を作り直して PRP-95 と同じ差分の形であることを確かめる
2. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする。push 検知の再生成の結果（変わったページの有無）と、本番の白鳥翔の個別ページ（`/pro/sho.shiratori.23/`）に「東京出身」のチップがあること（UA に mj-internal）を確かめる（15分で反映されなければ「未確認の項目」に回して完了にする）
3. 決定を docs/decisions/pros.md に書く（取り下げた #3 を含む）

## 止まる条件
- 取り込んだ後のテストが、PRP-95 に無かった形で落ちる（変更と無関係な失敗は、原因を報告に書いて止まらない）
- push 検知の再生成で、pro/ 以外のページに差が出た（sitemap の lastmod の揺れは除く）。差分の一覧を報告に書く
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-96.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。work/1206-prp-birthplace はリモートにあり、ローカルの HEAD と同じ（67a2068c5）。`git merge-base --is-ancestor origin/cloudflare HEAD` は偽（取り込みが要る）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-birthplace
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-birthplace/docs/logs/CHAT-1206-PRP-96.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2ece611d）: https://github.com/retroeater/mj-logs/tree/main/guide/2ece611d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2ece611d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md
