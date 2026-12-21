# CHAT-1221-TSC-02

- 着手日時: 2026-12-21
- 対象issue: #687（コメントのみ）、起票する issue
- ブランチ: work/1221-tsc
- 着手時HEAD: b6b86a3bad

## 指示

【Claude作成】Claude Code 向け指示：「タイトル戦」の掲載対象の拡大を検討する issue を起票する（CHAT-1221-TSC-01 の続き）
Chat-Ref: CHAT-1221-TSC-02
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: CHAT-1221-TSC-01 の判断待ちの後（いつでも）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-tsc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-tsc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1221-TSC-01 の判断待ちに答え、同じログの `## 経過`「起票する本文の案」で issue を立てる。コード・シート・docs/notes・docs/decisions は変えない。
決定（2026-12-21、平野さん）

* 今回の6点（CHAT-1221-TSC-01 の「決定」の欄）は、いまは issue の本文にだけ書く。docs/decisions には、この issue の検討で確定したときに記録する（今回の指示では docs/decisions/title.md に足さない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: TSC-01 が止まった理由（title/ の生成が、期ページの「放送」の節に載せる行を決めるために「自動掲載」を読む）は、仕組みの情報が増えただけで平野さんの方向は変わらない。本文の案（「今の仕組み」と「論点」にその点を書いたもの）のまま起票してよい
* チャット側の判断: 本文の案の「平野さんの方向」の最後の行の「以前は title/ に載せていた」は、チャット側の書き誤り。平野さんの言葉は「以前は『タイトル』で表示していた」で、指しているのは旧表 `jpml_titles.html`（2026-09-30 に廃止。TSC-01 の「確かめたこと」）。行を「BIG1カップ・RMUクラウンなどは今も続いている、他団体が主催し連盟プロも出られる大会。以前は旧表 `jpml_titles.html` に載せていたが、title/ には載せておらず、「タイトル」シートの更新を続けていない（掲載を決めたら、抜けている回を補う必要がある）」に直す。「今の仕組み」の「『以前は載せていた』のは旧表…」の行は、直した行と重なるので消してよい
* 本文の「区分・状態・自動掲載を読む箇所」は、TSC-01 のログの「手順2」の表（コード〈区分・状態〉・コード〈自動掲載〉・間接の依存・テスト・docs）を全件写す。行番号は cloudflare b221798f の時点と添える
* 本文に「docs/decisions への記録は、この issue で確定したときに行う（2026-12-21、平野さん）」の1行を「平野さんの方向」の節の末尾に足す
* 見出しの段は、ログ用に下げたものを戻す（`####` を `##`、`#####` を `###`）

手順

1. CHAT-1221-TSC-01 のログ（cloudflare の docs/logs/CHAT-1221-TSC-01.md）の `## 報告` の状態の末尾に `/ 続き: CHAT-1221-TSC-02` を足す。起票の前に、同じ論点の open issue が TSC-01 の後に立っていないかを REST の search/issues で確かめ（検索語は TSC-01 の手順1と同じ）、あれば起票せずに止まる
2. TSC-01 の「起票する本文の案」を上の前提のとおり直して issue を立てる。題「タイトル戦（title/）の掲載対象を広げる・掲載を表示 Y/N で決める形に変える」、ラベル「分野: データ」「対象: title」。シートの ID・URL は書かない
3. #687 に、新しい issue を指すコメントを1件書く（「コスモビューティーグランプリを title/ の対象外とするかの整理は #<新しい番号> で扱う（2026-12-21、平野さんの方向）」と Chat-Ref の行）。#687 の本文・状態・ラベルは変えない

止まる条件

* 手順1で、TSC-01 の後に立った同じ論点の open issue がある
* コード・シート・docs/notes・docs/decisions を変える必要が出た（この指示ではログだけ）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。起票した issue の番号と #687 のコメントの URL を書く
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-TSC-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 0章: ログの「指示」欄の末尾は指示文の最後の行と一致する
- 同じ Chat-Ref: `git log --all --grep CHAT-1221-TSC-02` 0件。識別子 TSC の重複確認は最初の指示（TSC-01）で済み
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 指示文の issue の state: #687 は open（コメントだけ。本文・状態・ラベルは変えない）
- 作業ブランチ: `origin/work/1221-tsc` は TSC-01 の最後の push で cloudflare の祖先（マージ済み）。ローカルの `work/1221-tsc` も cloudflare の祖先なので、`git merge --ff-only origin/cloudflare`（Already up to date。HEAD b6b86a3bad）
- 続きの指示の本数: TSC-01 → TSC-02 の2本目（4本目以降ではない）
- 「決定」の欄: 1行とも平野さんの判断と読める

### 手順1

- TSC-01 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1221-TSC-02」にした（`## 報告` の中の1行だけ。`## 指示` 欄は変えていない）
- REST の `search/issues`（`repo:retroeater/mj is:issue is:open created:>=2026-12-21 <語>`。語は TSC-01 の手順1と同じ13語）: どれも0件。新しい open issue の一覧（作成の降順10件）でも、2026-12-21 に立ったのは #795・#794（選手「SNS」ページ）と #793 だけで、同じ論点ではない → 止まる条件に当たらない

### 手順2

- TSC-01 の「起票する本文の案」から、前提のとおり直した:
  - 見出しを戻した（`####` → `##`、`#####` → `###`）
  - 「平野さんの方向」の最後の行を、旧表 `jpml_titles.html` に載せていた形に直した
  - 「平野さんの方向」の末尾に「docs/decisions への記録は、この issue で確定したときに行う（2026-12-21、平野さん）」を足した
  - 「今の仕組み」の「『以前は載せていた』のは旧表…」の行を消した
  - 「区分・状態・自動掲載を読む箇所」に TSC-01 の手順2の表5つ（コード〈区分・状態〉・コード〈自動掲載〉・間接の依存・テスト・docs）を全件写した（表の行数は見出し行を含めログと本文の両方で48行）。「行番号は cloudflare b221798f の時点（2026-12-21）」を添えた
  - 論点の「ask の『5大会の外のタイトル戦』」に「（未マージの work/1221-aic-titles）」を足した（本文の案を書いた時点で未マージのブランチの機能だったため）
  - 末尾の Chat-Ref を「CHAT-1221-TSC-01・CHAT-1221-TSC-02」にした
- 起票: #796「タイトル戦（title/）の掲載対象を広げる・掲載を表示 Y/N で決める形に変える」、ラベル「分野: データ」「対象: title」（作成の応答で両方付いたことを確かめた）。シートの ID・URL は書いていない

### 手順3

- #687 にコメント: https://github.com/retroeater/mj/issues/687#issuecomment-7912523566
- #687 は open のまま、ラベル（分野: データ・対象: live）も変えていない（コメントの後に REST で確かめた）

### 変えていないもの

- コード・シート・docs/notes・docs/decisions は変えていない（決定のとおり docs/decisions/title.md に足していない）

## 報告

- 状態: 完了
- ブランチ: work/1221-tsc
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-TSC-02.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-tsc
- 確認用URL: なし
- マージ: ログと決定のみ（ログだけ。docs/decisions は決定のとおり変えていない）
- issue: #796（起票）、#687（コメント https://github.com/retroeater/mj/issues/687#issuecomment-7912523566 ）
- 判断が必要なこと: なし（#796 に移した）
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b221798f）: https://github.com/retroeater/mj-logs/tree/main/guide/b221798f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b221798f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/b221798f.md
