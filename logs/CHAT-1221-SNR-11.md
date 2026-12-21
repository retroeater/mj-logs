# CHAT-1221-SNR-11

- 着手日時: 2026-12-21
- 対象issue: #792
- ブランチ: work/1221-snr-terms
- 着手時HEAD: 447bf28c2e

## 指示

【Claude作成】Claude Code 向け指示：X の規約で、連盟プロの X の数値の履歴（月ごと・13か月分）を持てるかを調べる（調査だけ。CHAT-1221-SNR-09 の続き。X API は呼ばない）
Chat-Ref: CHAT-1221-SNR-11
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1221-SNR-09 の判断待ちの後。CHAT-1221-SNR-10 とは別のセッションで並行してよい。SNR-09 と同じセッションでよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-snr-terms の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1221-snr-terms を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手「SNS」ページ（#792）で「3か月・1年の増加」のランキングを載せるために、X の規約で連盟プロの数値の履歴を持てるか、持つならどの形がよいかを決める材料を出す。コード・ワークフロー・生成物・シートは変えない。
決定（2026-12-21、平野さん）

* CHAT-1221-SNR-09 の判断待ちへの回答: X の規約の調べ（SNR-09 の手順3）を、この指示で今すぐ行う。区分ごとの数字（SNR-09 の手順2）は、CHAT-1221-SNR-10 の全件の取り直しの後に、作業ブランチだけで dry-run に名前を出さない集計を足す形（SNR-09 のログの経過「読む手段の案」の (a)）で、別の指示で行う
* 3か月・1年の増加のランキングを載せる。そのために数値の履歴を持つ方向で検討する（SNR-09 の「決定」と同じ。2026-12-19 の「前回の値だけを持つ」〈docs/decisions/sns.md の CHAT-1219-SNR-02 の節〉は、この指示では置き換えない）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: X API は呼ばない（理由: 費用。規約の調べに呼ぶ必要が無い）。【5】も読まない（この指示では使わない）
* X の規約の既存の調べは CHAT-1219-SNR-01 のログの経過「(d) 規約」（Developer Agreement I.12・II.A、Developer Policy「Public display of Posts」「Content compliance」、Restricted uses の「Measuring the X service」「Surveillance, privacy, and user protection」）と、docs/decisions/sns.md の CHAT-1219-SNR-02 の節の「X の履歴」の行にある。そこで「月1回の値を履歴として持ち続けてよいかは条文から決まらない」とされた
* 【5】の今の形（最新と前回だけ）と、CHAT-1221-SNR-10 で足す列は `docs/notes/sns-book.md`「X の数値」と `scripts/fetch_x_metrics.py` にある（SNR-10 は実行中で、同じファイルを変えている。この指示では読むだけにする）

手順

1. SNR-09 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1221-SNR-11` を足す。#792 の state を REST で引く。SNR-01 のログの「(d) 規約」と docs/decisions/sns.md を読む
2. X の規約を読む: Developer Agreement、Developer Policy（Content compliance・保存と削除の義務・期間の定め）、Restricted uses（「tracking」「Individual profiling」「Measuring the X service」）、Developer Guidelines、Display requirements。次の問いごとに、条文の場所と原文（短く）を添えて、許される・許されない・条文からは決まらない、のどれかを書く
   * (i) 連盟プロの公開の数値（フォロワー数など）を月ごとに13か月分保存し続けること
   * (ii) 保存した過去の値から、3か月・1年の増加を出し、上位を公開のページに載せること
   * (iii) アカウントが消えた・非公開になった・凍結されたとき、過去の値をどうしなければならないか（消す義務の有無と期限）
   * (iv) 本人から削除を求められたときの扱い
3. 持つ場合の形の案を2〜3案、得・損を添えて書き、推奨を1つ選ぶ（置き場〈【5】に列を足す・別のシート・リポジトリ〉、持つ期間、(iii)(iv) のときの扱い、月次の取得の変更の大きさ）。「前回の値だけを持つ」のままにする案も1つ入れる。平野さんに伺うことを「判断が必要なこと」に書く。#792 に、ログの `## 経過` の2と3の節を指してコメントする（本文・状態・ラベルは変えない）

止まる条件

* #792 が閉じている、または他のセッションの着手中のコメントがある
* X の文書が取得できない（取得できたページだけで進め、取得できなかったページと理由を報告に書く。1つも取得できなければ止まる）
* コード・ワークフロー・生成物・シートを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1221-SNR-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 1. 着手前の確認

- 指示欄の末尾の行が指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1221-SNR-11`）。`SNR` は既存の識別子の続き
- #792: open（REST `issues/792` の state）。最後の3件のコメントは SNR-09 の判断待ち・SNR-10 の着手中と完了（このセッションのもの）。ほかのセッションの着手中は無い。着手中のコメント https://github.com/retroeater/mj/issues/792#issuecomment-7910690429
- work/1221-snr-terms: リモート・ローカルともに無かったので `git checkout -b work/1221-snr-terms origin/cloudflare`（447bf28c2e。SNR-10 の最後の push 628f4dba69 の後に別のセッションの push があった）
- SNR-09 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1221-SNR-11」にした
- 読んだもの: CHAT-1219-SNR-01 のログの「(d) 規約」、docs/decisions/sns.md（CHAT-1219-SNR-02 の節の「X の履歴」の行: 前回の値だけを持つ、表示は最新の時点だけ、消えた・非公開の値は消す）。X API は呼んでいない。【5】も読んでいない。`scripts/fetch_x_metrics.py` と `docs/notes/sns-book.md` は読むだけ（SNR-10 は 1100c794ff でマージ済み）

### 2. X の規約（問いごとの答え）

docs.x.com の5ページを `curl`（UA に `mj-internal`）で `.md` の形で取った。すべて HTTP 200: Developer Agreement（https://docs.x.com/developer-terms/agreement 、"Last Updated: April 27, 2026"）、Developer Policy（https://docs.x.com/developer-terms/policy ）、Restricted uses（https://docs.x.com/developer-terms/restricted-use-cases ）、Developer Guidelines（https://docs.x.com/developer-guidelines 。表の「Allowed?」の印は `.md` では落ちるので、HTML の同じページの「Why」の列で読んだ）、Display requirements（https://docs.x.com/developer-terms/display-requirements ）。Agreement 以外は更新日の表示が無い。

前提になる定め:

- Agreement I.12: "X Content" は "X end user profile information, and any other data and information made available to you through the X API … and any copies and derivative works thereof"。保存した過去の値も、そこから出した増加も X Content
- Agreement II.A.1: "Use the X API to integrate X Content into your Services or conduct analysis of the X Content, as explicitly approved by X"。Policy「Set yourself up for success」: "Your use case description is binding on you … You must notify us of any substantive modification to your use case and receive approval before you may begin using X Content for that new purpose."
- 保存の期間を定めた条文は5ページのどこにも無い（"retain"・"period"・"historical" などで探した。期間の定めは削除の24時間・終了時の10営業日だけ）

| 問い | 答え | 条文（場所と原文） |
|---|---|---|
| (i) 公開の数値を月ごとに13か月分保存し続ける | **条文からは決まらない**（禁じる条文も許す条文も無い） | 保存そのものを禁じる条文は無い。Policy「Content compliance」"If you store X Content offline, you must keep it up to date with the current state of that content on X. Specifically, you must delete or modify any content you have if it is deleted or modified on X." は、続く "Modified content can take various forms" の例が「非公開・凍結・位置の削除・差し止め・削除」で、数値の変化を挙げていない。過去の時点の値を「その時点の値」として持つことがこれに反するかは書かれていない。Agreement XIV.B "you shall not use … X Content, or information derived from X Content … for purpose of: (a) conducting or providing surveillance or gathering intelligence, including but not limited to investigating or tracking X users"、Restricted uses「Surveillance, privacy, and user protection」の "Individual profiling"、Guidelines「Prohibited activities」の "Surveillance: Profiling, tracking, or monitoring users without consent" は、決まった人の集まりの値を月ごとに記録する形がこれに当たるかを決めていない（目的は監視でなく、公開の団体の公開の指標の表示）。Guidelines「Common scenarios」の "App tracks brand mentions for analytics dashboard" は "Valid use case"、"Academic research on public conversation trends" は "Valid with proper data handling"。用途の説明に書いて、その範囲で使うのが前提（II.A.1・Policy） |
| (ii) 過去の値から3か月・1年の増加を出し、上位を公開のページに載せる | **条文からは決まらない**（集計の禁止には当たらない） | Agreement II.A.2 "Copy a reasonable amount of and display the X Content on and through your Services to Users"。Policy「Public display of Posts」"you must use the X API to retrieve the most current version available for display."（Posts の節。増加は過去の値を含むので「最新の版」だけで作れない。これがユーザーの数値の表示にも及ぶかは書かれていない）。Restricted uses「Measuring the X service」は "Calculate aggregate X user metrics, such as the total number of active users or accounts" を禁じる（X 全体の集計。個々の人の増加の順位は例に無い）。Agreement III.C「No Monitoring or Measuring」も "aggregate X Applications user metrics" を内部の用途に限るもので、個々の人の値ではない。Display requirements は Posts の表示の定めだけで、ユーザーの数値の表の定めは無い。Guidelines「Displaying X content」"Attribution: Use proper X branding." |
| (iii) 消えた・非公開・凍結のとき | **消す義務がある。期限は「できるだけ早く」、求められたら24時間以内** | Agreement IV.B "If X Content is deleted, gains protected status, or is otherwise suspended, withheld, modified, or removed from the X Applications …, you will make all reasonable efforts to delete or modify that X Content … as soon as possible, and in any case within twenty four (24) hours after a written request to do so by X or by an X user"。Policy「Content compliance」も同じ（"as soon as reasonably possible, or within 24 hours after receiving a request"）。Guidelines「Content deletion」の表は "Content is suspended/removed on X: 24 hours"。I.12 で X Content は copies and derivative works を含むので、**その人の過去の月の値と増加もすべて消す**（最新だけを消して履歴を残す形は許されない）。月1回の取得では、気づくのが最大で約1か月後になる（今の【5】の最新・前回も同じ。毎日取ると1日 約 $8.6） |
| (iv) 本人から削除を求められたとき | **24時間以内に消す** | Agreement IV.B の "within twenty four (24) hours after a written request to do so … by an X user with regard to its X Content"、Guidelines「Content deletion」"User requests deletion: 24 hours"。消した後も月次で取り直すと、また保存することになる（取らない手当てが要る）。連絡先は /about/ の「誤りの連絡先」（X の @retroeater）がある。Policy「Your privacy policy」は "before they are permitted to download, install, or sign up" のサービスの利用者向けで、登録の無いこのサイトに当たるかは書かれていない |

あわせて: 連盟プロの名前と X の ID を結び付けることは、Policy・Restricted uses「Off-X matching」の "Public data … obtained from a public, generally-available resource (such as a directory of members of a professional association)" に当たる（今の【2】と同じ）。Restricted uses「Redistribution of X content」は取った値を "should not make this data publicly available (for example, as an attachment to a blog post or in a public Github repository)" とする。

### 3. 持つ場合の形の案

共通: 3か月・1年の増加には、今月と3か月前・12か月前の値が要るので、月ごとの値を13回分（今月と過去12か月）持つ。1年の増加の順位を初めて出せるのは、始めた月の12か月後。

| 案 | 置き場・期間 | (iii)(iv) のとき | 月次の取得の変更 | 得 | 損 |
|---|---|---|---|---|---|
| A. 前回の値だけ（今のまま） | 【5】の最新・前回 | 今のまま（最新・前回を消す） | なし | 規約の決まらない点に踏み込まない。変更なし | 3か月・1年の増加の順位は作れない（1か月の増加だけ） |
| B. 履歴のシートを足す（推奨） | SNS ブックに履歴のシート（1人1月1行: 取得日・名前・X数値ID・7つの数の値。13回分を超えた古い月の行は書く実行で消す）。最新・前回は【5】のまま | 書く実行で、値を書かない状態になった人（非公開・凍結・アカウントなし・数値 ID が前と違うなど。「取得済み(アカウント名の変更)」は値を書くので残す）と対象から外れた人の行を全部消す。本人の求めは平野さんが24時間以内に行を消し、取らない印を付ける（【2】の X を「-」にするなど） | 中: `fetch_x_metrics.py` に履歴のシートの読み書きと古い月・消す人の削除、ページの生成が履歴を読む。【5】の形は変えない | 【5】の今の読み方を変えずに足せる。シートは非公開で、データの公開（再配布）にならない。857人×13回 ≈ 1.1万行でシートの上限に遠い。消す処理を1か所で確かめられる | 書く行が増え、消す処理の検査が要る。用途の説明の更新が要る |
| C. リポジトリに置く（`data/` の JSON など） | 生成物と一緒にコミット | git の履歴に残るので、消しても過去のコミットから読める（消すには履歴の書き換えが要る） | 中〜大 | 差分で変化を追える | (iii)(iv) の「消す」を満たしにくい。公開の配信に載ると Redistribution の "should not make this data publicly available" に当たりうる |

推奨は B。理由: (iii)(iv) の「その人の過去の値もすべて消す」を、行を消すだけで満たせる。シートは今の取得と同じ認証で扱え、公開もされない。

B にするときの前提（規約から）: (1) 用途の説明（Developer Console のアプリの説明）に「連盟プロの公開の数値を月1回取り、13か月分を保存して、増加の上位を公開のページに出す」を書いてから保存を始める（II.A.1・Policy「Set yourself up for success」）。(2) ページには「x年x月x日時点」の値と比べた増加であることを出す（「最新の版」の定めが数値に及ぶかは決まらないので、時点を示す）。(3) 値を書かない状態になった人は、その月の書く実行で履歴ごと消す（IV.B）。

### 4. issue・決定

- #792 にコメント https://github.com/retroeater/mj/issues/792#issuecomment-7910754690 （経過の2と3を指す。本文・状態・ラベルは変えていない）
- docs/decisions/sns.md に決定（この指示の「決定」2件）を足した。作業中の回答: なし
- 変えたのは docs/logs と docs/decisions だけ（サブエージェントのレビューの対象外）

## 報告

- 状態: 判断待ち / 続き: CHAT-1221-SNR-13
- ブランチ: work/1221-snr-terms
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1221-SNR-11.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1221-snr-terms
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #792
- 判断が必要なこと:
  - 履歴の持ち方: A（前回の値だけ、今のまま）・B（SNS ブックに履歴のシートを足し13回分を持つ。推奨）・C（リポジトリ）のどれにするか（経過「3. 持つ場合の形の案」）。規約は (i)(ii) を条文から決めておらず、(iii)(iv) は「その人の過去の値もすべて消す」（できるだけ早く、求められたら24時間以内）
  - B にするなら: Developer Console のアプリの説明に「連盟プロの公開の数値を月1回取り、13か月分を保存して、増加の上位を公開のページに出す」を足してから保存を始めてよいか（説明の更新は平野さん。Agreement II.A.1・Policy「Set yourself up for success」）
  - 本人から削除を求められたときの扱い: 24時間以内に履歴と【5】の行を消し、以後取らない印をどこに付けるか（案: 【2】の X を「-」にする）
  - 消えた・非公開・凍結に気づくのは月1回の取得のときだけ（最大で約1か月後。今の【5】も同じ）でよいか（毎日取ると1日 約 $8.6）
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
