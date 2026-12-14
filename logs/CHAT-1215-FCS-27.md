# CHAT-1215-FCS-27

- 着手日時: 2026-12-15（JST）
- 対象issue: #376
- ブランチ: work/1215-fcs-ans

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の「どれくらい当たるか」への答え方の文面と表を docs に控え、欠場を σ に含める方針を記録する（docs だけ、#376）
Chat-Ref: CHAT-1215-FCS-27
マージ: ドキュメントのみ（docs/notes/houou-forecast-eval.md・docs/decisions/houou.md・ログ。規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-ans を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-FCS-26 の判断待ちへの答え。「この予測はどれくらい当たるのか」と聞かれたときの答え方を、数を埋めた文面と表にして `docs/notes/houou-forecast-eval.md` に控える。あわせて、σ の母集団に欠場を含める方針を記録する。ページ・計算・生成物は変えない。

### 決定（2026-12-15、平野さん）
- σ の母集団から欠場（1節の増分がちょうど 0.0・−150.0 の節）を除かない。欠場等もこの割合で起きうる、という意味ですべて残す方針とする（FCS-26 の判断待ち「σ の母集団から欠場を除くか」への答え）
- 外に出す数は、較正を主にし、時点と限界を添える。50% を境にした的中率は出さない（FCS-25・26 の判断待ち「どの数を外に出すか」への答え）
- 文面と表は docs に控えるだけで、ページには書かない（聞かれたときに、この文面でぶれずに答える）
- ○ の中身は何通りか用意する: 短い答え用（1通り）・表（5通り）・限界の一文

### 前提（チャット側。平野さんの決定ではない）
- 数は FCS-25・26 で出した公開中の計算（`prob/<期>.json`、N = 1,000,000、σ は公開と同じ）の較正から取る。足りなければ FCS-25 の作業ブランチの分析のスクリプト（`git show c04e5f8443:scripts/houou_forecast_eval.py` など）で出し直してよい（スクリプトはマージしない）
- 文面の案（○ を数で埋める。言い回しは整えてよい。変えたら報告に書く）:
  - 短い答え: 「過去の期（第23期以降）で、たとえば昇級の確率が 30% 前後と出た選手のうち、実際に昇級したのは ○%でした。全員に同じ確率を付けた場合と比べると、誤差は第1節の後で約 ○割、最終節の前で約 ○割減ります。選手の実力差や終盤の打ち方は入れていない単純なモデルなので、あくまで目安です。」
  - 限界の一文: 「<1% と出ても起きたことがあります（過去 ○件。全 ○件のうち）。」（分母は「<1%」と表示した件数）
  - 表（5通り）: 確率の帯 約10%・30%・50%・70%・90%（帯の幅を書く。例 25〜35%）ごとに、件数・確率の平均・実際の割合。昇級と降級を分け、全節をまとめた行と第4節の後（半期の最終節の前）の行を出す。件数が少ない帯は件数を添える
- 半期（B1〜E3）と通年（A1・A2）で数が大きく違えば分けて書く（通年の降級は 60〜99% の帯で実際が 4.5〜10 ポイント低い、FCS-25）
- 置き場所は `docs/notes/houou-forecast-eval.md` の先頭近くの「答え方」の節（今の要点の節があればその直後）

## 手順
1. CHAT-1215-FCS-26 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-FCS-27` を足す。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 上の文面の ○ と表を数で埋めて `docs/notes/houou-forecast-eval.md` に「答え方」の節を足す。docs/decisions/houou.md に上の決定の節を足す
3. テストと公開対象の検査（check）を回し、ブランチの差が docs だけであることを確かめて cloudflare にマージする。#376 に要点をコメントする（#376 は閉じない）

## 止まる条件
- #376 が Open でない、または他のセッションの着手中のコメントがある
- 較正の数が FCS-25 の表と食い違う（食い違いの表を書いて止まる）
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- ブランチの差が docs/（docs/decisions/・docs/logs/・docs/notes/houou-forecast-eval.md）のほかに及ぶ
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（埋めた後の短い答えと限界の一文をそのまま書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-27.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子: `git log --all --grep "CHAT-1215-FCS-27"` は0件
- 作業ブランチ: `git fetch --prune` の後、origin/work/1215-fcs-ans・ローカルともに無かったため `git checkout -b work/1215-fcs-ans origin/cloudflare`（ログの先行 push a6da305d93）
- 0章（指示欄の末尾）: 指示欄の最後の行は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- #376: state は open。最後のコメントは CHAT-1215-FCS-26 の結果（このセッション）で、他セッションの着手中なし。着手中のコメントを書いた（id 7716794050。本文・状態・ラベルは変えていない）
- CHAT-1215-FCS-26 のログの状態を「判断待ち / 続き: CHAT-1215-FCS-27」にした

### 1. 数の出し方

- FCS-25 のスクリプトを `git show c04e5f8443:scripts/houou_forecast_eval.py` で scratchpad に写し、その `load`・`records`（公開中の prob をそのまま読む）を使う使い捨ての集計（scratchpad の answer.py。リポジトリには入れていない）で出した。`load` が445表すべてで prob の入力のハッシュの一致を確かめている
- 較正の照合（止まる条件）: 「<1%」の件数と起きた件数は、半期 昇級 8569・23、降級 9725・27、通年 昇級 1009・3、降級 947・7 で、FCS-25 の「D」の表と一致。半期の第1節の BSS も昇級 0.118・降級 0.096 で FCS-25 と同じ。食い違いなし
- 帯は「以上〜未満」（約30% は 0.25 ≤ p < 0.35）。「最終節の前」は残り1節（半期は第4節の後、通年は最後の節の1つ前）
- 半期と通年は分けた: 通年は 70% 前後の帯で実際が 61.7%（昇級、81件）・60.2%（降級、93件）と半期（70.5%・67.6%）から離れ、最終節の前の帯ごとの件数が 6〜37件と少ないため。表は半期を主にし、通年は件数を添えて別の表にした
- 短い答えの数: 「30% 前後」は半期・通年の昇級の全節（5,796件、確率の平均 29.6%、実際 29.2% → 「29%」）。「誤差が減る割合」は半期の昇級と降級をまとめた BSS（第1節の後 0.1085 → 「約1割」、第4節の後 0.5541 → 「約5.5割」）
- 限界の一文の数: 「<1%」と表示した 20,250件（半期・通年、昇級・降級）のうち起きたのは60件（選手43人）
- 文面の言い回しの変更: 短い答えの「30% 前後」の後に帯の幅「（25〜35%）」を足し、割合の後に括弧で % を添えた（「約1割（11%）」「約5.5割（55%）」）。5.5割は「約○割」の形を保つための書き方。限界の一文は案のまま
- 欠場を除いた場合の節の冒頭に、方針「除かない」（2026-12-15 の決定）を1文足した

### 2. 検査とマージ

- テスト: `python3 -m unittest discover -s scripts/tests` OK（skipped=1）、`node --test scripts/tests/js/*.test.js` pass 195・fail 0
- check-assets: 7e2fcd8f20 で run 49415232203 success
- マージ直前に再 fetch し、`git merge-base --is-ancestor origin/cloudflare HEAD` は真。差は docs/decisions/houou.md・docs/logs/CHAT-1215-FCS-26.md・docs/logs/CHAT-1215-FCS-27.md・docs/notes/houou-forecast-eval.md の4つ（docs だけ）
- `git push origin work/1215-fcs-ans:cloudflare` で `91e0af19b0..7e2fcd8f20`
- #376 に要点をコメントした（id 7716895427。issue は閉じていない）
- 作業ログの節の書き換えは無し（追記のみ）。サブエージェントのレビューは、コード・生成物・ワークフロー・配信設定を変えていない（docs のみ）ため行っていない

## 報告

- 状態: 完了
- ブランチ: work/1215-fcs-ans
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-FCS-27.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-fcs-ans
- 確認用URL: なし（ページ・生成物は変えていない）
- マージ: 済（`91e0af19b0..7e2fcd8f20`）。マージ前: テスト OK（Python・JS 195）、check-assets run 49415232203 success。差は docs だけ（docs/decisions/houou.md・FCS-26 と FCS-27 のログ・docs/notes/houou-forecast-eval.md）
- 埋めた短い答え（docs/notes/houou-forecast-eval.md「答え方」）:
  「過去の期（第23期以降）で、たとえば昇級の確率が 30% 前後（25〜35%）と出た選手のうち、実際に昇級したのは 29% でした。全員に同じ確率を付けた場合と比べると、誤差は第1節の後で約1割（11%）、最終節の前で約5.5割（55%）減ります。選手の実力差や終盤の打ち方は入れていない単純なモデルなので、あくまで目安です。」
- 限界の一文:
  「<1% と出ても起きたことがあります（過去 60件。全 20,250件のうち）。」
- 表: 5帯（約10%〜約90%、帯は「以上〜未満」）×（昇級・降級）×（全節・最終節の前）。半期を主の表にし、通年は件数が少なく 70% 前後で実際が 60% 台に下がるため別の表にした
- 較正の照合: FCS-25 の表と一致（「<1%」の件数・起きた件数、第1節の BSS）。食い違いなし
- 欠場: σ の母集団から除かない方針を、同じ文書の「欠場を除いた場合」と docs/decisions/houou.md に記録した
- issue: #376（open。コメント 7716794050〈着手中〉・7716895427〈結果〉）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 0f66ea64）: https://github.com/retroeater/mj-logs/tree/main/guide/0f66ea64

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/0f66ea64/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
