# CHAT-1205-PRP-90

- 着手日時: 2026-12-05
- 対象issue: #641・#560
- ブランチ: work/1205-prp-641
- 着手時HEAD: 8efbaa0d1

## 指示

【Claude作成】Claude Code 向け指示：#641 の「公開後の確かめ」を、証跡のある項目だけ済みにし、#560 と親の issue にコメントする Chat-Ref: CHAT-1205-PRP-90 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: CHAT-1205-PRP-89 の完了の後（同じセッションに続けて貼ってよい） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-641 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-prp-641 を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-641 origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開（#641、2026-12-05、公開の SHA 295f0b6c5）の本文「公開後の確かめ」のチェックボックスを、証跡のある項目だけ済みにする。まだ済んでいない #560 へのコメントと、親の issue・作った issue への公開日のコメントを書く。
決定（2026-12-05、平野さん）

* 平野さんの手作業の結果（チャットに送られたスクリーンショット）:
   * Search Console で `https://ryoei.pro/sitemap.xml` を再送信し「成功しました」（22:49）
   * `https://ryoei.pro/pro/` の URL 検査は「URL は Google に登録されています」「ページはインデックスに登録済みです」「HTTPS で配信されています」（22:49）
   * X の投稿画面で `https://ryoei.pro/pro/` のカードに「連盟プロ」の画像（ryoei.pro の文字つき）と「連盟プロ | 日本プロ麻雀連盟 | ryoei.pro」が出た（22:51）
   * LINE で同じ URL のカードに「連盟プロ | 日本プロ麻雀連盟 | ry…」・説明文「日本プロ麻雀連盟の麻雀プロ1,098名の一覧。名前・所属・入会期・…」・画像が出た（22:51）

前提（チャット側。平野さんの決定ではない）

* #641 の本文「公開後の確かめ」の9項目（2026-12-05 21:50 ごろにチャット側が REST で読んだもの）: Workers Builds の check-run／本番の HTML（200・noindex 無し・canonical・navbar・サイトマップ・llms.txt・`_redirects`・Worker の転送）／X と LINE のカード／平野さんの実機（navbar から開けて崩れていない）／Search Console の再送信と URL 検査／#560 へのコメント／親の issue・作る issue への公開日のコメント／X の告知と告知動画／E8（転送を入れた数週間後に旧 `jpml_pros.html` を1件 URL 検査）
* check-run・本番の HTML・転送は、CHAT-1205-PRP-74（公開のマージ）・CHAT-1205-PRP-78（P1 の確かめ）のログで確かめた可能性がある（要確認。ログの `## 経過`・`## 報告` に確かめた跡があれば、それを証跡にする）
* 平野さんの実機の項目は、チャットではまだ確かめていない。X の告知と告知動画は、ほかのタスクがすべて済んだ後に行う（2026-12-05、平野さん）。E8 は数週間後（チャット側がカレンダーに 2026-12-26 の予定を作る）
* 親の issue は #219（公開の日に閉じた）と #296（新サイト）のどちらか、または本文に書かれた親（要確認。#641 の本文・関係の issue の本文で確かめる）

手順

1. #641 の本文と、CHAT-1205-PRP-74・PRP-78 のログを読み、9項目それぞれに証跡（ログの節・平野さんのスクリーンショット〈上の決定〉）があるかを表にしてログの `## 経過` に書く。証跡のある項目だけ本文のチェックボックスを済みにする（本文のほかの所は変えない）。済みにした項目ごとに証跡を1行で書いたコメントを #641 に付ける（Search Console・X・LINE は上の決定の文から引用）
2. #560 のコメントの項目: #560 を読み、まだ書いていなければ、pro/ の公開で「きっかけが来た」ことを公開の日と SHA を添えて #560 にコメントする（本文・状態・ラベルは変えない）。親の issue・作った issue（#641 の本文と関係の issue で特定する）にまだ公開日のコメントが無ければ、公開した日（2026-12-05）とマージの SHA（295f0b6c5）を書く。済みになったら #641 の該当のチェックボックスも済みにする
3. 証跡の無い項目（平野さんの実機・X の告知と告知動画・E8 など）は済みにせず、`## 報告` の「判断が必要なこと」に一覧で書く。#641 は閉じない

止まる条件

* #641 の本文の「公開後の確かめ」が上の9項目と違う（足された・消された）。違いを報告に書き、手順1は今の本文の項目で進めてよい
* 親の issue を特定できない（コメントせずに候補を報告に書く）
* #641・#560 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（変わるのは docs/logs と docs/decisions だけ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-90.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている（貼られた指示文は冒頭の雛形の行と「目的」〜「止まる条件」の見出しが1行に詰まった形で届いた。そのまま写した）。origin/work/1205-prp-641 は無い → `git checkout -b work/1205-prp-641 origin/cloudflare`（8efbaa0d1）

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-641
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-641/docs/logs/CHAT-1205-PRP-90.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #641・#560
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4cae4d29）: https://github.com/retroeater/mj-logs/tree/main/guide/4cae4d29

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4cae4d29/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
