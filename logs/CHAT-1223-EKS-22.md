# CHAT-1223-EKS-22

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-eks
- 着手時HEAD: bd45dff601

## 指示

【Claude作成】Claude Code 向け指示：EKS のチャットの振り返りの申送り（実機で確かめるページの選び方・チャット側の未マージのブランチの見方・数値の止まる条件の3つを chat-routines.md に足す）

Chat-Ref: CHAT-1223-EKS-22

マージ: 条件つき承認

貼る時機: CHAT-1223-EKS-21 が完了（マージ済み）した後（同じ作業ブランチ work/1223-eks を使うため。EKS-21 が判断待ち・中断で止まったら貼らない）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-eks を使う（CHAT-1223-EKS-21 でマージ済みになった後）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
EKS のチャット（2026-12-17〜23、CHAT-1217-EKS-01〜CHAT-1223-EKS-21）の振り返りの申送り。往復が増えた原因のうち、手順に落とせる3つを docs/notes/chat-routines.md に規則として足し、振り返りの記録と事例を残す。コード・生成物は変えない。

### 決定（2026-12-23、平野さん）
- 振り返りと申送りを行い、申送りの完了の後に新しいチャットへ引き継ぐ（足す規則の中身はチャット側の案。平野さんは文面を見ていない）

### 前提（チャット側。平野さんの決定ではない）
- 振り返りの要点（チャット側の報告。Fable 5.2 が読み直した）:
  - #785 に指示が 5本かかった（CHAT-1219-EKS-14〜CHAT-1223-EKS-18）。うち 2本は、Chromium だけで測り、実機の確かめに「幅の広い iPhone では見出しが1行に収まるページ」を頼んで、平野さんの「OK」が確かめになっていなかったため（CHAT-1223-EKS-16 の Code がマージの前に WebKit で見つけた）
  - CHAT-1221-EKS-15 の前提に「未マージの work/ ブランチは0件」と書いたが、実物は10本だった（チャット側の clone が cloudflare しか取っていなかった。往復は増えていない）
  - CHAT-1223-EKS-20 の止まる条件「目盛りの短い選手の見た目が 2px より大きく変わったら止まる」が、直しの目的（重なった札を動かす）と食い違った（直す前を測らずに数値を書いた。CHAT-1218-EKS-04〜07 の4本が同じ型で止まっている。往復は増えていない）
  - 平野さんに案を勧めた後で、未マージの別の系列のブランチが同じ部品を直しているのに気づき、案の一部を外した（EKS-19 の A。往復は増えていない）
- 「Chromium だけで撮り比べて Safari の崩れを逃した」ことは、docs/notes/chat-routines.md「見た目・画面・入力の部品・新しいページ」の WebKit の項（2026-12-22 の申送り〈SRV〉）にもう入っているので、足さない
- 足す規則と、選んだ層（知見 → 選んだ層 → 理由）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 幅で見え方が変わる直しの実機の確かめで、崩れが出ない幅のページを頼むと「OK」が確かめにならない | ガイド文（docs/notes/chat-routines.md「見た目・画面・入力の部品・新しいページ」の、実機・画面での確かめを頼む項）＋ Code の報告（幅ごとの一覧を書かせる、と同じ項に書く） | 計算的センサーにできない（頼むページを選ぶのはチャット側の文面）。Code の報告に「幅ごとに、直す前の崩れが出るページ」を書かせれば、チャット側はそこから選ぶだけになる。項はもうあるので、一句を足す |
| チャット側の clone の手順（`--depth 1`）では cloudflare しか取れず、`git branch -r --no-merged` で未マージの work/ が見えない | ガイド文（docs/notes/chat-routines.md「どの指示でも」の「最初の指示: 関係する issue の本文・コメント、未マージの work/ ブランチ」の項） | 計算的センサーにできない（チャット側の環境）。同じ項に、未マージの work/ と変えるファイルの重なりをチャット側が見るコマンドを1つ書けば足りる。上限のある chat-side-operations.md には足さない |
| 止まる条件に、直す前を測っていない数値を書くと、実物と食い違って止まる・目的と食い違う | ガイド文（docs/notes/chat-routines.md「マージ・クローズ・止まる条件・待機」） | 計算的センサーにできない（指示文の中身）。Code の着手前の確認には「洗い出させる対象と差分の範囲の食い違い」があるが、数値の条件は見ていない。チャット側が書く前に守る規則にする |

- 文面の案（Code が、今の文書の書き方・語〈docs/notes/glossary.md〉に合わせて整えてよい。規則と理由の一句だけにし、事例は archive に書く）:
  1. 実機・画面での確かめを頼む項に足す: 幅で見え方が変わる直しでは、Code の報告に「幅ごとに、直す前の崩れが出るページ」を書かせ、頼むページはそこから選ぶ（崩れが出ない幅のページでは、直っていなくても正しく見える）
  2. 「最初の指示」の項に足す: チャット側の clone は cloudflare しか取らないので、未マージの work/ と変えるファイルの重なりは REST で見る（コマンドは Code が実際に流して確かめたものを1つ書く。例: ブランチの一覧と、ブランチごとの `compare/cloudflare...<ブランチ>` の ahead_by・files。案を平野さんに勧める前にも見る）
  3. 「マージ・クローズ・止まる条件・待機」に足す: 止まる条件・合否の条件に数値を書くのは、直す前の計測値が手元にあるときだけ。無ければ、直す前を Code に測らせ、前後を並べて報告させる（測らずに書いた数値は、実物や直しの目的と食い違う）
- 2 のコマンドは、チャット側の環境（`gh` の REST だけ。git は cloudflare だけの浅い clone）で動く形にする。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」と docs/notes/chat-side-operations.md「作業ログの読み方」の今のコマンドの書き方に合わせる
- チャット側が実物で見たこと（`origin/cloudflare`、2026-12-23 21時台）: docs/notes/chat-routines.md は約 67,650 バイト（上限の検査は無い見込み〈要確認〉。4文書の上限は check-assets.yml）。docs/decisions/operations-reviews.md の最後の節は「2026-12-23（CHAT-1223-PRP-199）」。docs/notes/handover-archive-2026.md に「2026-12-22 の申送り〈SRV〉」の節がある

## 手順
1. **測って、足す。** docs/notes/chat-routines.md の今の大きさと、3つの項の今の文面を確かめる。同じ趣旨の規則がもうあれば足さず、その項を報告に書く。上の3つを、それぞれの項に一句ずつ足す（2 のコマンドは実際に流して、未マージの work/ と重なりが取れることを確かめてから書く）。事例（上の「振り返りの要点」の4つ）は docs/notes/handover-archive-2026.md に「2026-12-23 の申送り〈EKS〉」の節を作って書き、chat-routines.md の規則から節の名前で指す。
2. **記録する。** docs/decisions/operations-reviews.md に「2026-12-23（CHAT-1223-EKS-22）」の節を作り、往復が増えた原因と本数だけを 2,000 バイトまでで書く（書き方は docs/notes/chat-routines.md「申送り」の観点と docs/decisions/README.md）。上の「決定」は、分野のファイル（運用の決定）に README の書き方で書く。
3. **確かめて、止まる。** check-assets の文書の検査（上限・リンク・見出しの参照）が通ることを確かめる。足した3つの文面を、報告にそのまま引用する。冒頭の「マージ:」の行のとおりにする（ガイド文に規則を足す変更なので、条件つき承認では「止めるもの」に当たり、判断待ちで止まる見込み）。

## 止まる条件
- 同じ Chat-Ref のコミットがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。バイト数・節の名前の違いは止まらない）
- 未マージの work/ ブランチが、docs/notes/chat-routines.md の同じ3つの項を変えている（同じファイルの別の項の変更では止まらず、ログに書く）
- 足すと、上限のある4文書（CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md）を変えることになる、または check-assets の文書の検査が通らない
- 2 のコマンドが、REST だけでは書けない・流しても未マージの work/ が取れない（取れた所までを書いて止まる。1 と 3 は足してよい）
- docs/ のほか（コード・生成物・ワークフロー・`.claude/`）を変えないと進められない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。足した3つの文面（そのまま）、足した項の名前、足さなかったものと理由、chat-routines.md の前後の大きさ、operations-reviews.md の節の大きさを書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-22.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md
