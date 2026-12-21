# CHAT-1221-ACF-63

- 着手日時: 2026-12-21
- 対象issue: #475
- ブランチ: work/1221-acf-475
- 着手時HEAD: 0fc0533763

## 指示

【Claude作成】Claude Code 向け指示：#475 の未登録の名前「三浦智博 浜野太陽」の元の行を確かめ、直し方の案を #475 にコメントする（LVP の系列へ渡す）
Chat-Ref: CHAT-1221-ACF-63
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-acf-475 を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-acf-475 の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-acf-475 を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-21 04:05 JST の #475 の bot のコメント（run 50666648885）に、未登録の名前「三浦智博 浜野太陽(1行)」が出た。直すのは担当の LVP の系列に任せるので、ここでは元の行を確かめて事実と直し方の案を #475 に残すだけにする。コードとシートは変えない。
決定（2026-12-21、平野さん）

* #475 の未解決の2件（「三浦智博 浜野太陽」と「連盟プロ以外」799行 エドウィン）の直しは、担当の LVP の系列に任せる（チャットで示した案 A）。ACF の系列は直しの指示を出さない
* 「三浦智博 浜野太陽」は「別名」に足さない（1つの名前を2人に分けられないため。チャットで示した推奨を平野さんが選んだ）

前提（チャット側。平野さんの決定ではない）

* チャット側の見立て: 2人の名前が空白でつながったまま1つの名前として抜き出された。三浦智博・浜野太陽はどちらも「プロ」に登録済みの連盟プロ（要確認）
* チャット側の直し方の案（LVP の系列が決める）: (a) 元の概要欄が区切り（「・」「、」など）を欠いた1本だけの書き間違いなら、規則は変えずにその1本だけを扱う、(b) 同じ形が今後も出うるなら、`scripts/lib/live_extract.py` で空白で区切った両方が登録済みの名前のときに2人に分ける（テスト1本つき）
* エドウィン（799行）は、2026-12-20 の CHAT-1220-MGO-01 のコメントが #475 で既に依頼済み（`scripts/check_unused_names.py` が「JWRC」「WRCR」を読んでいない読み漏れ。決まるまで行を消さない）。この指示では重ねて依頼しない

手順

1. #475 に着手中のコメントを書く（本文・状態・ラベルは変えない）。run 50666648885 のログと、取り込みの元のデータ（docs/notes/live-channel-write.md「7. 毎日の取り込み」の層1）から、「三浦智博 浜野太陽」が抜き出された動画（題・URL・日付）と、概要欄の元の行を探して引用する。三浦智博・浜野太陽が「プロ」に登録されているかを読む
2. 元の行で2人の間の区切りがどうなっているか（空白だけ・全角空白・区切りの欠け など）と、同じ形（登録済みの名前2つが空白でつながる）の行がほかの動画の概要欄にもあるかを、件数と名前の一覧で書く。`live_extract.py` のどの規則でつながったかを関数名で書く
3. #475 に、手順1・2の事実と上の直し方の案 (a)(b) を、「LVP の系列へ。直しはそちらで決める」と書いてコメントする

止まる条件

* 他のセッションの着手中のコメントが #475 にある
* 手順1で、元の行が見つからない（探した先と結果を書いて止まる）
* 三浦智博・浜野太陽のどちらかが「プロ」に無い（見立てが違うので、事実だけ書いて止まる）
* docs/logs/・docs/decisions/ の外のファイルを変える必要が出た
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* 決定を docs/decisions/ の分野のファイルに記録する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-ACF-63.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dbd69b47）: https://github.com/retroeater/mj-logs/tree/main/guide/dbd69b47

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dbd69b47/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eea34e83.md
