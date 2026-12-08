# CHAT-1208-MWG-05

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-mwg
- 着手時HEAD: 0ce2acd7ed

## 指示

【Claude作成】Claude Code 向け指示：Modern Web Guidance を「必要なときだけ引く資料」として採る決定を記録する（docs/notes/skills.md に節を1つ足す。ドキュメントだけ）
Chat-Ref: CHAT-1208-MWG-05
マージ: 承認済み（チャットで。下の「止まる条件」の条件つき。1つでも満たさなければマージせずに止まる）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-mwg を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-mwg の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1208-mwg を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1208-MWG-01 の「判断が必要なこと」(c) への回答。Modern Web Guidance（Chrome の skill 群）を、プラグインとしては入れず、必要なときだけ `search`／`retrieve` で引く資料として採る。その使い方と決めを docs/notes/skills.md に残し、MWG 系列を閉じる。コード・ページは変えない。

### 決定（2026-12-08、平野さん）
- Modern Web Guidance を、必要なときだけ `search`／`retrieve` で引く運用として採る（最小の形）。プラグインとして常時入れることはしない
- 置き場所は `docs/notes/skills.md` の短い節1つだけ。CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md には足さない
- 使う場面: 新しい操作部品（検索欄・ダイアログ・並べ替えなど）やフォーム、アニメーションを作る・直す指示で、チャット側が指示文の手順に書いたときだけ使う。デザインの基準は引き続き docs/notes/design.md が正
- 決め: `DISABLE_TELEMETRY=1` を必ず付ける。版は `@latest` ではなく 1.0.4 に固定する（上げるときは指示で明示する）。`install` はしない。`legacy-scan` の定期実行はしない
- 次の条件をすべて満たしたら cloudflare へマージしてよい。1つでも満たさなければマージせずに止まる
  - 変わるのはドキュメントだけ（`docs/notes/skills.md` の新しい節1つ、docs/decisions、docs/logs。`docs/notes/` に関連する記述があれば、その参照の一句まで）
  - 節の中身は上の決定のとおり
  - CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md は変えない
  - 同じ論点の open issue がある、または既存の記述と矛盾して判断が要るときは、マージせずに止まる

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由（CLAUDE.md「Chat-Ref」の決まりによる表）

  | 知見 | 選んだ層 | 理由 |
  | --- | --- | --- |
  | Modern Web Guidance のガイドと実装の照合から、変換中の Enter の判定が無い箇所が4つ見つかった（MWG-01〜03）。`search`・`retrieve` は1秒未満で、ガイド1本はおよそ 1.2k〜2.5k トークン（MWG-01 の Code の推定） | 文書（docs/notes/skills.md の節。場面限定の手順） | 指示文に書いたときだけ使う道具で、毎回の指示に効く規則ではないため、ガイド4文書には置かない。テスト・hook で確かめる性質のものでもない |
  | 既定でテレメトリ（Google への利用記録の送信）が有効で、`@latest` は実行のたびに npm の最新のコードを動かす | 同じ節の中の決め | 使うときに必ず見る場所に置く。使う頻度が低く、hook で止めるほどの仕組みは見合わない |

- 節に書く事実は、CHAT-1208-MWG-01 のログ（`docs/logs/CHAT-1208-MWG-01.md`。寿命で消えていれば、この前提の値を使い「要確認」と添える）で確かめて書く。チャット側が同じログで読んだ値: 版 1.0.4、発行は GoogleChrome、Apache-2.0、Node 22 以上。テレメトリは既定で有効（送信先は play.googleapis.com）で、`DISABLE_TELEMETRY=1`・`--telemetry=false`・`.mwgrc` の `"telemetry": false` で止まる。1.0.4 の `search` の JSON は `id` と `description` の2項目だけ
- コマンドの形の案（実物に合わせて直してよい）: `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 search "<クエリ>" --telemetry=false`、`DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 retrieve "<id>" --telemetry=false`。版を固定した形（`@1.0.4`）で動くことは未確認（要確認。手順2で1回だけ確かめる）
- 節に添える注意の案: ガイドの本文を公開のログ・docs に全文で写さない（要点を自分の言葉でまとめる）。`legacy-scan` は Python の生成スクリプトが出す HTML を見られず、MWG-01 では差のあった4箇所のうち1箇所しか拾わなかった。npm に届かないときは別の入手手段を試さずに止まる
- 節の置き場所の案: `## plugin の扱い` の後か `## コンテキストの負荷` の前に、独立した節（例「## Modern Web Guidance（必要なときだけ引く資料）」）として置く。plugin ではないので `## plugin の扱い` の中には入れない。題と位置は実物に合わせてよい
- skills.md は作業ログを出典にしない書き方にする（ログは定期削除で消えるため。節だけで使い方が分かるように書く）
- `legacy-scan` のほかの指摘（`toSorted`・`toReversed`、`sibling-index()`、Scroll-driven animations）を直すかは、平野さんは判断していない（MWG-01 の Code の所見は「見送りでよい」）。この指示では扱わず、節にも書かない
- MWG-04 の「判断が必要なこと」（続きの指示の本数の知らせ）には、残件が無いので続きは要らない

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。語は `modern-web-guidance`・`Modern Web Guidance`・`Baseline`）、あれば止まって報告する。あわせて、CHAT-1208-MWG-04 のログの `## 報告` の状態を「完了」に、「判断が必要なこと」を「なし（回答: 残件が無いので続きは要らない。2026-12-08、平野さん）」に直す
2. `docs/notes/skills.md` の今の内容（とくに「plugin の扱い」「コンテキストの負荷」）と、`docs/notes/` のほかの文書に Modern Web Guidance・Baseline・外部の道具の実行に触れた記述が無いかを読む。版を固定したコマンド（`search` を1回。クエリは任意）が動くことを確かめ、結果（成否・所要時間）をログに書く。そのうえで節を足す。足した節の全文を `## 経過` に引用する
3. docs/decisions の該当の分野のファイルに決定を足し、止まる条件に当たらなければ、CLAUDE.md「ブランチ運用」と docs/notes/branch-operations.md「マージするとき」のとおり cloudflare へマージする

## 止まる条件
- 0章の確認が一致しない
- 同じ論点の open issue がある
- 追記先（docs/notes/skills.md・docs/decisions）の今の記述と決定が矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張してよい。処理を報告に書く）
- 版を固定したコマンドが動かない（npm に届かない・1.0.4 が取れない・認証や対話の入力を求められる）。別の入手手段は試さず、節も足さずに、マージせずに止まる
- 差分が次の範囲を超える: `docs/notes/skills.md`、`docs/notes/` のほかの文書の参照の一句、docs/decisions、docs/logs。範囲の外（CLAUDE.md・docs/handover.md・docs/notes/chat-side-operations.md・docs/instruction-template.md・スクリプト・hook・ワークフロー・`.claude/`）の食い違いは直さずに報告に書く
- `npx modern-web-guidance … install`・`claude plugin install`・`npx skills add` はしない（skill やプラグインを入れると、ほかの指示の振る舞いが変わるため。決定は「入れない」）
- テスト（`python3 -m unittest discover -s scripts/tests`。文書を確かめるテストを含む）が失敗した
- 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` で確かめる）が `docs/notes/skills.md` の同じ節の辺りを変えている、または取り込みで衝突する（別の節の変更では止まらず、ログに書く）
- origin/cloudflare の取り込みで衝突したとき: 両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突は除く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-MWG-05.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 0章: ログの「指示」欄の末尾が指示文の最後の行（「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」）と一致した
- 同じ Chat-Ref のコミット: なし。`MWG` は CHAT-1208-MWG-01〜04 と同じチャットの続きの連番
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- 作業ブランチ: work/1208-mwg を origin/cloudflare（0ce2acd7ed）へ早送りして使った
- 未マージの work/ ブランチで `docs/notes/skills.md` を変えているもの: なし

### 手順1: issue の検索・MWG-04 の報告
- `is:issue` で、クローズ済みを含めて検索した
  - `modern-web-guidance`: 0件
  - `"Modern Web Guidance"`: 0件
  - `Baseline`: 16件。open は #105 だけで、主題は Speculation Rules（別の論点）。止まる条件に当たらない
- CHAT-1208-MWG-04 のログの `## 報告` を直した: 状態「完了」、判断が必要なこと「なし（回答: 残件が無いので続きは要らない。2026-12-08、平野さん）」

### 手順2: 既存の記述・コマンドの確認・節の追加
- `docs/notes/skills.md`: 「plugin の扱い」は claude.ai のアカウントの plugin の扱いで、npx で引く資料とは別。矛盾する記述は無い。「コンテキストの負荷」も矛盾しない
- `docs/notes/` のほか: Modern Web Guidance に触れた記述は無い。Baseline は cloudflare.md の「見送り」の表と lighthouse の参照だけで、決定と食い違わない。参照の一句を足す箇所は無い
- 節に書いた事実は CHAT-1208-MWG-01 のログ（残っていた）で確かめた: 版 1.0.4、発行 GoogleChrome、Apache-2.0、Node 22 以上、テレメトリ既定で有効（play.googleapis.com）、止め方3つ、`search` の JSON は `id` と `description` だけ
- 版を固定したコマンド: `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 search "<クエリ>" --telemetry=false` は終了コード 0、所要 2.72 秒（初回の npm からの取得を含む）。`--version` は 1.0.4。認証・対話の入力は求められなかった
- `retrieve` は版を固定した形では実行していない（指示は `search` 1回）。形は MWG-01 で確かめた形に版を付けただけ
- 節は「## rules（.claude/rules/）」の後ろ、「## コンテキストの負荷」の前に独立した節として足した（コミット cc58ce1969）。全文:

> ## Modern Web Guidance（必要なときだけ引く資料）
>
> Chrome の Modern Web Guidance（https://developer.chrome.com/docs/modern-web-guidance 、npm の `modern-web-guidance`。発行 GoogleChrome、Apache-2.0、Node 22 以上）は、plugin・skill として入れず、必要なときだけ `npx` でガイドを引く（2026-12-08 の決定。docs/decisions/operations.md）。
>
> - 使う場面: 新しい操作部品（検索欄・ダイアログ・並べ替えなど）・フォーム・アニメーションを作る・直す指示で、チャット側が指示文の手順に書いたときだけ。デザインの基準は docs/notes/design.md が正
> - 引き方（版は 1.0.4 に固定。上げるときは指示で明示する）:
>   - `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 search "<英語のクエリ>" --telemetry=false` — 候補の JSON（`id` と `description` だけ。似ている順）
>   - `DISABLE_TELEMETRY=1 npx --yes modern-web-guidance@1.0.4 retrieve "<id>" --telemetry=false` — ガイドの Markdown（1本でおよそ 5〜10KB。大きい `js` は約 30KB）
>   - どちらも取得済みなら1秒前後、初回は npm からの取得を含めて数秒。`search` はパッケージ内の索引で引き、ネットワークを待たない
> - 決め:
>   - `DISABLE_TELEMETRY=1` と `--telemetry=false` を必ず付ける（既定でテレメトリが有効で、利用記録を play.googleapis.com へ送る。`.mwgrc` の `"telemetry": false` でも止まる）
>   - `@latest` は使わない（実行のたびに npm の最新のコードを動かすため）
>   - `install`（skill の導入）はしない。入れるとほかの指示の振る舞いが変わる
>   - `legacy-scan`（古い書き方の洗い出し）は定期実行しない。使うときも、Python の生成スクリプトの中の HTML は見られず、決まった形しか拾わない（検索欄の変換中の Enter の判定漏れは4箇所のうち1箇所しか拾わなかった）ので、grep での洗い出しと併せる
> - 注意:
>   - ガイドの本文を公開のログ・docs に全文で写さない（mj-logs は public。要点を自分の言葉でまとめる）
>   - npm に届かないときは、別の入手手段（git clone・ミラー）を試さずに止まって報告する
>

### 手順3: 決定・マージ
- docs/decisions/operations.md に「2026-12-08（CHAT-1208-MWG-05）」を足した
- テスト `python3 -m unittest discover -s scripts/tests`: 2826件すべて通過。check-runs（check）: success
- 再 fetch で `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`git push origin work/1208-mwg:cloudflare` でマージした（0ce2acd7ed..e5a08fe33c）
- 差分の範囲: `docs/notes/skills.md`（節1つ）、docs/decisions/operations.md、docs/logs（MWG-04・MWG-05）だけ。ガイド4文書・スクリプト・hook・ワークフロー・`.claude/` は変えていない

## 報告

- 状態: 完了
- ブランチ: work/1208-mwg
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1208-MWG-05.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-mwg
- 確認用URL: なし（ドキュメントだけで、ページは変わらない）
- マージ: 済（0ce2acd7ed..e5a08fe33c）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: `retrieve` を版を固定した形（`@1.0.4`）では実行していない（指示は `search` 1回。同じパッケージの別の命令）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 003dea97）: https://github.com/retroeater/mj-logs/tree/main/guide/003dea97

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/003dea97/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
