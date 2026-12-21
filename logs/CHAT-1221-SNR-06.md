# CHAT-1221-SNR-06

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr
- 着手時HEAD: 446176518c

## 指示

【Claude作成】Claude Code 向け指示：選手「SNS」ページ（#792）の範囲を X だけにし、YouTube と note を別の issue に分ける（決定の記録と issue の起票だけ）

Chat-Ref: CHAT-1221-SNR-06

マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1221-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
選手「SNS」ページは、今回は X だけを実装する。YouTube と note は別の issue に分け、後日改めて検討する。これまでに調べたこと・決めたことを、分けた先の issue で読める形にしておく。コード・ワークフロー・生成物は変えない。

### 決定（2026-12-21、平野さん）
- 今回は X だけを実装する。YouTube と note は別の issue にして、後日改めて検討する

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 2026-12-19 の YouTube・note についての決定（docs/decisions/sns.md の CHAT-1219-SNR-01・CHAT-1219-SNR-02 の節。YouTube は監査を申請し結果が出るまで「新着」だけを出す、note は「新規開設（仮称）」と「新着記事（RSS）」だけ、など）は取り消しではなく、後日の検討に持ち越す扱いにする。docs/decisions には「2026-12-21 に後日の検討へ持ち越した」と分かる参照を足し、元の節は書き換えない。持ち越しの間、YouTube の監査の申請は行わない
- チャット側の判断: #792 は X のランキングのページの issue として続ける。題と本文を範囲に合わせて直す（題の案:「選手『SNS』ページ（X のランキング）を作る」。実物に合わせて変えてよい）
- チャット側の判断: 起票は YouTube と note で1件ずつ、計2件にする（検討の時期と論点が違うため）。題の案は「選手『SNS』ページに YouTube を足す（新着・ランキング、監査の申請）」「選手『SNS』ページに note を足す（新規開設・新着記事）」
- 2026-12-21 にチャット側が確かめたこと:
  - #792 は open で、題は「選手「SNS」ページ（X・YouTube・note のランキングと新着）を作る」、ラベルは「状況: 待ち」「分野: 自動化」「分野: データ」（REST）
  - docs/decisions/sns.md には CHAT-1219-SNR-01 から CHAT-1221-SNR-05 までの5つの節がある（cloudflare の実物）
- YouTube の issue に書いておく材料（チャット側が調べたこと。出どころを添えて本文に入れる）:
  - CHAT-1219-SNR-01 のログの YouTube の調査の結果（派生の値と30日を超える保存は API Compliance Audit の修正条項の受け入れが条件、対象は 78チャンネル、「新着」は制約なく出せる、など）
  - CHAT-1219-SNR-02 のログの「YouTube Data API の呼び出し箇所」の表
  - 監査の申請フォーム（https://support.google.com/youtube/contact/yt_api_form ）の必須の項目（チャット側が 2026-12-19 に読んだ。保存された写しで取得日は 2026-12-16）: 住所、Google Cloud のプロジェクト番号、プライバシーポリシーの URL と画面（YouTube の節・Google のプライバシーポリシーへのリンク・削除の方針）、トップページの画面、利用規約の文書、「Analytics & Reporting」を選ぶ場合は機能の画面。今のサイトには YouTube API Services について書いたプライバシーポリシーのページが無い（チャット側が 2026-12-19 に mj の実物で確かめた）
  - 用途の説明の英文の下書きは、チャット側が平野さんに渡してある（「SNS申請文の下書き-2026-12-19.md」。リポジトリには無い）
- note の issue に書いておく材料: CHAT-1219-SNR-01 のログの note の調査の結果（RSS は今の robots.txt で許されている、フォロワー数・スキ数は取らない、開設日は RSS に無いので ID を初めて見た日で代える、対象は 205人、既存の連盟公式の RSS の仕組み〈#741〉）

## 手順
1. `docs/decisions/sns.md` に上の「決定」を足し、前提のとおり持ち越しの参照を入れる
2. 起票の前に、同じ目的の issue をクローズ済みも含めて REST の `search/issues` で確かめる（検索語に「YouTube」「note」「SNS」「新着」「監査」を入れる。#741・#740・#275 は本文を読み、重なりを新しい issue の本文に書く）
3. YouTube と note の issue を1件ずつ起票する。本文に、決定（持ち越したもの）・調べたこと（ログへの参照つき）・再開するときに最初に決めること、を分けて書く。ラベルは既存のものから合うものだけを付け、「状況:」は保留に当たるものがあればそれを付ける。合うものが無ければ付けずに報告に書く
4. #792 の題と本文を X だけの範囲に直し、分けた先の issue の番号をコメントに書く（末尾に `Chat-Ref:` の行）。本文は書き換える前の内容を失わないよう、消す部分は分けた先の issue に写してから直す

## 止まる条件
- 前提が食い違う（#792 の状態、docs/decisions/sns.md の節）
- 同じ目的（選手の YouTube または note の新着・ランキング）の open issue がすでにある（その issue は起票せず、見つけた issue を報告して止まる。もう片方は進めてよい）
- #792 に他セッションの着手中コメントがある
- コード・ワークフロー・生成物・ガイド文書の規則を変える必要が出た（変えずに報告する。変わるのは docs/logs と docs/decisions だけ）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-06.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f5ba62d5）: https://github.com/retroeater/mj-logs/tree/main/guide/f5ba62d5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f5ba62d5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
