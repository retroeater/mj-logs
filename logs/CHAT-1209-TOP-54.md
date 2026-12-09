# CHAT-1209-TOP-54

- 着手日時: 2026-12-09
- 対象issue: #101
- ブランチ: work/1209-top
- 着手時HEAD: bdb6829312

## 指示

【Claude作成】Claude Code 向け指示：新しいトップ（#101）の公開の変更を、重なる3か所を外して作り直し、プレビューで止まる（CHAT-1209-TOP-53 の続き） Chat-Ref: CHAT-1209-TOP-54 マージ: 判断待ちで止まる（cloudflare へはマージしない。チャット側がプレビューを見てから、平野さんにマージの可否を聞く） 貼る時機: CHAT-1209-TOP-53 の中断の後（いつでも） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-top を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。未マージの work/1209-top を続けて使う（CHAT-1209-TOP-53 が着手前の確かめで中断し、成果物がまだ無いため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1209-TOP-53（中断。未マージの work/1209-bks・work/1209-prp-thumb との重なりで止まった）の続き。重なる3か所をこの指示から外して、新しいトップの公開の変更を今の cloudflare から作り直し、プレビューで止まる。外した3か所は、work/1209-bks・work/1209-prp-thumb が cloudflare に入った後に、別の指示で直す。
決定（2026-12-09、平野さん）

* CHAT-1209-TOP-53 の報告の進め方の案のうち (B) を採る: 重なる3か所（楽天のクレジットの span・docs/notes/cloudflare.md の CSP の行・同じ文書の canonical の「付けないページ」「付けているページ」の箇条）をこの指示から外して進め、後の指示に回す
* ほかの決定は CHAT-1209-TOP-53 の指示欄の「決定」のとおり（変えない）

前提（チャット側。平野さんの決定ではない）

* 目的・前提・手順・止まる条件・確かめは、docs/logs/CHAT-1209-TOP-53.md の `## 指示` 欄のとおり。下の「手順」に書いた点だけを変える
* 誕生日の JSON は、CHAT-1209-TOP-53 の指示欄の前提のとおり `top/birthdays.json`・`/top/birthdays.json` のまま置く。`scripts/generate_top_page.py` の `BIRTHDAYS_URL` の「切り替えの指示で `f"/{BIRTHDAYS_NAME}"` にする」のコメントの方を直す（CHAT-1209-TOP-53 の報告の「判断が必要なこと」の3つ目への回答。CHAT-1205-TOP-28 のログの「top/ 配下のデータの置き場所」と同じ扱い）
* CHAT-1209-TOP-53 は、ログと決定だけを cloudflare へ入れている（その報告の「マージ」の行）。docs/decisions/top.md に TOP-53 の「決定」がすでにあれば、重ねて足さない（要確認）
* 重なりの中身は CHAT-1209-TOP-53 のログの `## 経過` と `## 報告`「判断が必要なこと」の (1)〜(3) のとおり

手順

1. docs/logs/CHAT-1209-TOP-53.md の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-TOP-54` を足す。#101 に着手中のコメントを書く。CHAT-1209-TOP-53 の手順1のうち済んでいない確かめ（docs/new-page-checklist.md「段2 公開する」の読み込み、`regenerate-page.yml` の check の手動実行）と、未マージの work/ ブランチとの重なりの確かめ直し（その時点の `git branch -r --no-merged origin/cloudflare`）を行う
2. CHAT-1209-TOP-53 の手順2〜4 を、次の点だけ変えて行う
   * 楽天のクレジットの span の直し（手順3の1つ目）は行わない。`rakuten_credit()` とそのテストの行は変えない
   * docs/notes/cloudflare.md は、CSP の行（消す vendor の glightbox・typed.js に触れる行）と、canonical の「付けないページ」「付けているページ」の箇条を変えない。この文書のほかの箇所に切り替えで直す記述があれば、そこは直す
   * docs/handover.md の「最終更新」は、切り替えの行を足す・直すだけにする（work/1209-bks も同じ箇条を変えているが止まらない。取り込みで衝突したら、両方の行を残して解く）
   * TOP-44・TOP-47 の提案 (a)〜(f) は、CHAT-1209-TOP-53 の指示のとおり入れる。ただし `rakuten_credit()` と同じ行・同じテストの行に当たるものがあれば、その1件を入れずに報告する
3. `## 報告` の「判断が必要なこと」に、この指示から外して後に回したもの（楽天の span・cloudflare.md の CSP の行・canonical の箇条、ほかに外したものがあればそれも）を、直す内容と一緒に並べる

止まる条件

* CHAT-1209-TOP-53 の指示欄の「止まる条件」のとおり。ただし、未マージの work/ ブランチとの重なりは次のとおり読み替える
   * 上の「決定」で外した3か所と、docs/handover.md の「最終更新」の重なりでは止まらない
   * それ以外に、work/1209-bks・work/1209-prp-thumb・ほかの未マージの work/ ブランチ（work/1205-top を除く）が、この指示で変える同じ行・関数・節を変えていたら、重なる箇所だけを外して進め、外したものと理由を報告に書く。公開の切り替えそのもの（`scripts/generate_top_page.py` の出力先・noindex・canonical、`scripts/regenerate.py`、`navbar.js`、`_redirects`、古いトップのファイルの削除、`index.html` の生成）が重なるときだけ止まる
* cloudflare への push はしない（マージしない指示）。ログと決定だけの追いの push は CLAUDE.md「作業ログ」のとおり

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（マージしない）
* 上の「決定」を docs/decisions/top.md に足す
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-TOP-54.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1209-top
- ログ: https://github.com/retroeater/mj/blob/work/1209-top/docs/logs/CHAT-1209-TOP-54.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-top
- 確認用URL: なし
- マージ: 未
- issue: #101
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ba32b3b8）: https://github.com/retroeater/mj-logs/tree/main/guide/ba32b3b8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ba32b3b8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9133c11b.md
