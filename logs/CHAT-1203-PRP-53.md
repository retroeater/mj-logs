# CHAT-1203-PRP-53

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp
- 着手時HEAD: 6979de9cd

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開のブランチの差分全体のレビュー（読むだけ。直さない。変わるのはログだけ） Chat-Ref: CHAT-1203-PRP-53 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開のブランチ work/1101-prp-pub のコードを、cloudflare に入れる前に一度通してレビューする（2026-12-03 の決定「公開のマージとは別に、差分全体のレビューだけの指示を先に出す」）。見つけたことは直さずにログに書き、次の指示（第1弾の組み立て）で直す。公開のブランチには push しない。
決定（2026-12-03、平野さん）

* 第1弾は、CHAT-1203-PRP-52 の案1で入れる（cloudflare から分けたブランチに公開のブランチを merge し、公開の段だけを戻すコミットを1つ足す。公開の日はその戻しを revert する）
* AI 検索のカードの写真と「ほか N件」（`assets/top_ask.js`）は第1弾で先に入れる（PRP-52 の判断の1つ目への回答）
* `/pro/*/plans.ics` には `_headers` で `X-Robots-Tag: noindex` を付ける。公開の後も外さない
* 差分全体のレビュー（この指示）を先に済ませてから、第1弾を組み立てる
* pro/ のトップの「きょう」（今日の誕生日・今日の対局・放送）は外す。サイト全体のトップ（top/）で扱う（同日の「pro/ のトップに乗せる」を置き換え）
* 比較ページ（pro/compare/）への導線は pro/ のトップに置かず、個別ページの「ほかの選手と比べる」からだけにする
* （この指示では上の決定を実装しない。docs/decisions への記録も次の指示〈第1弾の組み立て〉で行う）

前提（チャット側。平野さんの決定ではない）

* 対象: `git diff $(git merge-base origin/cloudflare origin/work/1101-prp-pub) origin/work/1101-prp-pub` のうち、生成物（pro/<slug>/ ほかワークフローが書くページ・JSON・サイトマップ）と docs/logs を除いたもの（PRP-52 では 106 ファイル）。docs/notes・docs/decisions は、コードの説明と食い違う所だけ見る
* 特に見る5コミット（レビュー未済）: a84986e11・3de9e8846・2bae40d82・d166e869e・0b323c0a2（PRP-52 の表1の区分を参照）
* 観点（チャット側の案。足してよい）: (1) 動きの誤り・境界の扱い（空・重複・改名・退会・予定の無い選手・1語の名の選手） (2) 生成する HTML・JSON・.ics・`_redirects` のエスケープと、外から来る値（シート・楽天・YouTube）の扱い (3) 公開中のページ（houou/・ouka/・jwrc/・wrcr/・saikyo/・title/・live/・帰り道・ナビの AI 検索）の動きが変わる所。案1で戻す「公開の段」の箇所（PRP-52「手順2 (a)」の一覧）が漏れなく1つのコミットで戻せるか (4) ワークフロー（`regenerate-page.yml` の楽天の取得・Secret の扱い・push の段）と Sheets API の読み取りの回数 (5) テストが本番のデータに依存していないか・足りないテスト (6) CLAUDE.md「コード規約」に外れる所（`簡略化:` の書き忘れ・後のための抽象化など）
* 重さの分け方: 「マージ前に直す」（誤り・安全・公開中のページの見え方）／「第1弾の中で直してよい」（未公開の pro/ の中だけ）／「後でよい」（体裁・文書）
* 見つけたことの直しの案は、第1弾の組み立ての指示に入れられる大きさ（ファイルと関数、行番号）で書く

手順

1. 公開のブランチ（origin/work/1101-prp-pub）をローカルの別の作業ツリーか detached で取り出し、CLAUDE.md に書かれたテスト（Python・Node とも）を全部回して、件数・失敗・飛ばしたものを表にする。失敗があれば原因を書く（直さない）
2. 上の対象を観点 (1)〜(6) でレビューし、見つけたことを「重さ・ファイル:行・関数・何が起きるか（入力の例）・直しの案・PRP-52 の区分（第1弾／公開の段／別のブランチ）」の表に全件書く。特に見る5コミットは、1件ずつ「見た・問題なし／問題あり」を書く
3. 案1で戻す「公開の段」の箇所の一覧（PRP-52「手順2 (a)」）を実物と照らし、漏れ・余分・戻すと壊れる依存があれば書く。戻しの対象のファイルと関数の確定した一覧を表にする（次の指示でそのまま使う）

止まる条件

* origin/work/1101-prp-pub がリモートに無い、または PRP-52 の時点（1d99c8686）から変わっていて、変わった分がこの指示の対象を大きく変える（docs だけの変更なら止まらず、ログに書く）
* 対象の issue（#641）に他セッションの着手中コメントがある（そのときもログだけのレビューは進め、報告に書く）
* ログのほかに変更が要ると分かった（変えずに報告する）
* 本番・外部の API（Sheets・楽天・YouTube・Anthropic）を呼ぶ実行が要ると分かった（費用と書き込みを避けるため。呼ばずに、呼べば分かることとしてログに書く）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は `## 経過` に全件で書き、「判断が必要なこと」には「マージ前に直す」の件数と、平野さんの判断が要るものだけを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-53.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示欄の末尾: 指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は4行とも有る
- 同じ Chat-Ref のコミット: 無し
- 作業ブランチ: origin/work/1203-prp はマージ済み、ローカルの work/1203-prp も origin/cloudflare の祖先 → `git checkout work/1203-prp`（既に上）のうえ `git merge --ff-only origin/cloudflare`（6979de9cd）
- origin/work/1101-prp-pub は 1d99c8686 のまま（PRP-52 の時点から変わっていない）
- #641: 最後のコメントは PRP-52 の判断待ち（このセッション）。他セッションの着手中は無し。着手中のコメント: https://github.com/retroeater/mj/issues/641#issuecomment-7368949061
- 公開のブランチは scratchpad の別の作業ツリー（`git worktree add --detach`）で取り出した。外部の API を呼ぶ実行（生成・ワークフロー）はしていない

### 手順1: テスト（公開のブランチ 1d99c8686）

| テスト | 件数 | 成功 | 失敗 | 飛ばした |
|---|---|---|---|---|
| `python3 -m unittest discover -s scripts/tests` | 2,583 | 2,583 | 0 | 0 |
| `node --test 'workers/ask/test/*.test.mjs'` | 243 | 242 | 1 | 0 |
| `node --test 'workers/pros-redirect/test/*.test.mjs'` | 8 | 8 | 0 | 0 |
| `node --test 'workers/scheduler/test/*.test.mjs'` | 47 | 47 | 0 | 0 |

- 失敗の1件: `workers/ask/test/members.test.mjs` がファイルの読み込みの時点で `TypeError: Cannot convert undefined or null to object`（24行 `Object.keys(schedule.members)`）。コミット済みの生成物 `workers/ask/data-schedule.json` に `members` が無い（キーは version・asof・contests・aliases・events・plans だけ。cloudflare と同じ）。公開のブランチに cloudflare を取り込んだとき、cloudflare の毎日の再生成（members を書かない古い生成）の `data-schedule.json` が入ったため。テストが本番の生成物に依存している（下の所見の表）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 6979de9c）: https://github.com/retroeater/mj-logs/tree/main/guide/6979de9c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/6979de9c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
