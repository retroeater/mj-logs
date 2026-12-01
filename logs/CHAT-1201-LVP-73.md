# CHAT-1201-LVP-73

- 着手日時: 2026-12-01
- 対象issue: #693
- ブランチ: work/1201-lvp
- 着手時HEAD: a96c35ea1

## 指示

【Claude作成】Claude Code 向け指示：LVP 系列（2026-11-28〜12-01、LVP-51〜72）の振り返りの申送り（規則の書き直し1行・追記3行、operations.md への記録、#693 の移管のコメント）
Chat-Ref: CHAT-1201-LVP-73
マージ: 承認済み（チャットで）。check-assets.yml が成功したときだけ
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-lvp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1201-lvp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-lvp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
LVP 系列のチャット（2026-11-28〜12-01、CHAT-1128-LVP-51〜CHAT-1201-LVP-72。/live の告知前の直し・告知・#690）の振り返りと Fable 5.2 のレビューの知見のうち、仕組み・手順に落とせるものだけを文書に残す。抽象的な心得は書かない。

### 決定（2026-12-01、平野さん）
- 申送りを行う（中身はチャット側の振り返りと Fable 5.2 のレビューの案。平野さんが「申送り」と指示した）
- check-assets.yml が成功すれば cloudflare へマージしてよい

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由（ガイド文を選んだものを含む。計算的センサー → 推論的センサー → ガイド文の順に検討した）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| ① 未マージのブランチ（work/1101-prp-pub）が同じ行を変えていて LVP-55 が直しの前に止まった。規則は docs/notes/chat-side-operations.md にもうある（「未マージのブランチとの重なり」の行、guide/37b6a58e では115行目）のに守られなかった | ガイド文（今ある行の書き直し。行は増やさない） | chat-routines.md「規約が守られないときは、内容ではなく書き方を疑う」。並べた規約の1つでなく順序で書く: 「指示文を書き始めるより先に、REST で未マージの work/ ブランチの一覧と、変えるファイルの重なりを見る」。チャット側の動作なので計算的・推論的センサー（Code 側）では防げない（Code 側の止まる条件はすでにあり、止まること自体が往復になる） |
| ② 【3】に入れる値の案を Code が出し（LVP-60 の行3755 の8名）、その値が生成の決まり（回戦は4名）に当たって LVP-61 が止まった。行3103 でも同じ確かめが後回しになった | 推論的センサー（docs/notes/live-channel-write.md に1行） | 生成の dry run が同じ警告を出すので新しい道具は要らない。足りなかったのは順番: 「【3】に入れる値の案を出す・平野さんに値を頼む前に、その値で `load_videos()` の判定（回戦の人数・未登録の名前など）を通るかを確かめ、通らない値は案にしない」。値を出すのは Code なので Code の手順に置く |
| ③ 告知動画を撮る前に取り込みをしておらず、平野さんに言われて撮り直した（LVP-63 → 64） | ガイド文（docs/notes/page-announcement.md に1行） | 進め方の「初版を作る」の手前に「撮る前に、その時点のデータで作り直す（/live なら取り込み）」。撮るのは Code だが起動の判断はチャット側と平野さんなので、進め方の順序として書く |
| ④ 告知の投稿の URL を「着手前に尋ねる」と指示に書いたが、Code は尋ねず「（未記入）」で進め、書き足しの指示（LVP-67）が1本増えた | ガイド文（docs/notes/page-announcement.md に1行） | 「後片付けの指示は、投稿の URL を平野さんから受け取ってから作り、指示の『決定』に書く」。Code に尋ねさせる形は守られなかったので、チャット側の順序にする |
| ⑤ #693（AI コンシェルジュに放送対局の全タイトルを足すか）を 2026-11-30 に AIC 系列へ渡したが、#693 に記録が無い | issue へのコメント | 決定を実物に残す（2026-12-01 16:5x JST に REST で確かめた。最新のコメントは 2026-11-30 04:49 UTC の PRP のもの） |

operations.md に記録すること（事実。規則ではない）:
- うまくいかなかったこと: 範囲を数えずにレビューの指示を出し 80件の条件で止まった（LVP-53。起点も 10/2 と思い込み、実際は 9/17）／上の①〜④／11/29 に英語で返信し、mj-logs の写しの遅れを「作業中」と読み違えた／12/1 の取り込みの手動起動を、平野さんの明示の依頼なしに行った（前の返信で予告し、反対は無かった）／プロジェクトのメモリーの preferences を一度も読まず、そこにある指定を破った（他のチャットへの伝言3本をチャット本文に書いた〈.md の添付が指定〉、問いを1回に複数まとめた回が7回ほど、プレビューの依頼で直接のリンクを貼らなかった、見た目を変える指示でチャット側がプレビューを見なかった〈LVP-56・60・70〉、時機を待つもの〈18:00 の投稿の後・URL 検査の後〉に予約もカレンダーの予定も作らなかった）／Opus の振り返りが「約束 (a)〜(ay) に照らした」と書いたが、開いたのは一覧の後ろ40行だけだった
- 事実として残る点: URL 検査（fetch-gsc の inspect-monthly）は run-monthly に組み込まれておらず、12/1 は SEO 系列が手動で起動した（組み込みは SEO 系列が WFL 系列へ頼む予定）／mj-logs の写しは完了報告より数分遅れることがあり、作業ブランチか cloudflare の docs/logs/ を読めば最新が見られる／#362・#690 は閉じ、#354 は無期保留（open）、#693 は AIC 系列へ移した
- 前回までの約束: (av) 守れなかった（retroeater/mj を書き込みの権限でつないだことを伝えていない）。(ap)・(aw) 守れなかった（preferences を読んでいない）。(au) 守れなかった（上の7回ほど）。(w) 守れなかった（LVP-65 の前に「第2版で確定」「マージ」「#362 を閉じる」を1つの選択肢で聞いた）。(v) 守れなかった（#693 の起票を、既存の issue を検索せずに指示した。重複の有無は確かめていない）。(q) は 360px でなく 375px で指示した。(ay) は Opus の振り返りで守れなかった。(al)・(am)・(an)・(ag) は守れた。(ao) は一部（#690・#693・LVP-52 の #362 は確かめた。LVP-65 の #362・LVP-68 の #354 は書く前に見ていない）。(r)（#362 を閉じる前の「未確認の項目」の引き取り）は判定していない
- 約束は足さない。(ap)・(au)・(av) は2つの振り返り（CHAT-1201-NOD-04 の節とこの節）で続けて守れなかった。約束のまま置かず、プロジェクトの指示（全チャットの冒頭に入る文）に「最初に preferences.md を読む」を足す案を平野さんに出している（平野さんの手作業。決まっていない。決まったら別の指示で記録する）

記号・節の形は、追記の前に operations.md の最後の節まで読み、直近の振り返りの節（CHAT-1201-NOD-04・MCK-48）に合わせる。

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。追記先4文書（docs/notes/chat-side-operations.md・page-announcement.md・live-channel-write.md、docs/decisions/operations.md）の今の内容を読み、chat-side-operations.md は残り容量（check-assets.yml の上限・警告域との差）を測ってログに書く
2. 前提の表の①〜④を文書に入れる（①は今ある行の書き直しで、行・文字数を純増させない。②〜④は規則と理由の一句だけ。事例は書かない）。docs/decisions/operations.md に、この振り返りの節を足す（上の「operations.md に記録すること」。直近の節の形に合わせる）。#693 に「2026-11-30 の平野さんの決定で AIC 系列へ渡した（質問欄 workers/ask/ は AIC の領分。答えの行き先は #641 の後に決める）」とコメントする（本文・状態・ラベルは変えない）
3. テストと check-assets.yml を通し、cloudflare へマージする。直した行・足した行をログの `## 経過` に引用する

## 止まる条件
- 同じ論点の issue がある、または他セッションの着手中コメントが #693 にあり、まだ終わっていない
- 追記先の今の内容が前提の表と矛盾していて、どちらが正か判断が要る（同じ趣旨の記述があるだけなら止まらず、置き換え・拡張してよい。処理を報告に書く）
- chat-side-operations.md が上限・警告域に入る（①は純増させない前提。入るなら書き直しの案だけ書いて止まる）
- 未マージの work/ ブランチが追記先の同じ行・節を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く。operations.md の末尾への追記どうしなど両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
- check-assets.yml が今回の変更で落ち、直せない
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-LVP-73.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1201-lvp はリモートに無く、origin/cloudflare から作った。冒頭の雛形の行の欠けなし。ガイド文に規則を足す指示で、「知見 → 選んだ層 → 理由」の表がある
- 同じ論点の issue: REST の検索（未マージ ブランチ・告知動画・投稿 URL・回戦 4名・preferences、open とクローズ済み）で、同じ主題のものは無かった（#419・#512・#667・#475・#400 などは別の主題）
- #693: 他セッションの着手中なし（コメントは 2026-11-30 の PRP-21 のものだけ）
- 未マージの work/ で追記先4文書を変えるブランチなし
- chat-side-operations.md の大きさ: 22,255 バイト（check-assets.yml の警告域 25,600・上限 27,648。純増の警告は 23,552 超で比較元より大きいとき）。①の書き直しの後も 22,255 バイト（純増 0）

### 手順2: 入れたもの

- ①（chat-side-operations.md の今ある行の書き直し。365 バイトのまま）、②（live-channel-write.md「【3】の扱い」に1行）、③④（page-announcement.md「進め方」の 3. と 6. の行に一句ずつ。番号はほかの指示から「進め方の 3.」「5.」と参照されるので、行を増やさずその段の行に足した）。直した行と足した行（diff）:

```diff
-  `git branch -r --no-merged origin/cloudflare` の一覧から確かめさせる（書いた後に増えたブランチを見落とさない）
+  変えるファイルの重なりを見る。指示文では名指しせず `git branch -r --no-merged origin/cloudflare` で確かめさせる（後で増えた分も拾う）
-3. Claude Code が初版を作り、mp4 を `SendUserFile` で送る。制作のスクリプトは作業ブランチに置き、マージしない（状態は判断待ち）
+3. 撮る前に、その時点のデータでページを作り直す（/live なら取り込み。撮った後の作り直しは撮り直しになる）。Claude Code が初版を作り、mp4 を `SendUserFile` で送る。制作のスクリプトは作業ブランチに置き、マージしない（状態は判断待ち）
-6. 平野さんが X に投稿する
+6. 平野さんが X に投稿する。後片付け（記録・issue を閉じる）の指示は、投稿の URL を平野さんから受け取ってから作り、指示の「決定」に書く（Code に尋ねさせると「未記入」のまま進む）
```

- docs/decisions/operations.md に節「2026-12-01（CHAT-1201-LVP-73）」を足した（直近の CHAT-1201-NOD-04 の節と同じ形: 決定の箇条 → 系列の振り返り〈うまくいかなかったこと・事実として残る点・前回の約束・足したもの・約束は足さない〉）
- #693 に、2026-11-30 に AIC 系列へ渡したことをコメントした（本文・状態〈open〉・ラベル〈対象: live〉は変えていない）

### 手順3: テスト・check-assets.yml・マージ

- テスト OK。check-assets.yml（公開対象の検査）成功。ジョブのログ: 「docs/notes/chat-side-operations.md: 22255 bytes (警告域 25600 / 上限 27648)」「比較元 66034b63b の 22255 bytes → 22255 bytes(警告は 23552 bytes 超で純増のとき)」。警告・エラーなし

## 報告

- 状態: 完了
- ブランチ: work/1201-lvp
- ログ: https://github.com/retroeater/mj/blob/work/1201-lvp/docs/logs/CHAT-1201-LVP-73.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-lvp
- 確認用URL: なし（文書と issue だけ）
- マージ: 済み（check-assets.yml の成功の後。結果は最終報告の SHA）
- issue: #693（AIC 系列へ渡したことのコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 81f00ed5）: https://github.com/retroeater/mj-logs/tree/main/guide/81f00ed5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/81f00ed5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
