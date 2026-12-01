# CHAT-1201-LVP-74

- 着手日時: 2026-12-01
- 対象issue: なし
- ブランチ: work/1201-lvp-pref
- 着手時HEAD: 81f00ed5b

## 指示

【Claude作成】Claude Code 向け指示：プロジェクトの指示に「最初の返信より前に preferences.md を読む」を足した決定を operations.md に記録する Chat-Ref: CHAT-1201-LVP-74 マージ: 承認済み（チャットで） 貼る時機: CHAT-1201-LVP-73 のマージの後（cloudflare の docs/decisions/operations.md に CHAT-1201-LVP-73 の節があること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-lvp-pref の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-lvp-pref を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-lvp-pref origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。「貼る時機」の条件（cloudflare の docs/decisions/operations.md に CHAT-1201-LVP-73 の節がある）が満たされなければ、何もせず止まる。

目的
CHAT-1201-LVP-73 の申送りで「決まっていない」としていた、プロジェクトの指示への1文の追加が決まり、平野さんが入れた。決定を docs/decisions/operations.md に記録する。
決定（2026-12-01、平野さん）

* claude.ai のプロジェクト「ryoei.proウェブサイト開発」の指示（全チャットの冒頭に入る文）に、次の1文を足した（平野さんの手作業、2026-12-01 17:0x JST。チャット側は、設定の画面の写しと、このチャットに届いたプロジェクトの指示の両方で確かめた）: 「最初の返信より前に、プロジェクトのメモリーの preferences.md も読む（伝言は .md の添付、質問は一問一答、などの個人の指定がある）。」 場所は「…docs/handover.md・docs/notes/chat-side-operations.md を読む。」の直後
* この記録の指示はマージしてよい

前提（チャット側。平野さんの決定ではない）

* 理由: preferences を読む約束 (ap)・(aw) が、CHAT-1201-NOD-04 の節と CHAT-1201-LVP-73 の節の2つの振り返りで続けて守れなかった。規則は docs/notes/chat-side-operations.md の冒頭にもあったが、読む順序の後ろにあり守られなかった。毎回必ず入る文へ移した（chat-routines.md「規約が守られないときは、内容ではなく書き方を疑う」）
* 約束の扱いの案（前例は (u): 2回守れず、約束から外して文書の行へ移した）: (ap) と、(aw) のうち「preferences を読み直す」の部分は、約束から外す。次の振り返りでは、プロジェクトの指示の1文が守られたか（最初の返信より前に preferences.md を読んだか）を見る。(aw) の「最新のガイドを読み直す」の部分、(au)・(av) はそのまま残す
* docs/notes/chat-side-operations.md の冒頭の行（「会話の始めに、プロジェクトのメモリーの preferences も読む」）は変えない（プロジェクトの指示と同じ向きで、矛盾しない）。変えるのは docs/decisions/operations.md とログだけ

手順

1. docs/decisions/operations.md の最後の節まで読み、CHAT-1201-LVP-73 の節の「プロジェクトの指示に足す案…決まっていない」の記述を確かめる
2. docs/decisions/operations.md に CHAT-1201-LVP-74 の節を足し、上の決定と約束の扱いを書く（LVP-73 の節の「決まっていない」は、この節を指す形に直してよい）
3. テストと check-assets.yml を通し、cloudflare へマージする

止まる条件

* cloudflare の docs/decisions/operations.md に CHAT-1201-LVP-73 の節が無い
* LVP-73 の節の内容が上の前提と矛盾していて、どちらが正か判断が要る
* 未マージの work/ ブランチが docs/decisions/operations.md の同じ節を変えている、または取り込みで衝突する（末尾への追記どうしなど両立する衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-LVP-74.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。「貼る時機」の条件: cloudflare の docs/decisions/operations.md に「## 2026-12-01（CHAT-1201-LVP-73）」の節がある（2939行）。work/1201-lvp-pref はリモートに無く、origin/cloudflare から作った。未マージの work/ で docs/decisions/operations.md を変えるブランチなし。冒頭の雛形の行の欠けなし

### 手順1・2

- LVP-73 の節の該当の行（約束は足さない…）は「プロジェクトの指示（全チャットの冒頭に入る文）に『最初に preferences.md を読む』を足す案を平野さんに出している（平野さんの手作業。決まっていない。決まったら別の指示で記録する）」で、前提と矛盾しない
- docs/decisions/README.md の書き方（前の記述は消さず行末に参照を付ける）に沿って、その行末に「→ 決まった: 2026-12-01（CHAT-1201-LVP-74）」を付けた
- 節「## 2026-12-01（CHAT-1201-LVP-74）」を足した: 決定（足した1文・場所・平野さんの手作業の日時）、理由、約束の扱い（(ap) と (aw) の「preferences を読み直す」の部分は約束から外し、次の振り返りではプロジェクトの指示の1文が守られたかを見る。(aw) の「最新のガイドを読み直す」の部分・(au)・(av) は残す。前例 (u) の書き方に合わせた）、chat-side-operations.md の冒頭の行は変えないこと

### 手順3

- テスト OK。check-assets.yml は docs/decisions とログだけの変更では動かない（paths の対象外）

## 報告

- 状態: 完了
- ブランチ: work/1201-lvp-pref
- ログ: https://github.com/retroeater/mj/blob/work/1201-lvp-pref/docs/logs/CHAT-1201-LVP-74.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-lvp-pref
- 確認用URL: なし（文書だけ）
- マージ: 済み（docs/decisions とログだけ。結果は最終報告の SHA）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 68a5f8eb）: https://github.com/retroeater/mj-logs/tree/main/guide/68a5f8eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/68a5f8eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e7c6131e.md
