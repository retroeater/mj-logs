# CHAT-1225-GHF-09

- 着手日時: 2026-12-25
- 対象issue: #564
- ブランチ: work/1225-ghf-notes
- 着手時HEAD: 4589827b6c026501a816d06fdef2ec1f40f49dcb

## 指示

【Claude作成】Claude Code 向け指示：GHF のチャットの振り返りを記録し、docs に無い決定と GitHub の設定を書き残す

Chat-Ref: CHAT-1225-GHF-09

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-ghf-notes を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-ghf-notes の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1225-ghf-notes を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
GHF のチャット（CHAT-1223-GHF-01〜CHAT-1225-GHF-08、GitHub の活用案20個）を閉じる前に、振り返りと、チャットにしか無い決定・設定を docs に残す（#564）。コード・ワークフロー・ガイド文の規則は変えない。

### 決定（平野さん）
- 2026-12-23: GitHub の活用案20個への回答のうち、次の5つ
  - 採用: 1 mj だけを対象にした「知らせるだけ」の Actions の予算 $30 を足す（上限で止める設定はオフ）。実施は 2027-01-01 の平野さんの手作業
  - 採用: 3 mj-logs の Push protection をオンにする／5 action の SHA 固定を GitHub の設定でも必須にする
  - 見送り: 6 Actions の記録の保存期間は変えない（90日のまま）
  - 却下: 10「状況: 待ち」の issue に blocked by を付ける（待つ相手が issue とは限らない）
  - 保留: 16 大きな公開の直前に git tag を打つ
- 2026-12-25: この申送りの後、GHF は新しいチャットへ引き継ぐ

### 前提（チャット側。平野さんの決定ではない）
- 上の5つは、2026-12-25 にチャット側が docs/decisions と docs/notes を検索して見つからなかったもの。語が違うだけで既にある恐れは（要確認）
- 設定の事実（平野さんのスクリーンショットをチャット側が見た。申告値、2026-12-23）: mj-logs の Push protection はオン。mj の Actions の設定の、SHA 固定の必須化はオン。Wiki と Projects はオフ（2026-12-25 に REST で has_wiki・has_projects とも false、開いているマイルストーンは0件）
- SHA 固定を必須にした後の 12/23〜24 の Dependabot の実行と毎朝の運行に、固定が理由の失敗は無かった（チャット側が REST で見た）
- 設定の事実を足すのは記録で、「止めるもの」の「規則を変える・足す変更」には当たらない見込み。当たると見た分は外して進め、報告に書く
- 振り返りの中身（チャット側の案。平野さんが1件ずつ承認したものではない）
  - 指示は7本（01・03〜08）。02 は貼る前に取り下げた（欠番）。判断待ちで止まったのは5本（01・03・07・08 は結果を見て決める形、06 は下の (iii)）
  - 往復が増えた原因
    - (i) 案18 の Priority 欄を、実物で確かめずに採否を伺い、値の入力まで頼んだ。欄はまだ作られておらず、ラベルで表す形へ決定を置き換えた（GHF-03 の決定を GHF-07 で置き換え）
    - (ii) GHF-02 を、同じ日の CHAT-1223-WKP-84 を見ずに作り、取り下げた
    - (iii) GHF-06 の前提に「対応するブランチは無い」と書いたが、work/1130-prp-pre が残っていた。その報告の「未マージはログだけ」も違い、チャット側が比較で決定3行を見つけた
  - 本数は増えていない誤り: 完了していた案8（CHAT-1223-WKP-84）を「担当の系列が作業中」と伝え続けた／共有ドライブの一覧の画面を見て、新しく作られたものを前からあるものと読み、作成をもう一度案内した／GHF-08 の前提の件数 815 は issue だけの数だった／後日の確かめ3件を予約だけにし、カレンダーの予定を作らなかった（2026-12-25 に作った。予約の文面に「最初に読み直す」も無く、引継ぎ先で入れ直す）／1/1 の予算の手作業の頼みが WKP の予約と重なっていた（#564 のコメントで1回にまとめた）
  - うまく働いた点: Dependabot の失敗の原因を手元で再現してから直させた／外部保存は、本番に入れる前に保存と取り出しを実物で確かめた／識別子と鍵の値を公開のログに出さなかった
  - ガイド文に足す規則: なし（どれも今ある決まりで防げた）
  - 確かめの残り（新しい GHF のチャット）: 2027-01-01 の外部保存の初回と予算の手作業、01-04 の古いログ、03-01 の古い分の片付け

## 手順
1. 上の決定を docs/decisions に書く。先に検索し、既にあるものは足さずに場所をログに書く。置く節は、既にある GHF の節の分野に合わせる
2. 設定の事実を、その設定を扱っている docs/notes の節に、申告値として足す。docs/notes/security.md の「private のリポジトリでは使えないあいだ使わない」の記述と食い違わない書き方にする（mj-logs は public）。規則と点検の項目は足さない。同文書「ダッシュボード側の確認」の表に足す候補（mj-logs の Push protection・SHA 固定の必須化）は、表を直さずに、その表の担当の issue へコメントで知らせる
3. 振り返りを docs/decisions/operations-reviews.md に、往復が増えた原因と本数だけで 2,000 バイト以内に書く（超えたら削る）。#564 に結果をコメントする

## 止まる条件
- #564 に、同じ記録を扱う他セッションの着手中コメントがある
- 上の決定と食い違う既決が docs/decisions にある（その決定だけを足さずに進め、食い違いを報告に書く）
- 未マージの work/ ブランチが、足す先の docs/notes の同じ節を変えていて、試しに合わせると（`git merge-tree`）衝突する（自動で合わさるなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない、#277）
- docs/handover.md・CLAUDE.md・docs/notes/chat-side-operations.md・docs/instruction-template.md を変える必要がある
- 差分が docs/decisions・docs/notes・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-GHF-09.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 同じ Chat-Ref のコミットなし、`GHF` はこの系列だけ、雛形の行の欠けなし、指示欄の末尾は指示文の最後の行と一致
- #564 に、同じ記録を扱う着手中のコメントなし（最後は GHF から WKP への予算の知らせ、2026-12-25）
- 未マージの work/ で docs/notes/github-actions.md を変えているのは work/1103-ryo5 だけ（11月3日から動いていない）。変えているのは別の行で、cloudflare とは前から衝突している。security.md を変えているものは無し
- #564 への着手中のコメントは書き忘れ、結果のコメントだけを書いた

### 手順1: 決定

docs/decisions と docs/notes を、予算・Push protection・SHA 固定・保存期間・90日・blocked by・タグで検索した。

| 決定 | 結果 |
|---|---|
| 1 mj だけの予算 $30（知らせるだけ） | **足していない。** 既決と食い違う: docs/decisions/automation.md「2026-11-19（CHAT-1119-BIL-12）」に「GitHub に mj だけの予算を足す案は採らない」。12/23 の回答は #564 のコメントにだけある |
| 3 mj-logs の Push protection | 足した。既決（security.md の 2026-10-18）は private の mj の話で、食い違わない |
| 5 SHA 固定の必須化 | 足した。既にあったのは、ワークフローの側で SHA に固定する決定だけ |
| 6 保存期間・10 blocked by・16 git tag | 足した。同じ・食い違う決定は無い。blocked by は特定の issue に付けた例（2026-10-03）があるだけ |

置いた節は docs/decisions/operations.md（GHF-08 と同じファイル）。

### 手順2: 設定の事実

- docs/notes/github-actions.md「権限と Secret の渡し方」の「第三者の action」に、SHA 固定の必須化がオンであることを申告値として足した
- docs/notes/security.md「脅威モデル」の Secret scanning／Push protection の項に、mj-logs（public）はオンであることを申告値として足した
- Wiki と Projects は、扱っている節が docs/notes に無いので足していない。REST で両方オフを確かめた。Projects を使わない決定は 2026-10-03（CHAT-1003-INV-03）にある
- SHA 固定の必須化は、セッションから Actions の設定の API を読めず（403）、検証できない
- どちらも記録で、規則と点検の項目は足していない
- 「ダッシュボード側の確認」の表の候補は #601 にコメントした。表の元の issue（#598・#619）は閉じていて、表の鍵の行を扱う SIM の系列の open の issue が #601 のため

### 手順3: 振り返り

- docs/decisions/operations-reviews.md に 1,872 バイトで書いた

### 検証とマージ

- テスト全件 4,707件 OK。差分は docs だけなので、サブエージェントのレビューは対象外
- check-assets の1回目（run 51778731663）は failure。`check_a11y.test.js` の実物の Chrome を使う1件が「30秒で終わらない」で落ちた。何も変えずに同じコミットで流し直すと success（run 51779054798）なので、時間切れの揺れとみる
- cloudflare へ `4589827b6c..633096b70e`

## 報告

- 状態: 判断待ち（記録とマージは済み。決定1つの扱いが残る）
- ブランチ: work/1225-ghf-notes
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-GHF-09.md
- 比較URL: https://github.com/retroeater/mj/compare/4589827b6c...633096b70e
- 確認用URL: なし（docs だけ）
- マージ: 済（633096b70e）
- issue: #564（結果 https://github.com/retroeater/mj/issues/564#issuecomment-8064927182 ）、#601（「ダッシュボード側の確認」の表に足す候補を知らせた https://github.com/retroeater/mj/issues/601#issuecomment-8064886371 ）

  決定は5つの案（3・5・6・10・16）と、チャットの引き継ぎを書いた。設定の事実は2つ（SHA 固定の必須化・mj-logs の Push protection）を申告値として足した。Wiki と Projects は、扱う節が docs に無いので足していない。振り返りは 1,872 バイト
- 判断が必要なこと: 「mj だけを対象にした、知らせるだけの予算 $30 を足す」（2026-12-23）を、2026-11-19 の「GitHub に mj だけの予算を足す案は採らない」（CHAT-1119-BIL-12）の置き換えとして書いてよいか。推奨は書く（新しい回答の方を今の決定とみる）
  - 書く: 11月の決定に「置き換え」の印を付け、新しい決定を足す
  - 書かない: 11月の決定がそのまま残るので、1月1日の手作業は $70 → $50 だけにする
- 未確認の項目:
  - SHA 固定の必須化と mj-logs の Push protection が今もオンかは、セッションから見られない（申告値のまま）
  - check-assets の `check_a11y.test.js` の時間切れがまた出るか。続くようなら、検査の時間の直しを別に行う
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 915f8f9d）: https://github.com/retroeater/mj-logs/tree/main/guide/915f8f9d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/915f8f9d/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/5ac3c648.md
