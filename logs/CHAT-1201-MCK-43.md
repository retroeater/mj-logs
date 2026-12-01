# CHAT-1201-MCK-43

- 着手日時: 2026-12-01
- 対象issue: #304
- ブランチ: work/1201-mck
- 着手時HEAD: 436b4d0

## 指示

【Claude作成】Claude Code 向け指示：#304 月次運用チェック（2026-12 の回）の項目を読み出し、Code でできる項目を実施して、画面で見る項目の手順を作る Chat-Ref: CHAT-1201-MCK-43 マージ: ドキュメントのみ（ログ・docs/decisions）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-mck の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-mck を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-mck origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
#304（月次運用チェック）の 2026-12 の回を始める。11月の回（CHAT-1101-MCK-23）と同じ形で、Code が本文の項目と11月の記録を読み出し、Code でできる項目を実施し、残りを「チャット側が平野さんの Chrome で読む手順」にする。#304 への記録（「2026-12 実施」のコメント）は、全項目がそろってから別の指示で書く。
決定（平野さん・各系列のチャット）

* 月次チェックは MCK 系列のチャットだけが行う（2026-10-13 の申送り）
* (13) の Observability: 2026-12 の回は Subscriptions の状態と取り込み量を読むだけにし、解約の確認・手続きはしない（12/2 の【R#298】、OBS のチャットが行う。#304 の本文 (13) の行のとおり）
* (14) Bing Webmaster Tools を毎月の項目にした（2026-11-12、docs/decisions/operations.md「2026-11-12（CHAT-1112-MCK-42）」）

前提（チャット側。平野さんの決定ではない）

* #304 は Open。本文の項目は (1)〜(14)（2026-12-01 にチャット側が REST で本文の見出しを読んだ）。11/12 以降にほかの系列が本文に足した行がある（要確認。コメントで読んだもの）: (13) に Spend limits（$20・Block usage）を見る行（CHAT-1120-CFX-03）、(9) に Search for Agents を見直すきっかけの2点（CHAT-1127-SEO-40）と Zero Trust の Access のアプリケーションの対象（CHAT-1128-CFX-05）
* 11月の値（比べる元）は #304 の「2026-11 実施」のコメント https://github.com/retroeater/mj/issues/304#issuecomment-6551825397 とその追記。(14) の比べる元は 2026-11-12 のコメント https://github.com/retroeater/mj/issues/304#issuecomment-6839097845 （チャット側が読んだ申告値）
* 12月の回で追加で見ること（11/2 の MCK の引継ぎ、CHAT-1102-MCK-40 の申送り）:
   * (13) ビルド1回の所要時間: 11月の基準は約30秒（25〜38秒、1回だけ1分33秒。要確認。「2026-11 実施」のコメントにあるはず）。12月の値を控える。伸びの目安を決めるかは平野さんに聞く（チャット側が行う）
   * Web Analytics: 10/19 夜〜11/1 昼の値が欠けている（CSP の `connect-src` が送信を止めていた。CHAT-1101-MCK-33 で直した）。11月の値は 11/1 以降だけになる。(1) の AI 参照元・(2) Core Web Vitals・(3) のデバイス比率は、11/1 以降で読めるか・前月と比べられるかを書く
   * (9) の監査ログ: 2026-11-02 の変更（ログインメール・連絡先・Minimum TLS 1.2）が監査ログ（`accounts/{id}/logs/audit`）に出ているかを読み、平野さんの申告値を検証済みにする。Code が API で読めないなら、チャット側の画面の手順にする
   * (5) issue の棚卸し: 候補を挙げて止まる2段で行う（判断は平野さん）。#239（11月の (5) で「シートの列の件」と取り違えた。中身を確かめてから候補にする）・#21（平野さんは「まだ決めない」〈11/1〉）・pro/ に関わる issue 10件（#159・#13・#24・#82・#238・#405・#23・#22・#139・#416。#641〈pro/ の公開〉の後にどうなったか）も見る
   * (6) #357 の通知: scripts/ が参照するログを残す決定は、2026-11 の後半に置き換わった（docs/decisions/operations.md の「scripts/・workers/・.github/ のコメントが Chat-Ref を書いているログも消してよい」の行。要確認）。11月の通知の件数と、残っているログを書く
   * #653（Web Analytics の計測の停止を週次で検知する）は Open のまま（2026-12-01 にチャット側が REST で確かめた）。作るか・閾値は平野さんに聞く（チャット側が行う）
* 画面でしか見られない項目は、チャット側が平野さんの Chrome（Claude in Chrome、ログイン済み）で読む。手順は docs/notes/chrome-reading.md と、Cloudflare の照合は docs/notes/cloudflare.md「Chrome からダッシュボードの API を読む」。Code は画面を見られないので、その項目は「どの画面のどこを見るか」の手順にする

手順

1. #304 の state・本文の (1)〜(14) と、「2026-11 実施」のコメントとその追記、11/12 以降のコメントを読み、着手中のコメントを残す（本文・状態・ラベルは変えない）。各項目を表にする: 項目・見る場所（画面の名前と直接開ける URL、または API・ワークフロー）・Code でできるか（できる／チャット側が画面で）・11月の値（比べる項目は、値を全部書く。「略」にしない）
2. Code でできる項目を実施し、結果を表に入れる（例: (4) の 12/1 の run-monthly〈fetch-gsc〉の結果と #304 への robots.txt の差分のコメントの有無、(6) の #357 の11月の通知、Search Console の API で取れるもの、Cloudflare の API で取れる使用量・Synthetic monitoring・監査ログ）。(5) は候補を一覧にして止まる（候補ごとに issue 番号・題・理由・最後の更新日。判断は「判断が必要なこと」へ）。API で見られない項目は理由を書く
3. 残りの項目を「チャット側が平野さんの Chrome で読む手順」としてログに書く（画面の名前・直接開ける URL・見る値・11月の値。前提の「12月の回で追加で見ること」を含める）。11月と比べて大きく変わった値があれば「判断が必要なこと」に書く。決定節を docs/decisions/operations.md に足す（CLAUDE.md「作業ログ」節）

止まる条件

* #304 が Open でない、または他セッションの着手中コメントがあり、その作業がこの回の記録・本文を変えている
* 項目が (1)〜(14) でない（数と見出しを書いて、読み出しだけで止まる）
* 取り込みで docs/decisions/operations.md の末尾への追記どうしが衝突したら両方を残して解き、解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-MCK-43.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 436b4d0d）: https://github.com/retroeater/mj-logs/tree/main/guide/436b4d0d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/436b4d0d.md
