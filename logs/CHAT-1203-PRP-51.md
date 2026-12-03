# CHAT-1203-PRP-51

- 着手日時: 2026-12-03
- 対象issue: なし
- ブランチ: work/1203-prp
- 着手時HEAD: ec1f8c0a0

## 指示

【Claude作成】Claude Code 向け指示：PRP のチャットの申送り（振り返りの知見を、チャット側の手順に2行足す。docs のみ）
Chat-Ref: CHAT-1203-PRP-51
マージ: ドキュメントのみなので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1203-PRP-50 とは別のブランチ。順番はどちらが先でもよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/1203-prp〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1203-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
PRP のチャット（2026-12-01〜03）の振り返りで出た知見のうち、手順に落とせる2つを、チャット側の文書に規則として足す。事例は archive へ。

### 決定（2026-12-03、平野さん）
- PRP-49 の結果を受け取ったら振り返りを行い、申送りを書いて新しいチャットへ引き継ぐ
- 包括的なレビュー（Fable 5.2）の指摘 A1〜A4（公開の線を決める・公開に固有でない変更を公開のブランチに積まない・ほかの系列が作業中のファイルへの着手を待つ・レビューだけの指示を先に出す）を採る

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 平野さんが見本（会話の中の図・添付の見本ファイル）を見て決めた見た目を、指示文に言葉の要約だけで書いたため、できた物が見本と違った（年表: 昇級の拾い方・色の丸・大会の札・「もっと見る」の範囲。2026-12-03、PRP-48） | ガイド文（`docs/notes/chat-routines.md`「指示の種類ごとの確かめ」か、`docs/notes/chat-side-operations.md`「指示文の書き方・渡し方」のうち、今の内容に合う方） | チャット側が指示文を書くときの行為で、Code からは見本が読めない。テスト・hook で確かめられない。Code 側の推論的センサー（「見本に基づく」と書かれた見た目の指示に見本の中身が無ければ止まる）も考えたが、見本に基づくかどうかを Code は知りえない |
| 「今回の範囲に入れるか」を多数の項目で1件ずつ聞いたとき、入れると決めた分の合計（指示の本数・ほかの系列への波及）を示さなかったため、範囲が広がり続けた（棚卸し29件のうち約20件を「今回」に。2026-12-03、PRP-47 の後） | ガイド文（同上。振り返り・一問一答の進め方の近く） | チャット側の聞き方の手順。機械では数えられない（決定はチャットの中にある） |

- 足す規則の文面の案（実物の書き方に合わせて直してよい。規則だけを書き、事例は `docs/notes/handover-archive-2026.md` へ）:
  - 「平野さんが見本（図・見本のファイル）を見て決めた見た目を指示に入れるときは、見本の中身（行の例・色・札・並び・開く範囲）を指示文の『前提』に書き写す。言葉の要約だけにしない（Code は会話の中の見本を読めない）」
  - 「範囲に入れるかを複数の項目で1件ずつ聞くときは、最初と、入れると決めた分が3件増えるごとに、入れると決めた分の一覧と指示の本数の見込み・ほかの系列の持ち物に及ぶものを示す」
- 追記先の残り容量を測る（`check-assets.yml` の上限と警告域。作業ブランチの上で測る）。警告域に入るなら、足す前に報告して止まる
- 同じ趣旨の記述が既にあれば、足さずに既存の記述を置き換え・拡張する（処理を報告に書く）
- 守られなかった前回の約束（2026-12-01 の CHAT-1201-PRP-40 の節「推奨の根拠にした事実は、問いの前に確かめる」）: このチャットで6回破った（古い issue の文面を今の状態として問いに書いた）。規則は足さず、事実として `docs/decisions/operations.md` のこの指示の節に1行残す（約束が過剰だったのではなく、守る手順が無かった。次の PRP のチャットは「今の状態」を書く前に REST・Chrome で実物を見る、と引継ぎ文に書いた）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する
2. 追記先の今の内容を読み、残り容量を測り、上の2つの規則を足す（事例は archive へ）
3. `docs/decisions/operations.md` に 2026-12-03（CHAT-1203-PRP-51）の節を足す（上の「決定」と、守られなかった約束の1行）

## 止まる条件
- 同じ論点の open issue がある
- 追記先と矛盾していて、どちらが正か判断が要る
- 追記で警告域に入る
- docs（`docs/decisions/` を含む）のほかに変更が要ると分かった
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-51.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子確認: `CHAT-1203-PRP-51` のコミット・ログは全ブランチに無し
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はすべてあり
- 0. 指示欄の末尾は指示文の最後の行と一致
- 作業ブランチ: ローカルに work/1203-prp は無く、リモートの `origin/work/1203-prp` は cloudflare の祖先（マージ済み）→ `git checkout -b work/1203-prp origin/cloudflare`

- 手順1: 同じ論点の issue を検索した（`search/issues` で「見本 指示文」「見本 書き写す」「範囲 一問一答」「範囲に入れる 本数」「一件ずつ 範囲 広がる」、`is:issue`・クローズ済みを含む）。当たったのは #492（ガイド文書の事後処理の検討順。open）・#390・#298 などで、同じ論点のものは無い
- 手順2: 追記先は `docs/notes/chat-routines.md`「指示の種類ごとの確かめ」（指示文の書き方・渡し方の場面ごとの項目が並ぶ節で、今の内容に合う。`docs/notes/chat-side-operations.md` は 22,255バイトで警告域〈25,600〉に近く純増も検査されるため使わなかった。chat-routines.md には上限・警告域が無い。`check-assets.yml` が測る4文書〈CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md〉は変えていない）
  - 見本の規則は「一覧の行の形（表・面の行・検索の結果）を決める指示」の項目の直後、範囲の聞き方の規則は「枠・上限・優先順位を決める案」（平野さんに出す前に数を添える項目）の直後に、それぞれ1項目として足した。文面は指示の案のまま（項目の頭に場面を書く節の形に合わせた）
  - 同じ趣旨の既存の記述: `docs/notes/design.md`「7. チャット側の決め方」の「規則から決めた値も、実装の前にその値を含めた見本を見せる」は、見本を作って見せる側の規則で、今回の「見本を見て決めたら中身を指示に写す」とは向きが違うので、置き換えずに足した
  - 事例は `docs/notes/handover-archive-2026.md` に「docs/notes/chat-routines.md の見本と範囲の聞き方の規則の事例（2026-12-03 の申送り、CHAT-1203-PRP-51）」の節として足した（年表の見本の要約・棚卸し29件のうち約20件）
- 手順3: `docs/decisions/operations.md` に 2026-12-03（CHAT-1203-PRP-51）の節（決定2行・申送り・守られなかった約束の1行）を足した
- コミット: f78c4d668。`git diff --name-only origin/cloudflare...HEAD` は docs/ の4ファイルだけ。`python3 scripts/check_asset_limits.py` は全項目 OK

- マージ: `git push origin work/1203-prp:cloudflare`（push の直前に再 fetch し、`origin/cloudflare` が HEAD の祖先であることを確かめた）。範囲 `ec1f8c0a0..fba05402b`
## 報告

- 状態: 完了
- ブランチ: work/1203-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1203-PRP-51.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1203-prp
- 確認用URL: なし（docs のみ）
- マージ: 済（fba05402b。範囲 ec1f8c0a0..fba05402b）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj aedf34f9）: https://github.com/retroeater/mj-logs/tree/main/guide/aedf34f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/aedf34f9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00c214b7.md
