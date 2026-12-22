# CHAT-1223-GHF-03

- 着手日時: 2026-12-23
- 対象issue: 動きの無い Open の issue（一覧は `## 報告`）
- ブランチ: work/1223-ghf-issues
- 着手時HEAD: 37307df2c10f26f33cea88c0b3aab4f95da0fae4

## 指示

【Claude作成】Claude Code 向け指示：動きの無い issue の棚卸し・ラベルの付け忘れの直し・Priority 欄の下調べ

Chat-Ref: CHAT-1223-GHF-03

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-ghf-issues を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-ghf-issues の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-ghf-issues を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
Open の issue（2026-12-23 に171件）のうち、約2か月動きの無いものを実物で確かめて閉じる候補を出し、ラベルの無いものに付け、優先度を Priority 欄で持てるようにする準備をする。平野さんは issue を見ないので、判断に要ることはすべて `## 報告` に書く。

### 決定（2026-12-23、平野さん）
- 約2か月動いていない issue を棚卸しする
- ラベルの付け忘れを知らせる仕組みを作る
- issue の Priority 欄を使う（docs/decisions/operations.md の「GitHub Projects は当面使わない」の行のうち「優先順位は issue の本文・ラベル・期日で表す」を置き換える。Projects を使わないことは変えない）
- 使っていない機能を片付ける（空のマイルストーン「2026-09 月末確認」を閉じる。Wiki と Projects の機能を切るのは平野さんが画面で行う）
- issue の画面で見る形の案（公開待ちの親 issue・保存した一覧）は採らない（平野さんは issue を見ない）

### 前提（チャット側。平野さんの決定ではない）
- 対象は、Open で `updated_at` が 2026-10-24 より前のもの（2026-12-23 の数え方で41件。手順1で数え直す）
- 閉じると決まっているもの: #104・#259（2026-12-23 の平野さんの決定。SRV の系列の次の指示で閉じる）。この指示では触らず、表に「SRV が閉じる」と書く
- 作ると決まっているので閉じる候補にしないもの: #503・#580・#337（2026-12-23 の自動化の改善案の採用分）
- 前の棚卸し: SRV の系列（CHAT-1209-SRV-07、docs/decisions/site-review.md）と、月次の #304 の (5)（90日以上更新の無い issue）。結論が出ているものは、その結論を引く
- ラベルの無い issue は12件（#797・#773・#768・#744・#726・#671・#667・#654・#614・#610・#580・#576）
- REST の issue の応答には `issue_field_values` がある。Priority の値を REST で書けるか、選択肢の名前は（要確認）
- 付け忘れを知らせる仕組みは、この指示では作らない。知らせる先の案は朝の報告の1行で、`scripts/morning_report.py` を変える CHAT-1223-AUT-02・CHAT-1223-YKW-02 のマージの後に別の指示で作る

## 手順
1. 対象の issue を1件ずつ、本文・コメントと、今のコード・文書・docs/decisions で確かめ、「閉じる候補（済んだ・重複・不要）」「残す」「ほかの系列が扱う」に分けた表を `## 報告` に全件で書く（番号・題・区分・根拠を1行ずつ）。閉じる候補は、その番号を受け皿として指す文書と issue が無いかも確かめる。本文・状態は変えず、閉じない
2. ラベルの無い issue に、既にあるラベルから「分野:」と「対象:」を付ける（書き換えの直前に `updated_at` を確かめる。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）。合うラベルが無ければ付けずに報告に書く。空のマイルストーンを閉じる
3. Priority の値を REST で読み書きできるかを、手順2でラベルを付けた issue の1件で試し、値を元に戻す。書ければ、「残す」に分けた issue と「状況: 待ち」の issue について、値の案と理由を1行ずつの表にする。値の一括の書き込みと、docs/handover.md「タスク管理」の書き換えは、平野さんの回答の後の指示で行う

## 止まる条件
- Open の件数か対象の件数が、前提と10件以上違う
- 着手中のコメントがある issue は、書き換えの対象から外して報告に書く（全体は止めない）
- Priority の値を書くのに、GraphQL か新しいトークンが要る（手順3だけやめて報告する）
- 差分が docs/decisions・docs/logs の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。閉じる候補と Priority の案は、平野さんが番号だけで答えられるように、題と理由を短く書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-GHF-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 2026-12-23: 指示欄の末尾と指示文の最後の行の一致を確かめた。同じ Chat-Ref のコミット 0件、`GHF` は同じセッションの CHAT-1223-GHF-01 だけ。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けは無い
- 数え直し: Open 167件（前提 171）、`updated_at` が 2026-10-24（UTC）より前のもの 35件（前提 41）。差は 4件・6件で、止まる条件（10件以上）に当たらない。前提の41件から減ったのは、数えた後に更新・クローズされたため（下の #104・#259・#503 など）と見られる
- 手順1: 35件の本文・コメントを全件読み、docs/decisions・docs/notes・コードの該当箇所と、Open の issue 167件の本文・コメントからの参照（1件につき新しい順でなく古い順に100コメントまで）を引いた。状態・本文は変えていない
  - 平野さんの採否が同じ日に出ていたもの: docs/decisions/automation.md「2026-12-23（CHAT-1223-AUT-03、#700）」（#225 却下、#391 保留、#337・#580 採用）、docs/decisions/cloudflare.md「2026-12-23（CHAT-1223-CFU-01…）」（#554・#262 採用、#240 検討、#17 保留）、#798 の表（#261・#280 採用）
  - 裏取り（閉じる候補）:
    - #202: `docs/notes/site-findings.md`「favicon・apple-touch-icon の扱い」に、link が無くても iOS がルートの画像を取りに来るので実害なしとある。題の meta は今どのページにも無い
    - #273: `style.css` の「印刷」の節がナビを隠す（docs/decisions/site-review.md「2026-12-10（CHAT-1210-SRV-25）」）。issue が隠すとした `#searchBoxes`・`.mj-pager` は今のページに無い
    - #281: 前提の #224 は 2026-12-09 に not planned で閉じた。取得日時は書かない作りになっている（`scripts/fetch_youtube_channels.py`、docs/notes/video-wayhome.md）
    - #282: 対象の3つのうち埋め込みカード（#278）は not planned、RSS（#275）と一問の共有（#279）は UTM 無しで作られた（`feed.xml`・JS に `utm_` は0件）
    - #291: 失敗の検知は `scripts/check_build_failure.py`・`check_bot_builds.py`、マージ済みの判定は `scripts/delete_merged_branches.py`、Chat-Ref の重複は `scripts/check_instruction.py`・`chat_ids.py` にある。issue の名前の3本（`check_delivery.py` など）は無い
    - #419: (a) の困りごとのうち「止まった指示のログが別のマージで入る」は、ログを指示ごとに cloudflare へ入れる規則（docs/notes/branch-operations.md「マージするとき」）で無くなった。ブランチ名の例は docs/instruction-template.md にある
    - #460: 目的の新サイト（#296）は閉じた。2026-11 の Search Console は、表示 54,933 のうち日本以外が 1,208（2.2%）、クリック 1,851 のうち 30（1.6%）
    - #465: 再検討のきっかけは API の上限 50,000行。2026-11 の `query-page.csv` は 2,360行
    - #468: 環境全般の記述は docs/notes/cloud-sessions.md と handover-archive-2026.md へ移り、`session-network.md` に残るのは User-Agent とシートの行番号だけ
    - #512: `scripts/sync_all_logs.py` の削除は今も cloudflare の履歴だけを見る。ただしマージしない・取り下げる指示のログも cloudflare へ入れる規則になり、新しくは起きにくい。mj-logs の側に残っているログの有無は、この環境から一覧できず確かめていない
  - 閉じる候補を受け皿として指す Open の issue・文書: 無し。根拠・経緯としての言及は #281（#239・#292・docs/notes/decisions-2026-09-13-review.md）、#282（#279）、#465（#304 のコメント）、#419（docs/instruction-template.md・docs/logs/_template.md の「(b)」）、#225（docs/notes/decisions-2026-09-13-review.md）
- 手順2: 直前に `updated_at` を確かめ、12件すべてにラベルを付けた（飛ばしたもの 0件）。着手中のコメントがあった #797・#773・#726・#671・#654・#576 は、どれも後のコメントかログで作業の完了を確かめた

  | issue | 付けたラベル |
  |---|---|
  | #797 | 分野: UI/UX、対象: pro |
  | #773 | 分野: UI/UX |
  | #768 | 分野: 整理・保守、対象: saikyo |
  | #744 | 分野: データ、対象: ouka_leagues、対象: ouka_ranking |
  | #726 | 分野: UI/UX、対象: resource_logs |
  | #671 | 分野: SEO/AIO、対象: title |
  | #667 | 分野: 整理・保守、対象: title |
  | #654 | 分野: UI/UX |
  | #614 | 分野: 整理・保守、対象: houou_results |
  | #610 | 分野: 整理・保守 |
  | #580 | 分野: 自動化 |
  | #576 | 分野: UI/UX |

  - 「対象:」に合うラベルが無かったもの: #773・#654（AI 検索）、#610（特定のページでない）、#580・#576（/study/）。前例（#586・#542・#592・#611）も「対象:」は無い
  - マイルストーン「2026-09 月末確認」: Open の issue 0件（閉じた #298 だけ）を確かめて閉じた
- 手順3: 読み取り `GET repos/retroeater/mj/issues/614/issue-field-values` は 200（値は空）。Open の167件に値の入った issue は無い。書くには欄の番号（`field_id`）が要る（GitHub の公式文書の検索結果の要約による）が、番号を返す `user/issue-fields` はこのセッションの GitHub の中継が 403 で断り（リポジトリの外の API のため）、`repos/retroeater/mj/issue-fields` は 404

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
