# CHAT-1213-SNU-07

- 着手日時: 2026-12-13
- 対象issue: なし
- ブランチ: work/1213-snu
- 着手時HEAD: 320c555

## 指示

【Claude作成】Claude Code 向け指示：最強戦ファイナルの日程の誤り（12/13・14 → 正しくは 12/12・13）で直しが要る所を洗い出す（調査だけ。何も直さない）
Chat-Ref: CHAT-1213-SNU-07
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1213-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026年度の最強戦ファイナルの日程が、シートなどに1日ずれて入っていた（1st Stage が 12/13、2nd Stage が 12/14。正しくは 12/12 と 12/13）。直す前に、直しが要る所を全部洗い出して、誰が・どの順で直すかを一覧にする。この指示では何も直さない（シート・カレンダー・コード・生成物・文書を変えない。変わるのはログだけ）。

決定（2026-12-13、平野さん）

* ファイナルの日程は 12/13-14 ではなく 12/12-13 だった。修正が必要な箇所を洗い出す（平野さんが挙げた例: 成績 > 最強戦、ABEMA、mj_竹書房 など）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: まず調査だけの指示にした（直す所と順が分かってから、平野さんの手作業と直しの指示に分ける）
* 「12/12-13」は、1st Stage が 2026-12-12、2nd Stage が 2026-12-13 の意味と読んだ。ファイナルトーナメントの決勝など、同じ日程のほかの対局の行があるか、その日付が何になっているかは聞いていない（要確認）
* チャット側が mj-logs のガイド（3683778d）で読んだ、日付が効く所（実物で確かめる）:
   * saikyo/ の対局・卓のページのファイル名は対局日から決まる（docs/notes/saikyo-page-design.md「アンカー」: 対局識別子は `YYYYMMDD`、同じ識別子の2つ目以降は枝番）。今の本番は 1st Stage が `saikyo/2026/20261213*.html`（対局と a〜d の4卓）、2nd Stage が `saikyo/2026/20261214*.html`（対局と a・b の2卓。2026-12-13 の再生成 27d194d で新しくできた）。日付を直すと 1st Stage が `20261212*`、2nd Stage が `20261213*` になり、今 1st Stage のページがある URL に 2nd Stage が入る見込み
   * ABEMA ブックは卓の鍵（年度・対局日・対局・ステージ・卓）で引く。【2】は機械が作り直し、【3】手動補正は自動では直らない（docs/notes/abema-book.md「「最強戦」シートの鍵の列を直すとき」）
   * pro/ の今後の予定・`pro/plans.json`・各選手の `plans.ics`・質問欄の予定のデータは、saikyo/ の生成物から最強戦の卓を読む（docs/notes/pro-pages.md、docs/notes/github-actions.md の regenerate-saikyo.yml の行）
   * 毎朝のテキスト速報の読み取り（docs/notes/research-candidates.md「D のテキスト速報」）が対局日を照合に使うかは読み切れていない（要確認）
* カレンダー「mj_竹書房」は、ガイドの文書（docs/notes・docs/decisions・handover）に記述が見つからなかった。チャット側のカレンダーのコネクタからも見えない。リポジトリのどのスクリプト・ワークフローが書くか、手入力のカレンダーかは分からない（要確認）
* 12月の Actions の使用量は含まれる分を超えている。ワークフローの手動実行は、書かない実行（dry-run）に限り、合計2回まで。シートが読めないときは、生成物（27d194d の saikyo/・pro/）と直近の run のログから分かる範囲で書き、読めなかった所を「未確認の項目」に書く

手順

1. 元データで、対局日が 2026-12-12・13・14 の最強戦の行を洗う。全件を表に書く（どこの・どの行〈対局・ステージ・卓〉・今の日付・正しい日付の案・誰が直すか）
   * 「最強戦」シート（1st Stage・2nd Stage と、同じ日程のほかの対局の行）
   * ABEMA ブックの【1】【2】【3】（【3】手動補正にこの日程の行があるか。【2】は作り直しで直るか）
   * 調べものの候補タブ（テキスト速報の行）と、連盟の予定表シート・「mj_放送対局」に最強戦のこの日程の予定があるか
2. リポジトリで、この日程に触れる所を洗う（`20261212`・`20261213`・`20261214`・`2026-12-12`〜`2026-12-14`・「12月12日」〜「12月14日」と「竹書房」）。生成物と、生成物でないもの（scripts/・data/・workers/・assets/・.github/・docs/〈docs/logs を除く〉）に分けて書く
   * 「mj_竹書房」を書く・読むスクリプト・ワークフロー・ページ（/calendar/ の行を含む）があるか。無ければ「リポジトリからは書いていない（手入力のカレンダーの見込み）」と書く
   * テキスト速報の読み取りが対局日を照合に使うか
3. シートの日付を直して再生成したときに何が起こるかを、コードを読んで書く（実行はしない）
   * できるページ・消えるべきページ・中身が入れ替わる URL の一覧（`saikyo/2026/20261212*`・`20261213*`・`20261214*`。枝番の付き方を含む）
   * 再生成は、要らなくなったページ（`20261214*.html` の3つと `20261213-s1-c.html`・`-d.html` など）を自分で消すか。消さないなら、消す手順と、サイトマップ・`#saikyo_anchor_map`・転送（docs/notes/redirects.md）の扱い
   * 再生成で自動で直る所（年度の一覧・個人成績・ランキング・対戦成績・過去の卓のページの「他の対局」・pro/ の今後の予定・plans.json・plans.ics・質問欄の予定のデータ・サイトマップ）と、自動では直らない所
   * 直す順の案（例: 「最強戦」シート →【3】→ regenerate-saikyo.yml を abema: update・regenerate ありで1回 → 要らないページの扱い → 本番の確かめ）と、順を誤ると起こること

結果は、「直す所／今の値／正しい値／誰が直すか（平野さんの手作業・再生成で自動・Code の直しの指示が要る）／直す順」の表にまとめて報告に書く。

止まる条件

* 調査のためにシート・カレンダー・ワークフロー（書く実行）・生成物を変える必要が出た（変えずに、分かった所までを書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-SNU-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac845b61）: https://github.com/retroeater/mj-logs/tree/main/guide/ac845b61

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac845b61/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
