# CHAT-1223-SIM-02

- 着手日時: 2026-12-23（JST）
- 対象issue: なし
- ブランチ: work/1223-sim
- 着手時HEAD: f7e53e0cb4

## 指示

【Claude作成】Claude Code 向け指示：チャット側のログ・ガイド文書の読み先を、mj-logs から mj の直接の読み取りに替える（文書だけ）

Chat-Ref: CHAT-1223-SIM-02

マージ: 承認済み（チャットで）。条件は、差分が文書だけ・ガイド4文書が check-assets の上限に収まる・mj をつなげないチャットの読み方が残っている・レビューの指摘が残っていない、の4つをすべて満たすこと。1つでも満たさなければ、マージせずに止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-sim の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-sim を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
チャット側がログとガイド文書を mj から直接読む形を主にし、mj-logs への写しを待つ時間をなくす。mj-logs は、つなげないチャットの予備と、mj に無いもの（Actions の書き出し・識別子の一覧）の置き場所として残す。

### 決定（2026-12-23、平野さん）
- チャットの読み先を mj に替えることから始める（mj-logs の写しをどうするかは、その後に決める）
- 上の4つの条件をすべて満たしたら、この指示はそのままマージしてよい

### 前提（チャット側。平野さんの決定ではない）
知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 読み取りでつないだチャットは mj のログ・ガイド文書を直接読める。mj-logs は写しなので数分遅れ、写し漏れもある（#454） | ガイド文（docs/notes/chat-side-operations.md の今の記述の置き換え。場面限定の手順は docs/notes/chat-routines.md） | 読み先を選ぶのは claude.ai のチャットで、リポジトリのテスト・hook では見張れない。規則は足さず、今の行を置き換える |

- チャット側が 2026-12-22〜23 に試した結果:
  - 読み取りの接続は、チャットのツール `add_repo`（owner `retroeater`、repo `mj`、access `read`）でできた
  - `git clone --depth 1 --filter=blob:none --sparse https://github.com/retroeater/mj` の後に `git sparse-checkout set docs .claude scripts` で、合わせて約5秒
  - `gh api "repos/retroeater/mj/contents/docs/logs/<Chat-Ref>.md?ref=<ブランチ>" -H 'Accept: application/vnd.github.raw'` で、ログ1本が約0.5秒。`ref` は cloudflare と、作業ブランチの両方で読めた
- 変え方の案（実物に合わせて、置き場所と文面は変えてよい）:
  - docs/notes/chat-side-operations.md「読み方」「作業ログの読み方」: 主な読み方を mj（上の3つの形）にし、mj-logs は、mj をつなげないチャットだけが使う予備とする。会話の始めに1回つなぎ、読む前に毎回 `git pull` する。ガイドの版は `guide/<SHA>` の代わりに、読む文書を最後に変えたコミットで見分ける。写し漏れの説明は、予備の側にだけ残す
  - 「セッション識別子の確認」: 使用済みの識別子の一覧は、今までどおり mj-logs の `chat-ids/`（浅い clone では全履歴の一覧を作れないため）
  - docs/notes/chat-routines.md「期日とカレンダー」の「開始済み」の行と予約の行: 読む先を mj の作業ブランチのログ（無ければ cloudflare）にする。間隔と回数（20分・3回）は変えない
  - docs/notes/chat-routines.md「mj-logs を取得できないとき」: mj → mj-logs → 平野さんに URL を頼む、の順にする
  - docs/notes/chrome-reading.md の冒頭など、「主な読み方は mj-logs」と書いた所をそろえる
- mj から読めても、書いてよい内容は変わらない。ログは今も公開の mj-logs に写るので、「ログに書かない情報」の決まりは変えない
- 朝の報告が読む mj-logs の `actions/`（morning.md・status.md）は変えない。最終報告の2行目の公開ログの URL、`docs/logs/_template.md`、写しの仕組み（スクリプト・ワークフロー・Worker）も変えない
- チャット側が 2026-12-23 00時台に REST の compare で見た範囲では、未マージの work/ ブランチで重なりそうなのは work/1103-ryo5 の docs/notes/github-actions.md だけ（この指示では変えない見込み）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認）、あれば止まって報告する。#512・#742 は mj-logs の別の論点とみているので、中身を見て、同じ論点でなければ進む。追記先の今の内容を読む。
2. 「mj-logs」「guide/HISTORY」「guide/<SHA>」「公開ログ」を CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md で洗い出し、チャット側の読み方に当たる記述だけを、上の案に沿って置き換える。古い記述は残さない。変えた所と変えなかった所の一覧（理由つき）をログの経過に書く。
3. サブエージェントに差分をレビューさせる。観点は、(a) mj をつなげるチャットが、文書だけを読んで迷わずログとガイドを読めるか (b) つなげないチャットの道筋が切れていないか (c) 文書どうしの食い違いが無いか。条件を満たしたらマージする。

## 止まる条件
- 前提が食い違う、同じ論点の issue がある、他セッションの着手中コメントがある
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る
- 範囲は CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md・docs/decisions/・ログ。範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告か issue に書き、範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが、変える文書の同じ行・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。ガイド4文書の変更前後の bytes も経過に書く
- 上の「決定」を docs/decisions/operations.md に足す（マージより前のコミットに入れる）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SIM-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f7e53e0c）: https://github.com/retroeater/mj-logs/tree/main/guide/f7e53e0c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f7e53e0c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/808cb0c4.md
