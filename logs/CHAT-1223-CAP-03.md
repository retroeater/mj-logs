# CHAT-1223-CAP-03

- 着手日時: 2026-12-23 12:42 JST
- 対象issue: なし
- ブランチ: work/1223-cap-check
- 着手時HEAD: 9e625c97d8

## 指示

【Claude作成】Claude Code 向け指示：調べものの候補の出典を、別の問い合わせで自動で確かめ直す
Chat-Ref: CHAT-1223-CAP-03
マージ: 判断待ちで止まる（費用が増えるため）
貼る時機: CHAT-1223-CAP-02 のマージの後
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-cap-check を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cap-check の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-cap-check を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
調べものの候補を平野さんが1件ずつ出典を開いて確かめる手間を減らす。候補が出た後に、別の問い合わせで出典をもう一度確かめ、結果を候補タブに添える。
決定（2026-12-23、平野さん）

* Claude API を使った改善案20個のうち、2（調べた候補の出典の自動の再確認）を採用。指示文を作ってよい（20個への回答の全体は CHAT-1223-CAP-01 が docs/decisions/features.md に記録する）

前提（チャット側。平野さんの決定ではない）

* 土台にした実績: 出演番組の候補119行を別の問い合わせで確かめた回（docs/logs/CHAT-1215-RSC-68.md）。実額 $1.8222、Y 92・N 6・要確認 21。コードのブランチ work/1214-rsc-prof はリモートに無いが、コミット 7fc890540f は REST で読めた（2026-12-23）
* チャット側の判断:
   * 聞くのは「出典のページが、この人・この対局のこの値を裏付けているか」。答えは 裏付けあり・食い違い・不明 の3つと短い理由。最初の調べの考えや確度は渡さない（引きずられないように）
   * 結果は「備考」に決まった書き方で添える。候補タブの見出し・「確度」の決め方・「状態」の列は変えない。「状態」に採否を自動で入れない
   * 食い違い・不明でも行は消さない。平野さんが先に見る行（食い違い・不明）と、流し見でよい行（裏付けあり）が、実行サマリで分かれて見えるようにする
   * 対象は Claude API で調べる種別。プログラムだけで読む D と、アカウントの側で照合している G は外す。後で一度きりの種別を足すときにも呼べる関数にする
   * 既定で動かし、入力で外せるようにする。費用は今の `max_cost` の内で数え、上限の値は変えない
* 1件あたりの費用が増える（RSC-68 の実績で1行 約 $0.015）ため、マージは平野さんの確認を待つ

手順

1. 実装とテスト。今の呼び方と Batch（CHAT-1223-CAP-02）のどちらで調べた候補にも使えるようにする。使い方を docs/notes/research-candidates.md に書く（規則は足さない）
2. 作業ブランチで、平野さんが「状態」に採用・却下を書いた行を答え合わせに使う試しをする（候補タブは読むだけで書かない。最大30行、却下の行を優先して入れる）。採用の行・却下の行それぞれで、裏付けあり・食い違い・不明の数を表にする。人名と値の組はログに書かず、数と種別だけを書く
3. 平野さんの確認が減る見込み（「裏付けあり」の行のうち却下だった割合と、全体のうち「裏付けあり」になる割合）を報告に書く

止まる条件

* CHAT-1223-CAP-02 が cloudflare に入っていない（何もせずに止まる）
* 採用・却下の付いた行が、対象の種別で合わせて10行に満たない（試しの仕方を報告して止まる）
* 試しで、却下の行のうち「裏付けあり」になるものが3割を超える、または採用の行のうち「食い違い」になるものが1割を超える（聞き方の直しは2回まで。直しきれなければ数を報告して止まる）
* この指示の API の費用の合計が $2 を超える見込みになった
* 候補タブの見出しの変更・新しい Secret・新しいワークフローが要ると分かった
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* Claude API が、ワークスペース・組織の支出の上限かクレジットの不足で断った（上限を上げる・別のキーに替えることはしない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（かかった費用の実額を書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CAP-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0516eb0e）: https://github.com/retroeater/mj-logs/tree/main/guide/0516eb0e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0516eb0e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
