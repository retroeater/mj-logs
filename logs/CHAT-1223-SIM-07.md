# CHAT-1223-SIM-07

- 着手日時: 2026-12-23（JST）
- 対象issue: #601
- ブランチ: work/1223-sim-cred
- 着手時HEAD: 4c887ce55e

## 指示

【Claude作成】Claude Code 向け指示：認証情報の台帳を docs/notes/credentials.md に作り、コードが使う鍵の名前と自動で照合する

Chat-Ref: CHAT-1223-SIM-07

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-sim-cred を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-sim-cred の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-sim-cred を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
#601 のコメントに散らばっている認証情報の一覧を、今の状態の分かる1つの文書にまとめる。コードで使う鍵が台帳から漏れたら検査で気づけるようにし、漏えいのときにすぐ失効できるようにする。

### 決定（2026-12-23、平野さん）
- 認証情報の台帳（#601）は、mj の docs/notes/credentials.md に置く。値は書かない
- 台帳に、鍵ごとの「失効のしかた」も入れる（どの画面で無効にし、作り直した後にどこを入れ替え、何を動かして直ったと確かめるか）。実際に鍵を止めてみる練習はしない

### 前提（チャット側。平野さんの決定ではない）
- 期限を項目に含めること・棚卸しは四半期に1回であることは決定済み（docs/decisions/security.md の #601 の行）
- docs/notes の新しい文書は、公開の mj-logs に写らない（CHAT-1223-SIM-05 で、写すのは `scripts/sync_guides.py` の `ALLOWED_PATHS` の11個だけになった）
- 材料は #601 の本文とコメント全部、docs/notes の各文書、ワークフローと `workers/` の実物。食い違えば実物を正とする
- 載せる範囲: GitHub Actions の Secret、Worker の Secret、mj-logs の Secret、それぞれの元になるトークン・サービスアカウント・API キー、Workers Builds が使う Cloudflare のトークン
- 項目の案: 名前、種類、置き場所、使う所、対象と権限の範囲、期限、失効のしかた、最後に確かめた日と根拠（実物か申告値か）。分からない欄は推測で埋めず「未確認」と書く
- 単発の用途の Claude API の鍵（名前の末尾が ONEOFF）は残す（2026-12-22 の平野さんの回答）
- Codespaces のシークレットと classic のトークンが残っているかは、平野さんが画面で確かめている途中。台帳には「確認中」と書く
- 新しい文書なので、docs/handover.md の関連文書の表に1行足す（`test_handover_notes_table.py` が確かめる）

## 手順
1. #601 に着手中のコメントを書き、材料を集めて docs/notes/credentials.md を作る。失効のしかたは、既にある手順の文書があれば参照にし、画面の場所は公式の文書で確かめる（確かめられなければ「未確認」）。
2. 台帳と実物を照合するテストを `scripts/tests/` に足す。ワークフロー・composite action・Worker のコードが使う Secret の名前が台帳に無いとき、台帳にあるのに使う所が無いとき（理由を台帳に書いたものを除く）に落ちるようにする。1つ抜くと落ちることも確かめる。mj-logs の Secret のように mj から読めないものは、対象外と台帳に書く。
3. docs/notes/security.md など、「鍵の一覧は #601」と書いている今の説明を台帳への参照に直す。#601 に、一覧の正が台帳に移ったことと、四半期の棚卸しで判断する残りの項目をコメントし、本文の置き場所の論点を決定に直す。#601 は閉じない（棚卸しで判断する項目が残るため）。

## 止まる条件
- 前提が食い違う、#601 に他セッションの着手中コメントがある
- 鍵の値、または値の一部が、材料の中で見つかった（値を写さずに止まり、場所だけを報告する）
- 差分が、台帳・テスト・台帳を指す docs（docs/handover.md・docs/decisions を含む）・ログのほかに出る
- 未マージの work/ ブランチが、直す文書の同じ行・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる所だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
- cloudflare の取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- **ログは公開の mj-logs に写るので、台帳の中身（鍵の名前・権限・期限の一覧）はログに書かない。** ログには件数、「未確認」の件数と、平野さんが画面で確かめれば埋まる件数だけを書き、どれのことかは台帳を指す
- 台帳にも、サービスアカウントのメールアドレス・プロジェクト ID・シートの ID と URL は書かない
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット0件、`work/1223-sim-cred` は無し。ログを先に push した。#601 は open で、他セッションの着手中コメントは完了済みの1件だけ。着手中コメントを付けた。雛形の行の欠けは無し
- 前提の確かめ: #601 の本文とコメント14件に、鍵の値の形の当たりは0件。古いコメントと実物の違いは、後から足した鍵の分だけで、実物を正にした
- 未マージの `work/` との重なり: 直した行・節が重なるものは無し（1本が docs/handover.md 6章の表の別の行を足している）
- 作ったもの
  - `docs/notes/credentials.md`: 登録してある Secret 22行（うち照合するのは21行）、元の鍵21行、鍵ごとの失効のしかた。中身はここに書かない
  - `scripts/tests/test_credentials_ledger.py`: コードが使う Secret 名（ワークフロー・composite action・Worker）と台帳の過不足、名前を読めない書き方の検出
  - 「鍵の一覧は #601」と書いていた docs 4つを台帳への参照に直し、handover.md 6章に1行、決定を `docs/decisions/security.md` に足した
- 「未確認」の欄: 20件。うち平野さんが画面で確かめれば埋まるもの17件。ほかに「確認中」2件。どれのことかは台帳の「未確認（画面）」「確認中」の印
- 照合テストの確かめ: 台帳から1行抜く（Actions・Worker）、名前を変える、使う行だけを消す、のどれでも落ちた
- 失効の画面は公式の文書で確かめ、確かめられない所は「未確認」にした。鍵の作り直し・無効化はしていない

### 自己レビュー

| 回 | 要修正 | 任意 | 対応 |
|---|---|---|---|
| 1 | 5 | 5 | 要修正は全部直した（確かめの手動実行の副作用3、合否の見分け方1、security.md の基準の文を元に戻す1〈書き過ぎ〉）。任意は3件を直し、2件（行末のコメント、今の実物に無い Worker の書き方）は直さない |
| 2 | 1 | 0 | 1回目の直しで入った抜け（名前を変えて渡す Secret を見落とす）を直した |
| 追加の1回 | 0 | 0 | 2回目の直しの差分だけ |

### 検査とマージ

- 全テスト: Python 3991件・JS 427件が通った
- check-assets: run 51143255648（success、3781ae0d67）
- マージ: `433ecbd6cf..3781ae0d67` を cloudflare へ push した。差分は台帳・テスト・docs 4つ・決定・ログだけ
- #601: 本文の置き場所の論点を決定に直し、一覧の正が台帳に移ったことと残りの項目をコメントした。閉じていない

## 報告

- 状態: 完了
- ブランチ: work/1223-sim-cred
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SIM-07.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-sim-cred
- 確認用URL: なし（公開ページは変わらない）
- マージ: 済（3781ae0d67。範囲 `433ecbd6cf..3781ae0d67`）
- issue: #601（一覧の正を台帳に移した。開いたまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 台帳の「未確認」20件。うち17件は平野さんが画面で見れば埋まる（`docs/notes/credentials.md` の「未確認（画面）」）。「確認中」2件も同じ。次の四半期の棚卸しでよい
  - 失効の手順は、実際に鍵を止めては試していない（決定どおり）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3dfa696a）: https://github.com/retroeater/mj-logs/tree/main/guide/3dfa696a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3dfa696a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
