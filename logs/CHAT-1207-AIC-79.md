# CHAT-1207-AIC-79

- 着手日時: 2026-12-07
- 対象issue: #654
- ブランチ: work/1207-aic
- 着手時HEAD: a537713dee

## 指示

【Claude作成】Claude Code 向け指示：AIC の振り返り（2026-12-04〜12-07、AIC-68〜78）の申送り（ログに個人の属性を書かせない例外・同じ作業ブランチの貼る時機・約束の記録）
Chat-Ref: CHAT-1207-AIC-79
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい（変わるのは docs/notes/chat-side-operations.md・docs/instruction-template.md・docs/decisions/operations.md・docs/logs だけ）
貼る時機: いつでも（CHAT-1207-AIC-78 はマージ済み〈623b7d1ba7〉）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1207-aic を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIC のチャット（2026-12-04〜12-07、CHAT-1204-AIC-68〜CHAT-1207-AIC-78）の振り返りと Fable 5.2 のレビューの知見のうち、手順に落とせる2つをチャット側の文書に入れ、次の振り返りで確かめる約束を記録する。コードは変えない。

### 決定（2026-12-07、平野さん）
- 振り返りとレビューを受けて「申送り」を指示した（個々の文面は下の前提。平野さんは文面までは決めていない）

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| P1: チャット側の指示が「数を書くときは名前の一覧も書く」（AIC-70）「答えの全文を書く」（AIC-75）と求め、CLAUDE.md「作業ログ」の「氏名と結びついた属性を書かない」とぶつかった。AIC-75 では伏せる前の版が公開の mj-logs に写った | ガイド文（chat-side-operations.md の、名前の一覧を書かせる規則への例外） | 計算的センサー: ログの中の個人の属性は語で機械的に見分けられない。推論的センサー: 受け手側は CLAUDE.md の規則とレビューですでに止めている（AIC-70 は止め、AIC-75 はレビューで伏せた）。残る原因は指示文の書き方なので、指示を書く側の規則に例外を足す |
| P2: AIC-77 の貼る時機を「AIC-76 の完了または判断待ちの後」にしたため、未マージのコードが載った同じ作業ブランチで止まり、続きの指示が1本増えた | ガイド文（instruction-template.md の「貼る時機」の説明） | 計算的センサー: 指示文はチャットで書くので検査できない。推論的センサー: Code は作業ブランチの用意とマージの前で正しく止まった（AIC-77）。止まる前に防ぐには、貼る時機の書き方の規則が要る |

- P1 の文面の案: chat-side-operations.md の「数を報告させるときは、名前の一覧も書かせる」の行に「ただし、在籍・記録の有無・誕生日・出身地など氏名と結びつく属性の一覧は書かせず数だけにする。答えの全文を書かせるときも、その値は伏せさせる（ログは公開の mj-logs に写る。CLAUDE.md「作業ログ」）」の趣旨を足す
- P2 の文面の案: instruction-template.md の「貼る時機」の説明に「前の指示と同じ作業ブランチを使い、前の指示がマージを含むときは『前の指示のマージの後』と書く（『完了または判断待ちの後』にしない。未マージのコードが載ったブランチで止まる）」の趣旨を足す
- どちらも規則と理由の一句だけにし、事例（AIC-70・75・77）は書かない（要れば archive へ）
- chat-side-operations.md は上限のある文書（冒頭の記載）。追記の前後の容量を測る
- 約束（次の振り返りで確かめる。operations.md の振り返り・申送りの節に、未使用の記号を振って書く）:
  - 続きの指示に新しい変更（コード・文面）を足すとき、マージの可否を単独で聞き直したか。「マージ:」の行に、平野さんが言っていない承認の範囲を書かなかったか（AIC-78 は「件」を「回獲得」に直す変更を足したのに聞き直さず、AIC-75・76 は「告知動画の指示が着手済みでも足りる」と書いた）
  - 判断待ちの論点が複数あるとき、まとめずに一問ずつ聞いたか（AIC-76 の4つを1つの問いにまとめた）
  - チャット側の記憶から出した事実を、平野さんへの問いの本文で断定しなかったか（「飯田正人さんは鳳凰位を何度も取っている」と書き、誤りだった）
  - 他の系列のページと値をそろえる指示で、そのページの文書（例: pro-pages.md）を読んでから前提と例を書いたか（AIC-75 の出身地・AIC-76 の獲得タイトルの例が実物と違った）
- 前回の約束の結果: (z) は一部（戻し方は AIC-74・75・76・78 の「マージ:」の行に入れた。同じ日に Worker の指示を3本出したが本番の問数は前もって割り振らず、各指示で残りを見させた）。(ac) は守れた（12/07・12/14 の予約とカレンダーの予定、文面の1行目の読み直し）。(ab) は一部（AIC-74 で名字だけの問いの型は洗ったが、1つの大会で答える経路が漏れて持ち越しの一覧に残った）。(y) は当たる場面が無い

## 手順
1. 同じ論点（ログに個人の属性を書かせない・同じ作業ブランチの貼る時機）の open の issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。chat-side-operations.md・instruction-template.md・operations.md の追記先の今の内容を読み、同じ趣旨の記述があれば置き換え・拡張してよい（矛盾があり、どちらが正か判断が要るときは止まる）。chat-side-operations.md の容量（上限・警告域との差）を測る
2. P1・P2 を前提の案の趣旨で入れる（文面は実物の書き方に合わせてよい）。追記の後の容量を測り、前後の値を `## 経過` に書く。警告域に入るなら入れずに止まる
3. operations.md の末尾に、この振り返り・申送りの節（知見の表・入れた規則・約束・前回の約束の結果）を足す

## 止まる条件
- 同じ論点の open の issue がある
- 追記先に矛盾する記述があり、どちらが正か判断が要る
- chat-side-operations.md の追記で警告域に入る
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が chat-side-operations.md・instruction-template.md の同じ行、operations.md の末尾を変えている。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（直した後の2つの規則の文面と、約束に振った記号を `## 経過` に書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1207-AIC-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 指示欄の末尾は指示文の最後の行と一致
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし。貼る時機は「いつでも」
- work/1207-aic はリモートにあり、マージ済み（`origin/cloudflare` と同じ a537713dee）。docs/notes/cloud-sessions.md「作業ブランチの用意」の「マージ済み・ローカルにあり祖先」に当たり、そのまま続けた
- 同じ Chat-Ref のコミットは無い。#654 に着手中のコメント: https://github.com/retroeater/mj/issues/654#issuecomment-7472533332
- 未マージの work/ ブランチで chat-side-operations.md・instruction-template.md・docs/decisions/operations.md を変えているものは無い

### 1. 読んだもの・前提の突き合わせ

- 同じ論点の issue（`is:issue` で「個人の属性」「ログ 個人情報」「氏名」「貼る時機」「作業ブランチ 判断待ち」「名前の一覧」を検索、open・closed とも）: 当たるものは無い（#419「作業ブランチを Chat-Ref の番号ごとに切るか」は近いが、貼る時機の書き方ではない）
- 容量（`wc -c`、check-assets.yml「ガイド文書のサイズを確認」の値）:
  - docs/notes/chat-side-operations.md: 22,321 bytes（警告域 25,600・上限 27,648。純増の警告の FLOOR 23,552）
  - docs/instruction-template.md: 12,172 bytes（警告域 12,288・上限 14,336。警告域まで 116 bytes）
- **前提との食い違い1（P1 の追記先）**: 前提は「chat-side-operations.md の『数を報告させるときは、名前の一覧も書かせる』の行」としているが、この行は docs/instruction-template.md の「書き方の注意」（21行目「**数を報告させるときは、名前の一覧も書かせる。** …」）にあり、chat-side-operations.md には無い（chat-side-operations.md に「名前の一覧」「属性」の語は無い）
- **前提との食い違い2（P2 の追記先の今の記述）**: instruction-template.md の「貼る時機」の説明は、今は逆の書き方を規則にしている。12行目「前の指示を待つ前提は、その結果を使うときだけ書き、判断待ちで終わる指示の後は「完了または判断待ち」と書く」、31行目の雛形の例「CHAT-MMDD-XXX-nn の完了または判断待ちの後」、35行目「前の指示を待つ「完了または判断待ち」のほかはログの状態で書かない」。P2 はこの規則への例外（同じ作業ブランチでマージを含む指示の後は「マージの後」）として足せる
- 両方とも instruction-template.md に入れると、P1（約 220 bytes）と P2（約 150 bytes）で 12,500 bytes 前後になり、警告域（12,288）を超える。CLAUDE.md「CLAUDE.md / handover.md の更新ルール」は「警告域に近づいたら、足す前に `docs/notes/` へ移す」としているが、移すと「マージ:」の行の「変わるのは chat-side-operations.md・instruction-template.md・operations.md・docs/logs だけ」の外のファイル（docs/notes/ の移し先）が変わり、何を移すかの判断も要る。P1 を前提どおり chat-side-operations.md に置くと、規則（instruction-template.md）と例外が2つの文書に分かれる（CLAUDE.md「同じ内容を2箇所に書かない」）
- 前提と実物が食い違ったので、ガイド文（chat-side-operations.md・instruction-template.md）には手を入れず、手順3（振り返り・申送りの節）も「入れた規則」が決まらないので書かずに止めた。docs/decisions/operations.md には、この指示の「決定」節だけを足した（CLAUDE.md「作業ログ」の「指示の完了時〈判断待ちを含む〉に決定を足す」）

## 報告

- 状態: 判断待ち / 続き: CHAT-1207-AIC-84
- ブランチ: work/1207-aic
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1207-AIC-79.md
- 比較URL: https://github.com/retroeater/mj/compare/a537713dee...work/1207-aic
- 確認用URL: なし（ドキュメントとログだけ）
- マージ: 未（ガイド文は変えていない。差はログと決定だけなので、docs/logs と docs/decisions だけの push で cloudflare に入れた）
- issue: #654 に着手中と、判断待ちで止まったことをコメントした
- 判断が必要なこと:
  - P1 の置き場所: 前提の「chat-side-operations.md の『数を報告させるときは、名前の一覧も書かせる』の行」は実物では docs/instruction-template.md の「書き方の注意」にある。案A: instruction-template.md のその行に例外を足す（規則と例外が1か所）。案B: 前提どおり chat-side-operations.md に置く（容量に余裕があるが、規則と例外が別の文書に分かれる）
  - instruction-template.md の容量: 今 12,172 bytes で警告域（12,288）まで 116 bytes。P1・P2 を入れると警告域を超える。案A を採るなら、先に instruction-template.md から同じ量（400 bytes 前後）を docs/notes/ へ移す指示が要る（移すものの選び方と、移し先の文書が「マージ:」の行の範囲の外になること）
  - P2 は、instruction-template.md の「貼る時機」の今の規則（12行目「判断待ちで終わる指示の後は「完了または判断待ち」と書く」・31行目の例・35行目）への例外として足す形になる。12行目の規則を書き換えてよいか（置き換えで純増を抑えられる）
  - 手順3（operations.md の振り返り・申送りの節。知見の表・入れた規則・約束・前回の約束の結果）は、入れる規則の文面が決まってから書く。約束の記号は未使用のものをそのとき振る
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47555f3a）: https://github.com/retroeater/mj-logs/tree/main/guide/47555f3a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47555f3a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9961f55d.md
