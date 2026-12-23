# CHAT-1223-OPS-11

- 着手日時: 2026-12-23
- 対象issue: #426（コメントだけ）
- ブランチ: work/1223-ops
- 着手時HEAD: 8331a07b3d

## 指示

【Claude作成】Claude Code 向け指示：OPS の申送り（道場部ゲストの注意2点・モデルを替える指示の確かめ1句・古い「Sonnet 5.5」の行・振り返りの記録）

Chat-Ref: CHAT-1223-OPS-11

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ops を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ops の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-ops を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
OPS のチャット（Opus 5.6 への切り替え、CHAT-1222-OPS-01〜CHAT-1223-OPS-10）を終えるにあたり、振り返りで出た知見のうち文書に落とせるものだけを書き残す。変更は docs のみ（docs/decisions/・docs/logs/ を含む）。コード・ワークフロー・issue の本文は変えない。

### 決定（2026-12-23、平野さん）
- #677 の決め直しは 2027-01-05 に行う（2026-12-29 に行う案は採らない。年末年始の使用量2倍の期間が明けた後の数字も見るため）。カレンダー「ryoei.pro」に予定を作成済み
- OPS のチャットはこの指示で終える。続きは担当の系列に引き継ぐ

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 知見の落とし先は下の表のとおり。「指示文の前提に書く動作は実物を読んでから書く」は、すでに chat-side-operations.md「書く前に実物で確かめる」と skill にあるので、足さない
- チャット側の判断: 引き継ぎ先は、#677 の決め直しが SLM（運用コスト）、朝の報告の形の確認が朝のチャット（OHA）。#677 にはチャット側がコメントで伝える（この指示では書かない）
- 確かめた事実（2026-12-23、cloudflare の 572ae724bb）: docs/notes/chat-side-operations.md に「Sonnet 5.5・advisor tool・`opusplan` は保留（#677）」の行がある。#677 の題は CHAT-1223-OPS-10 で「Sonnet 5.6」に変わっている
- 確かめた事実（同上）: #426 のコメントに「Last-Modified」の語は無い（下の表の注意 B は、どこにも書き残されていない）
- CHAT-1222-OPS-09 のログの報告にある、残りの注意2点（要確認。文面はログと実物のコードで確かめる）:
  - 注意 A: 「保留」の印が付いた後に、「カレンダーに書き込む」を付けて入力なしで手動実行すると、同期が作った予定（目印つき）を手で直していた分が、保存した読み取り結果に戻る
  - 注意 B: 連盟サイトが Last-Modified を返さない日は、同じ画像でも「変わった」と扱われる

| 知見 | 選んだ層 | 理由 |
| --- | --- | --- |
| 注意 A・B（道場部ゲストの同期） | ガイド文（docs/notes/dojo-guest-calendar.md「分かっていること・注意」） | 計算的センサーにするには同期の動きを変える判断が要り（手直しを守る・Last-Modified の無い日の扱い）、平野さんは決めていない。今は起きうることを運用の文書に書くだけにする。推論的センサー（手順）にする相手も無い（手動実行は平野さんかチャットが文書を見て行う） |
| モデルを替える対象が前回の状態（キャッシュ・保存した結果）を使うときは、それが無いときの動きも確かめさせる | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「Claude API のモデルを替える指示」の項に一句） | 状態が無いときの動きそのものは CHAT-1222-OPS-09 でコードと検査に落とした（計算的センサーは済み）。残るのは、チャット側が次に別の対象で同じ指示を書くときの確かめで、指示文の書き方なのでチャット側の文書に置く |
| 「Sonnet 5.5」の行 | ガイド文（既存の行の直し。規則は足さない） | 古い記述の置き換えだけ |

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#426 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. 上の表の3つを、次のとおり直す。足す前に、追記先の文書の残り容量（上限・警告域のある文書はその差）を作業ブランチの上で測ってログに書く。足すのは規則・注意と理由の一句だけにし、経緯や事例は書かない。
   - docs/notes/dojo-guest-calendar.md: 注意 A・B を、CHAT-1222-OPS-09 のログと `scripts/sync_dojo_calendar.py` の実物で確かめてから足す。実物と食い違う・すでに同じ趣旨の記述がある注意は足さず、報告に書く
   - docs/notes/chat-routines.md: 「Claude API のモデルを替える指示」の項に、表の一句を足す
   - docs/notes/chat-side-operations.md: 「Sonnet 5.5」を「Sonnet 5.6」に置き換える。範囲（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md）で、#677 の保留を指して「Sonnet 5.5」と書いている今も有効な記述がほかにあれば、同じく置き換える（過去の決定・ログ・archive の記録は変えない）
3. 振り返りの記録と上の「決定」を docs/decisions に書く（置き場と書き方は、着手時点の docs/decisions/README.md と docs/notes/chat-routines.md「申送り」のとおり。振り返りの記録は 2,000 バイトまで、往復が増えた原因と本数だけ）。記録する中身:
   - 指示は10本（CHAT-1222-OPS-01〜CHAT-1223-OPS-10）。予定外に増えたのは4本（07・08・09・10）
   - 原因1: チャット側が、応答が使えなかった投稿の扱いと `dry_run` の動きを、実物を読まずに前提として書いた（OPS-06 が実装の前に止まり、07 が増えた）
   - 原因2: 「画像が変わらないかぎり書かない」という報告（OPS-07）が、前回の状態が無い場合に当てはまらなかった（08・09・10 が増えた）
4. #426 に結果をコメントし（足した注意と、足さなかった注意があればその理由）、着手を解除する。

## 止まる条件
- 同じ論点の open issue がある、#426 に他セッションの着手中コメントがある
- 注意 A・B のどちらも実物と食い違う（1つだけなら、合っている方だけ足して進め、報告に書く）
- 追記で、上限のある文書が警告域に入る（足さずに報告する）
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しは「マージ:」の行のとおり進める
- 未マージの work/ ブランチが、変える3つの文書の同じ行・項・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる文書だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-OPS-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致。雛形の行の欠けは無し。同じ Chat-Ref のコミットは0件
- `work/1223-ops` は CHAT-1223-OPS-10 で使ってマージ済みだったので、docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり `git merge --ff-only origin/cloudflare` で 8331a07b3d まで進めた
- 同じ論点の issue は、クローズ済みも含めて検索して無し。#426 は open で、他セッションの着手中コメントは無し
- 「知見 → 選んだ層 → 理由」の表はある
- **「マージ: 条件つき承認」だが、docs/notes/ の規則を足す変更は「止めるもの」（docs/notes/branch-operations.md「条件つき承認の条件と止めるもの」）に当たるので、マージの前に判断待ちで止まる**
- 続きの指示の本数: 6本目（CHAT-1222-OPS-06 → 07 → 08 → 09 → CHAT-1223-OPS-10 → この指示）
- 未マージの work/ ブランチ: work/1223-gdi-split が docs/notes/chat-routines.md「申送り」の1行を変えている（別の箇所なので止まらない）。同じブランチは docs/decisions/operations.md から振り返りの記録を新しいファイルへ分ける作業で、この指示が operations.md の末尾に足す記録と、取り込みのときに重なることがある

### 残り容量（作業ブランチの上で測った）

- docs/notes/chat-side-operations.md: 22,767 バイト（警告域 25,600・上限 27,648）。直した後も同じ大きさ
- docs/notes/chat-routines.md（63,158 バイト）と docs/notes/dojo-guest-calendar.md（27,423 バイト）には上限が無い

### 注意 A・B の確かめ

今の scripts/sync_dojo_calendar.py（CHAT-1222-OPS-09 の後に #503 などで変わっている）を読み、既存のテストの部品で、同期が作った予定を手で直した状態を作って動かした（API・カレンダーには触れない使い捨てのスクリプト）。どちらも実物と合っていた。

| 場面 | 結果 |
|---|---|
| A1: 保留の印あり・入力なしで書き込む | 手で直した日も画像の名前に戻る。印は消える |
| A2: 保留の印あり・翌日の定期実行（画像は同じ） | 何もしない。印は残る |
| A3: 保留の印あり・次の月の初回を入力なしで書き込む | 次の月を足すのと同時に、当月の手で直した日も戻る |
| A4: A3 と同じで「対象の月」だけを指定する | 次の月だけを足し、当月は変わらない |
| B1: Last-Modified が無い日の定期実行（画像は同じ） | 「変わった」と扱い、API を呼び、手で直した日（変更1件）を自動で戻す |
| B2: 無い日が続いた翌日 | 何もしない |
| B3: Last-Modified が戻った日 | もう一度「変わった」と扱う。前回の値が空なので、自動では直さず保留にして通知する |

- A の場所: `_sync_image()` の「書き込み済みの月・画像の指定なし・保留の印なし」のときだけ触らない条件（193行目）。印があると `plan_changes()` の変更をすべて書く
- B の場所: `dojo_guest.last_modified()` は、ヘッダが無いと空文字を返す。`_sync_image()` は前回の値と違うかだけを見る（132行目）
- 同じ趣旨の記述は無かった（「手で直した予定を書き戻すおそれがあった」は 2026-10-02 より前の動きの説明）

### 直したこと

docs/notes/dojo-guest-calendar.md「分かっていること・注意」に足した:

> - **保留の印がある間に、入力なしで「カレンダーに書き込む」を付けて手動実行すると、同期が作った予定を手で直した分も画像の名前に戻る。** 保留の変更だけでなく、その月の当日以降をすべて保存した読み取り結果に合わせるため。印は、反映するか画像が差し替わるまで残る。
>   次の月の初回だけを入れるときは「対象の月」を指定する（その月だけを見るので、当月は変わらない）。手で新しく作った予定は、どの場合も変わらない
> - **連盟サイトが画像の Last-Modified を返さない日は、同じ画像でも「変わった」と扱う**（空の値を前回の値と比べるため）。読み直して通知し、書き込み済みの月の当日以降の変更が3件未満なら自動で直すので、手で直した分も画像の名前に戻る

注意 A の避け方（「対象の月」を指定する）は、指示に無いが、確かめた動きなので1文足した。

docs/notes/chat-routines.md「指示の種類ごとの確かめ」の「Claude API のモデルを替える指示」の項に足した:

> 前回の状態（キャッシュ・保存した結果）を使う対象では、それが無いときの動きも確かめさせる（同じ入力でも「変わった」と扱い、書き換えることがある）。

docs/notes/chat-side-operations.md「指示文の書き方・渡し方」: #677 の保留の行の「Sonnet 5.5」を「Sonnet 5.6」に置き換えた。範囲のほかの「Sonnet 5.5」は、過去の記録（handover-archive-2026.md）と、調べものが使うモデルの単価（research-candidates.md）で、#677 の保留を指すものは無かった。

振り返りの記録（531 バイト）と決定は、docs/decisions/operations.md に書いた。

### 検査

- `python3 scripts/run_tests_parallel.py`: 4170件 OK、30秒
- check-assets.yml の手動実行: 51236864746（3cb5a2c519）success、51236981838（ed795c75a2）success

### issue

- #426 に結果をコメントした: https://github.com/retroeater/mj/issues/426#issuecomment-7977757611

### 「マージ可」を受けてから

- 受け取った文: `マージ可 CHAT-1223-OPS-11`（2026-12-23 12:47 JST、平野さん）
- origin/cloudflare を取り込んだ（def4cb2374）。衝突は docs/decisions/operations.md の末尾の追記どうしの1か所で、両方の節をそのまま残し、CHAT-1223-GDI-06 → CHAT-1223-OPS-11 の順に並べた。衝突の印は0、cloudflare の版から消えた行は0。解いた後の見出しの並び:

> ## 2026-12-23（CHAT-1223-GDI-06、#492）
> （節の中身は cloudflare の版のまま）
> ## 2026-12-23（CHAT-1223-OPS-11）
> （節の中身は作業ブランチの版のまま）

- docs/notes/chat-routines.md は、別の箇所（「申送り」の行）の変更なので自動で合わさった
- 取り込みのやり直し: Python のテスト 4198件 OK（14秒）、JS のテスト 466件 OK、check-assets.yml の手動実行 51241015204（def4cb2374）success
- 確認用の画像のフォルダは無い
- マージ: `git push origin work/1223-ops:cloudflare` → `7b391fae08..def4cb2374`（fast-forward）。文書だけなので、本番のビルドは走らない（生成物の変更は無し）
- #426 に、マージしたことをコメントした

## 報告

- 状態: 完了
- ブランチ: work/1223-ops
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-OPS-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-ops
- 確認用URL: なし
- マージ: 済（def4cb2374。`7b391fae08..def4cb2374` の fast-forward。生成物の変更は無し）
- issue: #426（コメント。着手は解除した）
- 足した・直した記述（文面は `## 経過` の「直したこと」）:
  - docs/notes/dojo-guest-calendar.md: 注意 A・B の2点。どちらも今のコードで再現した。足さなかった注意は無い
  - docs/notes/chat-routines.md: モデルを替える指示の項に、前回の状態が無いときの動きも確かめさせる一句
  - docs/notes/chat-side-operations.md: 「Sonnet 5.5」→「Sonnet 5.6」の1か所
  - docs/decisions/operations.md: 決定と振り返りの記録（531 バイト）
- 判断が必要なこと: なし（回答: マージ可）
- 未確認の項目:
  - 続きの指示が6本目（CHAT-1222-OPS-06 → 07 → 08 → 09 → CHAT-1223-OPS-10 → この指示）。申送りで終える指示なので、チャット側が知っていれば済む
  - 振り返りの記録の置き場所が、この指示の作業中に docs/decisions/operations-reviews.md へ変わった（CHAT-1223-GDI-06）。この指示の記録（531 バイト）は、「マージ可」では新しい変更を足さない決まりなので、operations.md の CHAT-1223-OPS-11 の節に残した。移すなら、次に operations-reviews.md を直す指示に入れれば済む
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e3ea200e）: https://github.com/retroeater/mj-logs/tree/main/guide/e3ea200e

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e3ea200e/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
