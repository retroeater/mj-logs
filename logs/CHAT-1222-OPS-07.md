# CHAT-1222-OPS-07

- 着手日時: 2026-12-22
- 対象issue: なし
- ブランチ: work/1222-ops-switch
- 着手時HEAD: d7dc758733

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1222-OPS-06 の判断待ちへの回答（案1）で、道場部ゲストを Opus 5.6 に・X の投稿の変換を Sonnet 5.6 に切り替える

Chat-Ref: CHAT-1222-OPS-07

マージ: 承認済み（チャットで）

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-ops-switch を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-ops-switch の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-ops-switch を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1222-OPS-06（docs/logs/CHAT-1222-OPS-06.md。コードを変える前に判断待ちで止まった）の続き。同じ切り替え（(ア) scripts/lib/dojo_guest.py を `claude-opus-5-6` に、(ウ) scripts/convert_x_posts.py の既定を `claude-sonnet-5-6` に、`schema_enforcement_failed` の扱いを足す）を、判断待ちへの回答を入れて最後まで行う。

### 決定（2026-12-22、平野さん）
- OPS-06 の判断待ちへの回答: 案1。X の投稿の変換で Claude の応答が使えなかった投稿（拒否・`max_tokens`・JSON でない）を判定「不明」の行として【2】に書く今の扱いは変えず、`schema_enforcement_failed` も同じ扱いにして、(ア)(ウ) の切り替えを進める（`schema_enforcement_failed` の投稿を書かずに次の実行で変換し直す案2・(ウ) を見送る案3 は採らない）
- マージの条件に1つ足す: Claude API がエラーを返したとき（400 などの例外。全件が失敗する場合）に、「不明」の行を【2】に書かずに実行が止まること。書いてしまう作りなら、マージせずに止まる
- OPS-06 の決定（(ア)(ウ) だけ切り替える・試しの費用は合計 $0.5 まで・(ウ) の実際の呼び出しは明朝 04:00 JST の定期実行で確かめる・条件を満たせば差分を見ずにマージしてよい・記事からの取り入れ方）はそのまま

### 前提（チャット側。平野さんの決定ではない）
- OPS-06 の `## 報告`（mj-logs の logs/CHAT-1222-OPS-06.md で読んだ）: 応答が使えなかった投稿は判定「不明」の行として【2】に書かれ、次の実行では変換し直されない。失敗した投稿は毎朝の #679 に理由つきで出る。過去 64回・3,764行でこの失敗は見つかっていない。OPS-06 の指示の前提「未変換の投稿は次の実行でまた対象になる」は、応答が使えなかった投稿については誤りだった
- API が例外を返したときの動き（行を書くか、止まるか）は、OPS-06 の報告に無く（要確認）
- チャット側の判断: 手順・止まる条件・差分の範囲・報告に書く実測は、OPS-06 の指示（docs/logs/CHAT-1222-OPS-06.md の `## 指示`）の手順1〜3・「止まる条件」・「完了条件」をそのまま使い、下の「手順」の違いだけを上書きする（同じ文面を2か所に書かないため）。作業ブランチは OPS-06 の work/1222-ops-models ではなく、この指示の work/1222-ops-switch を使う

## 手順
1. docs/logs/CHAT-1222-OPS-06.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1222-OPS-07` を足し、「判断が必要なこと」に回答（案1、2026-12-22）を書き足す。
2. OPS-06 の指示の手順1・2を行う。違いは次の2点。
   - 手順2の終わりの「変換に失敗した投稿が次の実行でまた対象になるかを確かめ、ならないなら止まる」は行わない（OPS-06 で確かめ済み）。`schema_enforcement_failed` は、`convert()` では「不明」の行になる失敗の理由として返し（理由の語は今の理由と区別できるものにする）、#679 と実行サマリの「理由」に出ることをテストで確かめる
   - Claude API が例外を返したとき（`create` が 400 などを投げたとき）の今の動きを、開いた関数名と行番号つきでログに書く。「不明」の行を書かずに実行が失敗で終わるなら、その動きを確かめる検査が無ければ1本足す（動きは変えない）。「不明」の行を書いてしまう作りなら、直さずに「判断が必要なこと」に書いて、マージせずに止まる
3. OPS-06 の指示の手順3（テスト・自己レビュー・(ア) の `apply` なしの手動実行・(ウ) の dry-run の手動実行・実測の記録・マージ）を行う。

## 止まる条件
- OPS-06 の指示の「止まる条件」のすべて（差分の範囲の行の作業ブランチ名は、この指示のものに読み替える）
- Claude API が例外を返したときに「不明」の行を【2】に書いてしまう作りだった（手順2）
- OPS-06 の指示の文面を読めない・この指示と食い違って進め方を決められない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（「未確認の項目」に、(ウ) の Sonnet 5.6 の実際の呼び出しは明朝 04:00 JST の run-daily の xconvert で確かめることを書く。手順3の実測の数字と、API が例外を返したときの動きは `## 報告` にも書く）
- マージは冒頭の「マージ:」の行のとおり（止まる条件に当たったらマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-OPS-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d7dc7587）: https://github.com/retroeater/mj-logs/tree/main/guide/d7dc7587

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d7dc7587/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/74478906.md
