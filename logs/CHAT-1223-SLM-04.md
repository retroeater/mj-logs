# CHAT-1223-SLM-04

- 着手日時: 2026-12-23
- 対象issue: #304
- ブランチ: work/1223-slm
- 着手時HEAD: b3581e1362

## 指示

【Claude作成】Claude Code 向け指示：月次チェック（#304）に、全サービスの費用を1つの表にまとめる項目を足す
Chat-Ref: CHAT-1223-SLM-04
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-slm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-slm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-slm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
ryoei.pro の運用にかかる費用は GitHub・Cloudflare・Claude・X・Google の画面に分かれていて、合計と前月からの増え方が見えない。月に1回、1つの表で見られるようにする。
決定（2026-12-23、平野さん）

* 費用の改善案の案12「費用を月1回、1つの表にまとめる」（採用の決定は docs/decisions/automation.md の CHAT-1222-SLM-01 の節）の指示文を作り、実装に進む。平野さんに示した中身は「GitHub、Cloudflare、Claude、X、Google の合計と上限を #304 に載せる」

前提（チャット側。平野さんの決定ではない）

* 2026-12-23 11:55 JST に確かめた事実: #304 は open で、項目は (1)〜(17)。(13) が Cloudflare の Workers Paid の使用量、(15) が GitHub Actions の前月の請求額を見ているが、全サービスの合計を出す項目は無い。「費用」「コスト」「請求」を題に含む issue は0件
* チャット側の判断（仮置き。変えるときは #304 の本文を直すだけの形にする）:
   * 仕組み（スクリプト・ワークフロー・鍵）は足さず、#304 の月次の項目として末尾に足す。額の多くは画面でしか確かめておらず、請求を読む鍵を増やさないため。番号は末尾の次（今なら (18)）にし、既存の番号は動かさない
   * 担当は今までどおり MCK の系列。初回は 2027-01 の回で、2026-12 分を書く。表はその月の「YYYY-MM 実施」のコメントに書く
   * (13)・(15) で読んだ値は読み直さずに写す
   * 表の列: サービス／対象の期間／固定費／従量の使用額／クレジット・無料の分／実際の支払い／前月との差／上限（止まる額・知らせの額）。最後に合計の行を置く（合計は「実際の支払い」の列）。単位は USD にそろえ、円で請求されるものは額と換算の率を添える
   * 表の行: GitHub Pro／GitHub Actions／Cloudflare のゾーン Pro／Cloudflare Workers Paid と超過分（Builds・Observability を含む）／ドメイン ryoei.pro（年額を12で割る）／Claude API（ワークスペースごとの使用額と、組織の合計）／X API／Google Maps Platform（Places API）
   * Claude の定額プランは ryoei.pro のほかにも使うので、合計に入れず、表の下に参考として1行書く
   * Claude API は「使用額」と「クレジットで払った分」を分けて書く。クレジットの残りと失効の日も書く
   * 請求の期間がサービスごとに違うとき（Cloudflare は月の途中で区切られる）は、暦の月に直さず、その期間を書く
   * 判断の基準は置かない。前月より $10 以上増えた行だけ、理由を1行書く
   * 読めない額は空欄にせず「未確認」と書き、合計にも「未確認あり」と添える
* 公開の mj-logs に出るため、実際の請求額・残高・アカウントの識別子はログに書かず、#304 のコメントにだけ書く（既に公開のログにある上限や単価は書いてよい）

手順

1. #304 の本文と 2026-12-01 より後のコメントを読み、ほかの系列が本文を編集中でないこと、費用の表の項目がまだ無いことを確かめて、着手中コメントを残す（この issue の作業は本文に項目を足すことだけで、月次の確認そのものは行わない）。各サービスの額・上限・画面の場所を docs/notes（github-actions.md・cloudflare.md・credentials.md・ask-worker.md・google-cloud.md・sns-book.md など）と docs/decisions から拾い、上の「表の行」に漏れているもの・もう払っていないものが無いかを確かめる
2. #304 の本文に項目を足す。書くのは、目的・表のひな形（Markdown。空の表）・行ごとの読む画面（docs に載っている URL だけを書き、載っていないものは「画面の場所: 初回に確かめて書く」とする）・上の書き方の決まり・初回の時期。(13)・(15) には「額は (18) の表に写す」の1行だけを足す。ほかの項目は変えない。直す前の本文を控え、直した後に REST で取り直して、差が予定した行だけであることを確かめる
3. #304 に、足した項目の要点をコメントする（MCK のチャットは 2026-12-23 以降のコメントを1月の回の始めに読む）。決定を docs/decisions/automation.md に記録し、ログと一緒にマージする

報告には、足した項目の全文と、画面の場所が docs に無かったサービスの一覧を書く。額そのものは書かない。
止まる条件

* #304 に他セッションの着手中コメントがある、または費用の表の項目・同じ論点の issue・未マージの work/ ブランチがすでにある
* 手順2の直前に取り直した本文が、手順1で読んだ本文と違う（ほかの系列が直した。取り直した本文の上に項目を足して進めてよいが、番号が重なるときは次の番号にする。足す場所が分からないときだけ止まる）
* スクリプト・ワークフロー・鍵を足さないと項目が成り立たないと分かった
* リポジトリの差分が docs/decisions/・docs/logs/ のほかに出た（docs/notes の記述と実物の食い違いは直さずに報告に書く）
* origin/cloudflare の取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SLM-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 04682099）: https://github.com/retroeater/mj-logs/tree/main/guide/04682099

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/04682099/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/994aeef7.md
