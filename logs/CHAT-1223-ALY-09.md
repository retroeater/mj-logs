# CHAT-1223-ALY-09

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1223-aly-design
- 着手時HEAD: 1a4f714ef2

## 指示

【Claude作成】Claude Code 向け指示：デザインの既決の値（design.md）に、ハイコントラスト表示の1行を足す

Chat-Ref: CHAT-1223-ALY-09

マージ: 承認済み（チャットで）。認められたのは、下の「決定」の1行を docs/notes/design.md に足すことだけ

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aly-design を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aly-design の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aly-design を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1223-ALY-08 で入れたハイコントラスト表示への対応を、新しい部品を作るときにも守れるようにする。

### 決定（2026-12-24、平野さん）
- デザインの決まり（docs/notes/design.md）に、ハイコントラスト表示の1行を足す。中身は「選んでいるものは塗りつぶし、押せるものと入力欄は枠で示す。部品を足したら、CSS の一覧にも足す」

### 前提（チャット側。平野さんの決定ではない）
- 書き方の案は CHAT-1223-ALY-08 の報告にあるもの:「ハイコントラスト表示では、選んでいるものは Highlight の塗り、押せるもの・入力欄は ButtonBorder の枠で示す。部品を足したら `style.css` の末尾の一覧に足す」。置く節と、文書の表の形に合わせた言い回しは Code が選ぶ
- 規則を足す層の検討:

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| ハイコントラスト表示では地の色が消え、地の色だけで示した選択・ボタン・入力欄が分からなくなる（CHAT-1223-ALY-08 で全種類のページに見つかった） | ガイド文（docs/notes/design.md の1行） | 週次の自動検査（axe-core）は、選択や枠が見分けられるかを判定しない。どの部品が「選んでいるもの」かは機械で決められず、テストにすると誤検知が多い。部品を作るときに必ず読む design.md に置けば、作る時点で気づける |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#642（濃色固定のページの配色）と #186（NVDA での通し確認）は別の論点なので、当たらない
2. docs/notes/design.md に1行を足す。`style.css` のハイコントラスト表示の一覧が、書く内容（塗り・枠・置き場所）と合っているかを実物で確かめ、食い違えば止まる

## 止まる条件
- 同じ論点の issue がある、または他セッションの着手中コメントがある
- design.md に、同じことか食い違うことが既に書かれている
- 足す規則が、上の「決定」の1行の範囲を超える
- 差分が docs（docs/logs・docs/decisions を含む）の外に出る
- 未マージの work/ ブランチが docs/notes/design.md の同じ行・同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 上の「決定」を docs/decisions/site-review.md に記録する。「前提」の内容は決定と分けて書く
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ALY-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は一致。雛形の行は揃っている。同じ Chat-Ref のコミットは無し。「知見 → 選んだ層 → 理由」の表はある
- issue の検索（クローズ済みも含む。「ハイコントラスト」「forced-colors」「コントラスト design.md」）: 同じ論点は無し。#528（デザインの未決の洗い出し）は open だが、本文にハイコントラスト表示・選択の示し方の項目は無い
- `docs/notes/design.md` にハイコントラスト表示の記述は無かった。「状態と枠の太さ」の行（状態で枠の太さを変えない）とは食い違わない（ハイコントラストの枠は状態によらず 1px）
- 未マージの `work/1221-top` が design.md を変えているが、「4. 部品」の「共通ナビ（新しい形）」の行だけ。足した行は「3. 文字・寸法」の「状態と枠の太さ」の次なので、別の節
- 実物との突き合わせ: `style.css` の末尾の `@media (forced-colors: active)` に、選択は `background: Highlight`、ボタン・欄は `border: 1px solid ButtonBorder` の一覧がある。書いた内容と合う
  - 例外が1つ: r/ の空間のメニューの選択だけは、元の規則と同じ `assets/ryoei/world.css` に書いてある（塗りは同じ Highlight）。行には書いていない
- docs の検査（`test_doc*.py`）17件 OK。check-assets（dc94aeb179、run 51471562432）success
- マージ: push の範囲 `1a4f714ef2..dc94aeb179`。取り込みの衝突は無し。docs だけなので自己レビューは対象外

## 報告

- 状態: 完了
- ブランチ: work/1223-aly-design
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-ALY-09.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-aly-design
- 確認用URL: なし
- マージ: 済（dc94aeb179）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4961e20a）: https://github.com/retroeater/mj-logs/tree/main/guide/4961e20a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/1e7c4b27.md
