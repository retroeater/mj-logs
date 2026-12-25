# CHAT-1225-LGK-08

- 着手日時: 2026-12-25
- 対象issue: #826
- ブランチ: work/1225-lgk
- 着手時HEAD: a07daa791f

## 指示

【Claude作成】Claude Code 向け指示：「ログ」（log/）のトップの行の順番と見出しを変え、「行きたい」を「ブックマーク」に改める（LGK-07 の続き）
Chat-Ref: CHAT-1225-LGK-08
マージ: 判断待ちで止まる（公開済みのページの見た目が変わるため。平野さんがプレビューを見てから決める）
貼る時機: いつでも（CHAT-1225-LGK-07 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-lgk の push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1225-lgk を続けて使う（LGK-07 の直しのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1225-LGK-07 のプレビューを見た平野さんの直しを入れる（#826 の案18 の続き）。
決定（2026-12-25、平野さん）

* トップの行の順番を変える。変更前: 行きたい → 新着 → 過去の12月25日 → 初出 → 投稿回数の多い店。変更後: ブックマーク → 新着 → 頻出 → 過去の12月25日（日付は見た日）
* 「初出」の行は廃止する（docs/decisions/operations.md の、「新着」の下に「初出」の行を置く 2026-11-17 の決定〈CHAT-1117-LGV-42〉を置き換える）
* 見出し「行きたい」を「ブックマーク」に、「投稿回数の多い店」を「頻出」に変える（「投稿回数の多い店」の見出しを決めた 2026-11-04 の決定を置き換える）

前提（チャット側。平野さんの決定ではない）

* 「頻出」の店の選び方・並び・カードの「○回」、「過去の今日」の行の動きは変えない。見出しと順番だけ
* しおりの印の読み上げの名前も「ブックマーク（店名）」にそろえる。しおりの形・位置・色・動きは LGK-07 のまま
* まだ本番に出ていないので、「行きたい」を表す内部の名前（計測の名前・保存の鍵・class・関数・コメント）も「ブックマーク」に合う名前に変え、古い名前の読み替えは残さない。過去の指示・ログ・決定の文は書き換えない（決定には置き換えの注記を付ける）
* 「初出」だけのためのコード・検査・文書の記述は残さず外す。ほかで使っているものは残す
* 「過去の今日」の行がページの下に移るので、日付が変わったときに行が隠れても、上の行は動かない

手順

1. 上の決定のとおりに直し、log/ を作り直す。「初出」「投稿回数の多い店」「行きたい」を、画面・読み上げ・コード・検査・docs/notes/log-page.md などの今の仕様の文書・ほかのページや llms.txt・AI 検索のデータの文から探し、残すものは理由を書く
2. LGK-07 で確かめた動きのうち、名前と順番を変えたことで変わりうるもの（ブックマークの行の場所取りと CLS、「戻る」で戻った位置、別のタブ、外す）を確かめ直す。390px（Chromium と WebKitGTK）と 360px、明るい・暗い配色で、トップの全体（ブックマーク0店・2店）を撮り、docs/logs/CHAT-1225-LGK-08/ に置く。docs/logs/CHAT-1225-LGK-07/ の画像のフォルダは消し、LGK-07 のログに SHA 付きのリンクを残す
3. CHAT-1225-LGK-07 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1225-LGK-08` を足す。#826 の表の案18 の行と、この決定で変わる行を直す。判断待ちで止まり、プレビューの別名 URL はログに書かず、ターミナルへの最終報告にだけ書く

止まる条件

* 決定・前提に無い見た目を選ぶ必要が出た（仮に作れるものは作り、「判断が必要なこと」に書く）
* 上の決定で説明できない見た目の変化がある（データの更新・日付が変わったことによる違いは除く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 未マージのほかの work/ ブランチが log/ の同じ行・関数を変えていて、着手前に試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない）
* テスト・check-assets が、この変更が原因で落ちて直せない（無関係な失敗は原因を報告に書いて進める）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-LGK-08.md?v=<SHA>）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 915f8f9d）: https://github.com/retroeater/mj-logs/tree/main/guide/915f8f9d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5ac3c648.md
