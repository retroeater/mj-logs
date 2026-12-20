# CHAT-1221-SRV-77

- 着手日時: 2026-12-21
- 対象issue: #775
- ブランチ: work/1221-srv（CHAT-1221-SRV-76 の続き。origin/cloudflare を merge で取り込んだ）
- 着手時HEAD: a04dc4a433（SRV-76 の報告）→ 取り込み 2829481a16

## 指示

【Claude作成】Claude Code 向け指示：SRV-76 の判断への回答を入れる（お気に入りの行の絞り込み・ペアの読み上げ・印は在籍者だけ）
Chat-Ref: CHAT-1221-SRV-77
マージ: 判断待ちで止まる
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1221-srv を続けて使う（CHAT-1221-SRV-76 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-SRV-76 の判断への平野さんの回答を入れる。マージは、受け持ちの各チャットの確かめ（この指示の後にチャット側が伝言で頼む）を経て、別の指示で行う。
決定（2026-12-21、平野さん）
SRV-76 の「判断が必要なこと」への回答:

* トップのお気に入り: A。ケーキは誕生日の行にだけ、輪は今日の予定の行にだけ付ける（その選手のほかの行には付けない。12/23 の行に輪があると、その日に放送があるように読めるため。決定9 も「誕生日の行にケーキ」）
* saikyo/vs のペアの読み上げ: A。読み上げに名前を付ける（「〇〇、今日 放送対局に出演」の形。2人とも当たっても、どちらの選手か分かるように）
* ランキングと saikyo/vs の結果の行で読み上げが名前の前に来ること: A。このまま
* 同じ名前の別人に付きうること: A。ただし、印は連盟プロの在籍者にしか付けない
* 四角いカード（`.mj-saikyo-photo` など）に印が付かないこと: A。このまま（印は丸い写真だけ、の決定どおり）

前提（チャット側。平野さんの決定ではない）

* 「在籍者にしか付けない」の実装は、`pro/marks.json` に載せる slug を在籍者に限る形を基本とする（退会者・他団体の選手は JSON に載らないので、slug が付いていても印は出ない）。あわせて、生成・JS で `data-slug` を足すときに在籍者でない人には付けないかは Code が決めてよい（データの量・既存の #644 の add_pro_slugs との関係で選び、理由を書く）。在籍者の判定は pro/ の生成が今使っている在籍の区分に合わせる（（要確認）退会者・物故者の扱い）
* お気に入りの行の絞り込みは、行の日付（日本時間の今日）と行の種類（誕生日の行・予定の行）で決める。トップの `assets/top.js`（TOP の受け持ち）を変える場合は、差分の要点をログに書く（TOP は差分を待っている）
* 決定は docs/decisions/pros.md の SRV-76 の記録の後に書く

手順

1. #775 に着手のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1221-SRV-76 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SRV-77` を足す。work/1221-srv の HEAD が SRV-76 の報告の後に変わっていないか（報告の後のコミットがログだけか）を確かめる
2. 上の3件（お気に入りの行の絞り込み・ペアの読み上げの名前・印は在籍者だけ）を直し、テストを足して流す（足したテストは、確かめる対象を外すと落ちることを確かめる）。作り直しが要るページを再生成する。上の「決定」を記録する
3. 直した箇所を 390px の明暗で撮り（印の付く状態はデータを差し替えて作ってよい）、印の無いページの撮り比べをやり直す。受け持ちの外のファイルの差分の要点を、SRV-76 の分と合わせて受け持ちごとにログに書き直し（伝言にそのまま使える形で）、判断待ちで止まる

止まる条件

* #775 が閉じている、他セッションの着手中コメントがある
* work/1221-srv に、SRV-76 の報告の後にログのほかのコミットがある
* 在籍者の判定に使える区分が pro/ の生成に無く、新しいデータが要る（変えずに報告する）
* 印の無いページの撮り比べで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出た
* テストが通らない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SRV-77.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0fc3f95f）: https://github.com/retroeater/mj-logs/tree/main/guide/0fc3f95f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0fc3f95f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0fc3f95f.md
