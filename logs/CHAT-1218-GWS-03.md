# CHAT-1218-GWS-03

- 着手日時: 2026-12-18
- 対象issue: #786
- ブランチ: work/1218-gws
- 着手時HEAD: eff74071cc

## 指示

【Claude作成】Claude Code 向け指示：Workspace のダッシュボードの結果と「何も変えない」の決定を #786・docs/decisions・docs/notes/google-cloud.md に記録する Chat-Ref: CHAT-1218-GWS-03 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 貼る時機: CHAT-1218-GWS-02 のマージの後 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-gws を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-gws の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1218-gws を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。あわせて、CHAT-1218-GWS-02 のログの `## 報告` の状態が「完了」で、docs/notes/google-cloud.md に「割り当て（Calendar API・Drive API）」の節が origin/cloudflare にあることを確かめ、満たされなければ何もせず止まる。

目的
#786（Google Workspace の AI ツール追加条項と割り当ての階層）の「平野さんの手作業」が済み、平野さんが対応を決めた。画面で確かめた事実と決定を、#786・docs/decisions・docs/notes/google-cloud.md に記録する。コード・ワークフロー・ほかのガイド文書は変えない（規則は変えない・足さない）。#786 は閉じない（2027-01-12 の再確認と 2027-02-01・04-01 の期日が残る）。
決定（2026-12-18、平野さん）

* 何も変えない: 内部使用の例外は申告しない。Scaled ティアには登録しない。Claude API を挟むジョブ（道場部ゲスト・convert-x-posts・research-candidates）は REST のまま変えない
* 2027-01-12 に、条文と Google の説明ページの変化だけを再確認する（カレンダー「ryoei.pro」の予定とチャットの予約は作成済み）

前提（チャット側。平野さんの決定ではない）

* 平野さんが 2026-12-18 に Google Cloud の Workspace の画面（概要・ダッシュボード）のスクリーンショット3枚をチャットに送り、チャット側が読んだ値（画面の表示のまま。セッションからは見られない）:
   * 現在のティア: 標準（Standard）。「影響が大きいまたは中程度のエンドポイント」0、「影響が小さいエンドポイント」2
   * ダッシュボードの表（30日）: drive.googleapis.com と calendar-json.googleapis.com はどちらも予測される影響「低」、プロジェクトの割り当て使用量 0%、ユーザーの割り当て使用量 0%、プロジェクトのスロットリング 0。Drive の外向きは 3.01 MiB / 1 TiB（0%）
   * 概要「有効な API」（過去30日のリクエスト）: Google Sheets API 77,353、Google Calendar API 1,373、Google Drive API 429。グラフの凡例は Calendar 15/日、Drive 4/日、Sheets 871/日。Sheets のピークは 2026-12-06 ごろに 1日 約9,000（グラフの読み取りで、正確な値ではない）
   * Sheets・Calendar・Drive の3つの API は同じ1つのプロジェクトに載っている
   * プロジェクトは Workspace の組織（ryoei.net）の下にある（ダッシュボードの「内部プロジェクト指定に関する申告」に「ryoei.net の Google Workspace 管理者は」と出る）。GWS-01 の報告の未確認の項目「プロジェクトの持ち主が Workspace の組織か個人か」の答え
   * 「内部使用の例外」の申告の条件は3つ: (1) Workspace ドメイン内で所有・運用し、外部組織に提供する商用・サードパーティのアプリケーションでない (2) ドメイン（と確認済みのエイリアス・サブドメイン）に属するユーザーだけが使う (3) プロジェクトがアクセスする Workspace のデータをドメイン内にだけ保持し、外部の第三者と共有・転送しない。申告は内容・管理者のメールアドレス・時刻が記録され、開発・ユーザー・データ共有に変更があれば直ちに Scaled に上げる必要がある、と画面にある
* チャット側の判断（平野さんには伝えた。決定の理由として記録してよい）:
   * 条件 (3) に当てはまらない見込み。このプロジェクトはシートを読んで公開サイト（Cloudflare）と公開カレンダーに出すのが目的で、処理は GitHub Actions で動き、一部は Claude API に渡る。条件 (2) は、読み書きするシート・カレンダーの持ち主がドメインの外のアカウントかもしれず未確認
   * 例外と Scaled の効き目は割り当ての引き上げで、使用量が 0% の今は要らない
   * 条文1（AI モデルに駆動される道具は Google の MCP を使う）に当たると読まれた場合の扱いは、REST を直接呼ぶ分が Standard の割り当てに制限されることで、今と変わらない（GWS-01 の報告「Code の読み」）。条文の解釈は未決のまま残る
   * ジョブを MCP・CLI に替える案は、Google の説明・運用が厳しくなったときの手として残す（今は行わない）
* プロジェクトの名前・ID・番号、サービスアカウントのアドレスは、ログ・issue・文書に書かない（docs/notes/google-cloud.md の冒頭、#601）。Workspace の組織のドメイン（ryoei.net）は #651・#652 の題に既に出ているので書いてよい（要確認: 食い違えば伏せて報告する）

手順

1. #786 の本文・コメントと、docs/decisions/automation.md の「2026-12-18（CHAT-1218-GWS-01）」「2026-12-18（CHAT-1218-GWS-02）」の節、docs/notes/google-cloud.md の「割り当て（Calendar API・Drive API）」の節の今の内容を読む。上の決定・前提と矛盾する既決があれば止まる。
2. 記録する。
   * docs/decisions/automation.md（GWS-01・02 と同じファイル。README の分け方と食い違えば当たるファイルへ）に「2026-12-18（CHAT-1218-GWS-03）」の節を足し、上の「決定」と、その理由（前提の「チャット側の判断」は平野さんの決定と分けて書く）、画面で確かめた事実の要点を書く
   * docs/notes/google-cloud.md の「割り当て（Calendar API・Drive API）」の節に、2026-12-18 に平野さんが画面で確かめた値（現在のティア、影響の判定、使用量 0%、過去30日のリクエストの数、3つの API が同じプロジェクトに載ること、プロジェクトが Workspace の組織の下にあること）と、画面の場所（https://console.cloud.google.com/workspace-api の「概要」「ダッシュボード」）を足す。GWS-02 で書いた「1日の呼び出しの見込み（実測ではない）」の行は、画面の値と並べて残すか置き換えるかを文書の形に合わせて選び、処理を報告に書く。内部使用の例外・Scaled を使わない決定は1行で書き、docs/decisions の節を指す
   * #786 に1コメントを書く: 手作業が済んだこと（値は「CHAT-1218-GWS-03 のログの `## 指示` の『前提』から引用」）、決定、残り（2027-01-12 の再確認、2027-02-01、2027-04-01）。本文の「平野さんの手作業」「判断が要ること」に済み・決定を反映する（本文の更新は可。状態・ラベルは変えない。閉じない）
3. GWS-01 のログの `## 報告` の「未確認の項目」のうち、この指示で答えが出たもの（ダッシュボードの使用量と絞り込みの予測、プロジェクトの持ち主）と、残るもの（チャット側のカレンダーのコネクタが Google の MCP か、条文の「内部」「外部」の解釈）を、このログの `## 報告` に分けて書く（GWS-01 のログ自体は直さない）。

止まる条件

* CHAT-1218-GWS-02 が完了していない、または「割り当て（Calendar API・Drive API）」の節が origin/cloudflare に無い
* 追記先（docs/decisions・docs/notes/google-cloud.md・#786）の今の記述と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
* 差分が docs/notes/google-cloud.md・docs/decisions/・docs/logs/ の外に出る（範囲の外の食い違いは直さずに報告に書く）
* 未マージの work/ ブランチが docs/notes/google-cloud.md の同じ節か、docs/decisions/automation.md の末尾の同じ行を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した節・行を `## 報告` に引用する）
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-GWS-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-18）

- 0. 指示欄の末尾は指示文の最後の行と一致。CHAT-1218-GWS-02 のログの `## 報告` の状態は「完了」（origin/cloudflare の版）、docs/notes/google-cloud.md の「割り当て（Calendar API・Drive API）」の節は origin/cloudflare の42行目にある
- 同じ Chat-Ref（CHAT-1218-GWS-03）のコミット・ログは無い
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はある。ただし貼られた指示文は、冒頭の行どうし・見出しの `##` が詰まった形（題から作業ブランチの片付けまでが1行、「目的」「決定」などの見出しの記号が無い）で届いた。`## 指示` には届いたとおりに写した
- 作業ブランチ: `work/1218-gws` はリモートにあってマージ済み、ローカルは origin/cloudflare の祖先なので、`git merge --ff-only origin/cloudflare` で進めた（着手時 HEAD eff74071cc）
- 未マージの `work/` ブランチのうち、docs/notes/google-cloud.md・docs/decisions/automation.md を変えるのは `origin/work/1115-rsc-autowrite` だけ。automation.md の 2026-11-15 の節（CHAT-1115-RSC-31）を古い末尾（今の途中）に足すもので、今の末尾の同じ行ではないので止まらなかった

### 手順1: 既決との照らし合わせ

- #786: open、ラベル「分野: 自動化」、コメントは GWS-02 の1件。本文の「判断が要ること」は未決の列挙で、今回の決定と矛盾しない
- docs/decisions/automation.md の GWS-01・GWS-02 の節: 進め方と表の直しの時機の決定だけで、矛盾しない
- docs/notes/google-cloud.md の節: 上限の値・見込み・#786 への参照だけで、矛盾しない
- 前提の「ryoei.net は #651・#652 の題に既に出ている」: #651 の題には出ていない（selflessness.jp の題）。#652・#650・#648 の題には出ているので、公開済みとして書いた（伏せる必要はないと判断）

### 手順2: 記録

- docs/notes/google-cloud.md（コミット 7611b0280e）: GWS-02 の「1日の呼び出しの見込み（実測ではない）」の行は残し、その前に画面の値の箇条（3行の子を持つ1行）を置いた。見込みの行の末尾に「上の画面の1日あたりと同じ桁」を足した（見込みは呼ぶ所ごとの内訳の根拠で、画面の値は30日の実績なので、置き換えずに並べた）。内部使用の例外・Scaled を使わない決定を1行で足し、docs/decisions の節を指した
- 画面の値のうち、「内部使用の例外」の申告の条件の画面の文言は文書に写していない（決定の理由として docs/decisions に要点だけ書いた）
- docs/decisions/automation.md: 「2026-12-18（CHAT-1218-GWS-03）」の節を足した。平野さんの決定2項目、画面で確かめた事実、理由（チャット側の判断と明記）を分けた
- #786 の本文: 「期日」の「2027-01 中」の行を済みにして 2027-01-12 の再確認を足した。「平野さんの手作業」の3項目をチェックの形にして2つを済み（値の要点つき）、コネクタの項目は未確認のまま。「判断が要ること」に決定を反映した（状態・ラベルは変えていない、閉じていない）
- 本文の「判断が要ること」の mj-ask と「Code・チャットに Workspace の MCP を接続するか」は、決定の列挙に名前が無いが、決定の「何も変えない」に入ると読んで「替えない」「接続しない」と書いた
- #786 にコメント: https://github.com/retroeater/mj/issues/786#issuecomment-7830776470

### マージ

- `check-assets.yml` を作業ブランチで手動実行し（run 50229004083、7724cef038）、success を確かめた
- 再 fetch のたびに origin/cloudflare が進んでいた（eff74071cc → 25c25a1ff2 → f21903efea）ので、`git merge origin/cloudflare` で2回取り込んだ（衝突なし）
- `git push origin work/1218-gws:cloudflare` の範囲: `f21903efea..e596c8f2a7`（送った分は docs/notes/google-cloud.md・docs/decisions/automation.md・docs/logs/CHAT-1218-GWS-03.md だけ）
- この節を足した最終ログを追いの push で cloudflare へ入れる

## 報告

- 状態: 完了
- ブランチ: work/1218-gws
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1218-GWS-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1218-gws
- 確認用URL: なし
- マージ: 済（ドキュメントのみ。マージの範囲は `## 経過`）
- issue: #786（本文の更新とコメント。open のまま）
- 判断が必要なこと: なし
- 未確認の項目: チャット側のカレンダーのコネクタが Google の MCP（calendarmcp.googleapis.com）か（平野さんかチャット側が、コネクタの設定の画面で見る）。条文の「内部」「外部」の解釈（2027-01-12 の再確認で、条文と Google の説明ページの変化を見る。#786）
- エラー: なし

### GWS-01 の未確認の項目の行き先

| GWS-01 の未確認の項目 | 今回 |
|---|---|
| Workspace のダッシュボードの Calendar・Drive の使用量と絞り込みの予測 | 答えが出た: Standard、Calendar・Drive とも予測される影響「低」、割り当て使用量 0%、スロットリング 0（2026-12-18、平野さんが画面で） |
| 各プロジェクトの持ち主が Workspace の組織か個人か | 答えが出た: Sheets・Calendar・Drive は同じ1つのプロジェクトで、Workspace の組織（ryoei.net）の下 |
| チャット側のカレンダーのコネクタが Google の MCP か | 残る |
| 個人のアカウントのプロジェクトが「内部」「外部」のどちらに当たるか（条文の「内部」「外部」の解釈） | 残る（プロジェクトは組織の下と分かったので、個人のアカウントの場合の問いは当たらなくなった。「内部」「外部」の解釈そのものは未決） |

### 足した行（docs/notes/google-cloud.md「割り当て（Calendar API・Drive API）」）

直す前の行:

> - 1日の呼び出しの見込み（コードとワークフローから数えたもの。実測ではない、CHAT-1218-GWS-01）: Calendar はふだんの日で読み 15〜20回前後・書き 0〜数十回、Drive は 2〜数回

直した後（見込みの行は末尾に1文を足して残した）:

> - 2026-12-18 に平野さんが画面（https://console.cloud.google.com/workspace-api の「概要」「ダッシュボード」）で確かめた値（CHAT-1218-GWS-03。セッションからは見られない）:
>   - 現在のティアは Standard。Sheets・Calendar・Drive の3つの API は同じ1つのプロジェクトに載り、プロジェクトは Workspace の組織（ryoei.net）の下にある
>   - ダッシュボード（30日）: Calendar API・Drive API とも予測される影響は「低」（影響が大きい・中程度のエンドポイント 0、小さいもの 2）。プロジェクト・ユーザーの割り当て使用量 0%、プロジェクトのスロットリング 0。Drive の下り 3.01 MiB / 1 TiB（0%）
>   - 概要の過去30日のリクエスト: Sheets API 77,353・Calendar API 1,373・Drive API 429（グラフの凡例で1日 Sheets 871・Calendar 15・Drive 4）。Sheets は 2026-12-06 ごろに1日 約9,000 のピーク（グラフの読み取りで、正確な値ではない）
> - 1日の呼び出しの見込み（コードとワークフローから数えたもの。実測ではない、CHAT-1218-GWS-01）: Calendar はふだんの日で読み 15〜20回前後・書き 0〜数十回、Drive は 2〜数回。上の画面の1日あたりと同じ桁
> - 内部使用の例外は申告せず、Scaled ティアにも登録しない（2026-12-18 の決定。理由は docs/decisions/automation.md「2026-12-18（CHAT-1218-GWS-03）」）

### 足した節（docs/decisions/automation.md）

> ## 2026-12-18（CHAT-1218-GWS-03）
> - Google Workspace の AI ツール追加条項・割り当ての階層への対応は、何も変えない: 内部使用の例外は申告しない。Scaled ティアには登録しない。Claude API を挟むジョブ（道場部ゲスト・convert-x-posts・research-candidates）は REST のまま変えない（#786）
> - 2027-01-12 に、条文と Google の説明ページの変化だけを再確認する（カレンダー「ryoei.pro」の予定とチャットの予約は作成済み）
> - 画面で確かめた事実（平野さん、Google Cloud の Workspace の「概要」「ダッシュボード」）: ティアは Standard。Calendar・Drive の予測される影響は「低」、割り当て使用量 0%、スロットリング 0。過去30日のリクエストは Sheets 77,353・Calendar 1,373・Drive 429。3つの API は同じ1つのプロジェクトに載り、プロジェクトは Workspace の組織（ryoei.net）の下にある
> - 理由（チャット側の判断。平野さんに伝えたもの）: 内部使用の例外の条件 (3)〈Workspace のデータをドメイン内にだけ保持し、外部と共有しない〉に当てはまらない見込み（シートを読んで公開サイトと公開カレンダーに出し、処理は GitHub Actions で動き、一部は Claude API に渡る）。条件 (2)〈ドメインのユーザーだけが使う〉は未確認。例外と Scaled の効き目は割り当ての引き上げで、使用量 0% の今は要らない。条文1 に当たると読まれても、REST を直接呼ぶ分が Standard の割り当てに制限されるだけで今と変わらない（条文の解釈は未決）。ジョブを MCP・CLI に替える案は、Google の説明・運用が厳しくなったときの手として残す
> - 作業中の回答: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b126717d）: https://github.com/retroeater/mj-logs/tree/main/guide/b126717d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b126717d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/eff74071.md
