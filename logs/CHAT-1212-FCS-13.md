# CHAT-1212-FCS-13

- 着手日時: 2026-12-12
- 対象issue: #376
- ブランチ: work/1212-fcs

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）の公開の issue を起票し、#376 に移したことを記録する
Chat-Ref: CHAT-1212-FCS-13
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1212-fcs を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「作業ブランチの用意」「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
昇降級予測 houou/forecast/（#376）は、CHAT-1211-FCS-12 で未公開（noindex・どこからも辿れない形）のまま本番に入った。docs/new-page-checklist.md の「段1」に沿って公開の issue を起票し、公開の段（段2）をそちらへ移す。#376 には、公開の issue に移したことを記録する。

### 決定（2026-12-12、平野さん）
- 公開の段（`llms.txt`・navbar・サイトマップ・docs/new-page-checklist.md の段2 → 正式公開 → 告知）は、#376 ではなく、新しく起票する公開の issue で進める
- iPhone で昇降級予測の行を押すと個別ページが開くことを、平野さんが実機で確かめた（2026-12-11、OK）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 公開の issue の本文には、公開の前に直すかを決める項目として、CHAT-1211-FCS-12 のレビューの任意の指摘2点（そのログの `## 報告` の「判断が必要なこと」の「レビューの任意の指摘」の行）を載せる。直すかどうかはこの指示では決めない
- #376 は閉じない（`import-houou-ampai.yml` を cloudflare で手動実行して確かめる作業が残るため。CHAT-1211-FCS-12 の `## 報告` の「続き」の行）。#376 を閉じる時期は、取り込みの確かめの後に平野さんに伺う
- 公開の時期は平野さんが決める（docs/new-page-checklist.md の表の「段2」の行）。この指示では公開の作業をしない
- 題の案: 「昇降級予測（houou/forecast/）を公開する」。ラベルは #376 と、これまでの公開の issue（#540・#576・#362）に付いているものから選ぶ案。合うラベルが無ければ付けずに報告に書く（作るかは判断待ち）

## 手順
1. #376 の状態（Open であること）と、同じ論点の issue（昇降級予測・houou/forecast の公開。クローズ済みとコメントを含む）を確かめる。#376 が Open でない、または公開の issue が既にあれば止まる。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 公開の issue を起票する。本文には次を書く: 経緯（#376 で作り、CHAT-1211-FCS-12 で未公開のまま本番に入った）／やること（docs/new-page-checklist.md の段2 の手順を指す。書き写さない）→ 正式公開 → 告知／公開の時期は平野さんが決めること／公開の前に直すかを決める項目（上の前提の任意の指摘2点。CHAT-1211-FCS-12 のログの該当の行を引用し、要約しない）／iPhone の実機の確かめは済み（2026-12-11）。#376 にコメントで、公開の段を新しい issue に移したことと、#376 に残る作業（`import-houou-ampai.yml` の cloudflare での初回の手動実行と確かめ）を書く
3. docs/decisions/houou.md に、この指示の決定の節を足す（追記先の今の FCS の節を読んでから。同じ趣旨の記述があれば置き換え・拡張してよい）

## 止まる条件
- #376 が Open でない、または昇降級予測の公開の issue が既にある
- 他のセッションの着手中のコメントが #376 にある
- docs/decisions/houou.md の追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る
- 変わるのが docs/（docs/decisions/・docs/logs/ を含む）の外に及ぶ
- 未マージの work/ ブランチが docs/decisions/houou.md の同じ節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（起票した issue の番号と URL を書く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-FCS-13.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章ゲート: 「指示」欄の末尾が指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 同じ Chat-Ref のコミット: なし。`FCS` は続きの系列（FCS-01〜12 と同じ）
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: `git fetch --prune origin` の後、ローカル・リモートとも `work/1212-fcs` が無いので `git checkout -b work/1212-fcs origin/cloudflare` で作った（3b5429d940 でログを先に push）
- #376: open（ラベル 状況: 保留・分野: データ・対象: houou_leagues・対象: ouka_leagues）。最後のコメントは自分（FCS-12 の 7619059637）で、他のセッションの着手中のコメントは無い
- 同じ論点の issue（`search/issues` で「昇降級予測 公開」「houou/forecast」「昇降級予測」、クローズ済みを含む）: 公開の issue は無い。当たったのは #376 自身・#587（進行中の期の成績の反映の検討）・#564（Actions の整理）・#654・#641・#735（クローズ済み、モデルの試し）・#296・#619 で、どれも昇降級予測の公開の issue ではない
- 未マージの work/ ブランチで `docs/decisions/houou.md` を変えているもの: 無い（`git branch -r --no-merged origin/cloudflare` の各 work/ ブランチで確かめた）
- #376 に着手中のコメント（7637862769）

### 手順2（起票）

- 指示文の食い違い: 目的は「docs/new-page-checklist.md の『段1』に沿って公開の issue を起票」で、段1 の項目は「本文は段2のチェックリストを写し、公開の条件・メニューの位置・置き換える旧ページ・『ページを作る issue を待つ』を書く」。手順2 は「段2 の手順を指す。書き写さない」。CLAUDE.md「Chat-Ref」の「個別の指定より前提・ルールの側を優先」に従い、段1 のとおり段2 のチェックリスト（cloudflare の 6d5cc6962f の版）を写し、「手順の正はチェックリストの側」と書き添えた
- 段1 の求める項目は次のように書いた: 公開の条件（時期は平野さんが決める／iPhone の確かめは済み／公開の前に直すかを決める項目）、メニューの位置（未定、平野さんが決める）、置き換える旧ページ（なし）、ページを作る issue（#376 は本番に入った。残る取り込みの確かめを公開が待つかは未定）
- 公開の前に直すかを決める項目は、CHAT-1211-FCS-12 のログの `## 報告` の行をそのまま引用した:

  > - レビューの任意の指摘（直していない）: 上の段のコメント「確率も累計と同じ大きさ」が padding だけの規則の上に残る／見出しが 13px になり、値の短い列では名前の列が数 px 広がる

- 起票: #758「昇降級予測（houou/forecast/）を公開する」 https://github.com/retroeater/mj/issues/758
- ラベル: 「分野: UI/UX」「対象: houou_leagues」（鳳凰戦の公開の issue #540 と同じ形。#376 の「対象: houou_leagues」と共通）。昇降級予測だけの「対象:」のラベルは無い（作るかは判断待ち）。#376 にある「分野: データ」「対象: ouka_leagues」は公開の段に当たらないので付けていない。「状況:」のラベルは付けていない（#540・#576・#362 にも無い）
- #376 にコメント（7637878721）: 公開の段を #758 に移したこと、#376 に残る作業（`import-houou-ampai.yml` の cloudflare での初回の手動実行と確かめ）、閉じる時期はその後に伺うこと。#376 の本文・状態・ラベルは変えていない

### 手順3（決定）

- `docs/decisions/houou.md` の FCS の節を読んだ。CHAT-1210-FCS-01 の節に「公開の段: 未公開でブランチだけ → 公開（noindex）→ 正式公開 → 告知」がある。今回の決定はその段をどの issue で進めるかの話で矛盾しないので、置き換えずに新しい節（CHAT-1212-FCS-13）を末尾に足し、FCS-01 の並びとの関係を1行で書いた

### マージ

- cloudflare が1コミット（docs/logs のみ、CHAT-1212-TOP-70）進んでいたので取り込んだ（衝突なし）
- push の直前に再 fetch し、祖先の確かめが真、送る分は `docs/decisions/houou.md` と `docs/logs/CHAT-1212-FCS-13.md` だけ。push の出力: `ab93899bea..5f8d26bc69  work/1212-fcs -> cloudflare`

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  - 指示文の食い違い: 手順2 の「段2 の手順を指す。書き写さない」と、目的が沿うよう求める docs/new-page-checklist.md 段1 の「本文は段2のチェックリストを写し」が食い違った。ルールの側（段1）を優先して段2 を #758 に写した（`## 経過`「手順2」）
  - ラベル: 昇降級予測だけの「対象:」のラベルは無いので付けていない。作るかは判断待ち（今は「分野: UI/UX」「対象: houou_leagues」）
  - #758 のメニュー（navbar）の位置と、公開が #376 の取り込みの確かめを待つかは「未定（平野さんが決める）」と書いた
  - #376 を閉じる時期: `import-houou-ampai.yml` の cloudflare での初回の手動実行と確かめの後に伺う

## 報告

- 状態: 完了
- 確認用URL: なし（issue とドキュメントのみ）
- マージ: 済み（ドキュメントのみ。docs/logs と docs/decisions を cloudflare へ入れる）
- issue: 起票 #758「昇降級予測（houou/forecast/）を公開する」 https://github.com/retroeater/mj/issues/758 （open）。#376 は open のまま（コメント 7637862769〈着手中〉・7637878721〈公開の段を移したことと残る作業〉）
- 変更: #758 の起票、#376 へのコメント、`docs/decisions/houou.md` に FCS-13 の節
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
