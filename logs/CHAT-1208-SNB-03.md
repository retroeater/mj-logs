# CHAT-1208-SNB-03

- 着手日時: 2026-12-08
- 対象issue: #724
- ブランチ: work/1208-snb
- 着手時HEAD: 7ee18d9796

## 指示

【Claude作成】Claude Code 向け指示：【2】の4人分の反映を確かめ、区分2の残りと区分1（連盟プロ）を Haiku 5.5 で回す
Chat-Ref: CHAT-1208-SNB-03
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（コードは変えない。変わるのはログと docs/decisions だけ）
貼る時機: 平野さんが Console でワークスペース ryoei-pro-oneoff の月の支出上限を上げた後（チャットで平野さんが伝えた後に貼る。Code からは確かめられないので、上限に当たったら下の「止まる条件」で止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-SNB-02（#724）の判断待ちへの回答。平野さんが【2】に入れた4人分を確かめ、区分2の残り（約43人）と区分1（連盟プロ、約1,060人）を種別 G で回して、候補を R_候補 の「候補」タブに書く。

### 決定（2026-12-08、平野さん）
- 区分2の残りの人は、止まっている run 47899610594 を待たず、新しく回す
- 区分1（連盟プロ）は今月（12月）に回す。そのためにワークスペース ryoei-pro-oneoff の月の支出上限を平野さんが上げる（1月には回さない）
- 試しの照合済み5件（4人分）は平野さんがすべて採用し、【2】に ID を入れた（平野さんの申告。この指示で確かめる）

### 前提（チャット側。平野さんの決定ではない）
- 回し方は SNB-02 と同じ: `research-candidates.yml` を `cloudflare` で、kind G・targets「区分2」または「区分1」・model claude-haiku-5-5・max_cost 5・max_uses 3・limit 50（SNB-02 の実測で1回 10〜14分）。調べ済みの SNS は飛ばす作り（SNB-02 のログ `## 経過`）
- run 47899610594 は 2026-12-08 07:17 JST の時点でも queued のまま（チャット側が REST で確かめた）。後から動いても、調べ済みの人は飛ばすので二重の費用は重なった分だけ
- 区分1の見込みは、SNB-02 の報告の約 $34〜44。12月の実額の合計は SNB-02 の時点で $27.0556
- 平野さんが【2】に入れたのは、試しで照合済み・採用にした5行の4人分（X が主。どの人かは R_候補 の種別 G・状態「採用」の行で引く）。今日 04:10 JST の毎朝の更新（update-sns-book）がその X の画像を【3】に取ったはず（要確認）

## 手順
1. R_候補 の種別 G・状態「採用」の行と【2】を突き合わせ、採用した ID が【2】の同じ人・同じ SNS の列に入っているかを数える。今日の update-sns-book の run で、その人の【3】の状態（X は「解決」など）を確かめる（読むだけ。SNS ブックに書かない）
2. 区分2 を、調べる SNS が残る人がいなくなるまで回す
3. 区分1 を、同じく終わるまで続けて回す（SNB-02 と同じく1つの run の待機は15分まで）

## 止まる条件
- Claude API が支出の上限・クレジット不足のエラーを返した（その run までの結果で報告する。平野さんが上限を上げ足りなかった可能性を「判断が必要なこと」に書く）
- 1つの run が15分を超えても終わらない・queued のまま（その run の番号と、終わっていない人数を記録して止める。チャット側が続きを予約する）
- X API・YouTube Data API が認証の失敗・クレジット切れ・レート制限を返した（その後は呼ばず、ここまでの結果で報告する）
- 一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
- SNS ブック、または R_候補 の「候補」以外のタブへの書き込みが実行に出た
- 手順1で、採用した行のうち【2】に入っていないものがあっても止まらない（数を報告に書く）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。報告には次を表で書く（**名前・アカウントはログに書かず数だけ**）:
  - 手順1: 採用した行の数、【2】に入っている数・入っていない数、【3】の状態ごとの数
  - 区分2・区分1 それぞれ、回した人数・残りの人数、run の番号
  - 区分ごと・SNS ごとの確度（照合済み・未照合・見つからない）の数と、未照合の理由ごとの数
  - 実額（区分ごと）と1人あたり、X API・YouTube Data API の呼び出しの数、12月の実額の合計
  - run 47899610594 の最後の状態
- 決定を docs/decisions/ の分野のファイルに足す
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-SNB-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-08）

- Chat-Ref の重複: CHAT-1208-SNB-03 のコミット・ログは無かった。SNB は3本目（最初の指示ではない）
- 0章ゲート: コードを変えない指示なので当たらない。issue #724 は open
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 0.: ログの「指示」欄の末尾は指示文の最後の行（「不明な点があれば、…最後の行です。」）と一致
- 作業ブランチ work/1208-snb は `origin/cloudflare` と同じ 7ee18d9796（SNB-02 の最終ログを入れた後）。CHAT-1208-SNB-02 の状態に「/ 続き: CHAT-1208-SNB-03」を足した
- run 47899610594 は着手時（22:2x UTC）も queued のまま

### 手順1: 【2】に入れた採用の ID

このセッションからスプレッドシートは読めない（読む鍵は Actions の中だけ）ので、R_候補 の「採用」の行は SNB-01 の試しの実行のログ（照合済みの行）で引き、【2】・【3】は毎朝の運行の sns / update（update-sns-book）の 12-07 と 12-08 の実行サマリの差で確かめた。

| 項目 | 数 |
|---|---|
| 試しの照合済みの行（平野さんが全部採用と申告） | 5行（Haiku 4・Sonnet 1。Haiku と Sonnet が同じ人の同じ X を出した1組がある） |
| 異なる（人・SNS・ID） | 4件（X 1・note 2・YouTube 1）、人は3人 |
| 【2】に入った数（12-08 の sns / update で、前日から「未入力」が減った数） | X 1・note 2・YouTube 1（4件すべて） |
| 【2】に入っていない数 | 0 |
| 【3】の状態 | X「既定のアイコン」1（実行サマリに人と ID が出ていて、試しの X と一致）／note「未取得(取得しない)」2／YouTube「YouTube のデータに無い」1 |

- 指示文の「4人分」は、ここでは4件（3人）だった（同じ人の note と YouTube が1組ある）。指示に合わせて手を入れるものではないので、止まらずに書いた
- X は実行サマリの人と ID で突き合わせた。note・YouTube は人まで突き合わせておらず、状態ごとの数の差（note 未入力 1,694→1,692・未取得 1→3、YouTube 未入力 1,817→1,816・データに無い 0→1）で確かめた
- YouTube の「YouTube のデータに無い」は、【3】の画像を data/youtube_channels.json から引くため（`update_sns_book.load_youtube_icons()`）。この JSON は毎週月曜 03:00 JST の YouTube の情報の取得（fetch-youtube.yml）で作り直す
- X の画像は既定のアイコン（そのアカウントが画像を設定していない）で、取得は済んでいる

### 手順2・3: 区分2の残りと区分1（`cloudflare`、Haiku 5.5）

- 入力は SNB-02 と同じ（kind G・model claude-haiku-5-5・max_cost 5・max_uses 3・limit 50）で、targets を「区分2」「区分1」にした
- 区分2: run 47933551793（43人、success）で調べる SNS が残る人が0人になった。run 47899610594 は待たなかった（決定のとおり）
- 区分1: 候補タブの行を除いて 1,051人（試しの10人を除く）。1回 約9分。9回（450人）を終えて続けている。1回ずつの表は実行の終わりに下の「実行の結果」に書く

## 報告

- 状態: 対応中
- ブランチ: work/1208-snb
- ログ: https://github.com/retroeater/mj/blob/work/1208-snb/docs/logs/CHAT-1208-SNB-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-snb
- 確認用URL: なし
- マージ: 未
- issue: #724
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 7505e340）: https://github.com/retroeater/mj-logs/tree/main/guide/7505e340

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/7505e340/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ee18d97.md
