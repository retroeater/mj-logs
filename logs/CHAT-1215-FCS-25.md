# CHAT-1215-FCS-25

- 着手日時: 2026-12-15（JST）
- 対象issue: #376
- ブランチ: work/1215-fcs-eval

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（Q2）の性能と限界を、客観的な指標で切り口ごとに出す（調べだけ、#376）
Chat-Ref: CHAT-1215-FCS-25
マージ: ドキュメントのみ（ログと調べの結果の文書。規則を変えない）なので cloudflare へ入れてよい
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-eval を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
「この予測はどれくらい当たるのか」と聞かれたときに誠実に答えられるよう、また平野さんがモデルの性能と限界を理解できるよう、公開中の昇降級予測（Q2）の当たり具合を、客観的な指標で切り口ごとに出す。どの数を外に出すかは、結果を見て平野さんが決める。ページ・計算・生成物は変えない。

### 決定（2026-12-15、平野さん）
- 較正・Brier スコア・時点（節）・ほかの客観的な指標を、それぞれの切り口から出す（採る部分の検討と、モデルの性能・限界の理解のため）
- 次の2つの問いに数で答える: (1) 「その時点の順位だけで決める単純な予測」より精度が高くなるのか (2) 点数のばらつきに正規分布を採っているが、実際の1節の点はプラマイゼロ付近がいちばん多い形か（正規分布に近いか）

### 前提（チャット側。平野さんの決定ではない）
- 既にある結果: CHAT-1210-BDR-05（半期 B1〜E3、N = 10000、σ は1ファイル抜き）で、基準・Q0（順位と枠の差ごとの過去の割合）・Q1・Q2 の Brier スコア・対数損失・較正の表を節ごとに出している。CHAT-1210-BDR-06 で A1・A2 も確かめた。これを土台にし、同じ数を出し直すときは今の公開の計算（N = 1,000,000、`prob/<期>.json`）で出す。足りない切り口を足す
- 評価に使う確率は、公開中の `houou/forecast/prob/<期>.json`（過去の期の全時点）をそのまま使う案（要確認）。σ を全期のデータから決めているので、そのまま測ると少し良く見える（当てはめたデータで測る）。その差を見るため、σ を評価する期を抜いて決め直した場合（1期抜き）とも比べる。計算が重ければ N を下げてよい（N を報告に書く）
- 進行中の期（第43期後期）は結果が出ていないので評価に入れない
- 切り口（案。実物に合わせて足し引きしてよい）:
  1. 比べる相手: 基準（全員に枠の割合）・**順位だけの単純な予測（その時点で枠の内なら 1、外なら 0）**・**順位だけの確率（その時点の順位ごとの過去の昇級・降級の割合、1期抜き）**・Q0・Q2（公開中）
  2. 指標: Brier スコアと、基準に対する改善の割合（Brier skill score）・対数損失（0 と 1 は端を丸める。丸め方を書く）・AUC（昇級した選手を確率の高い順に並べられているか）・参考として「50% を境にした的中率」（誤解を招きやすい指標であることを併記）
  3. 時点: 第k節の終了時点ごと（半期は第1〜4節、通年は残りの節数ごと）
  4. 側とリーグ: 昇級・降級を分け、A1・A2・B・C・D・E の層ごと（件数が少ない層は件数を添える）
  5. 較正: 確率の帯ごと（ページの表示に合わせて「<1%」「1〜10%」…「90〜99%」「>99%」）の件数・確率の平均・実際の割合。特に「<1%」「>99%」と出した選手が実際に外れた件数（ページで断定に見える表示の外れ）
  6. 外れの例: 確率が 5% 以下で昇級・降級した、95% 以上で外れた件の件数と、その期・リーグ・節（選手名はログに書かない）
- 点数のばらつき（問い2）: 1節あたりの点の増分（半期・通年それぞれ、途中抜けを除く）について、件数・平均・中央値・最頻の区間・標準偏差・歪度・尖度・分位点（1・5・25・50・75・95・99%）、±1σ・±2σ・±3σ に入る割合と正規分布の値（68.3・95.4・99.7%）の比較、区間ごとの度数の表（20点刻みなど）を出す。あわせて (a) 残りの節数 k の合計の標準偏差が σ√k に近いか（節をまたいでばらつきが足し合わさるか） (b) 前の節の点と次の節の点に相関があるか（強い選手は続けて勝つか） (c) リーグの層で σ が違うか、を出す
- 結果は `docs/notes/houou-forecast-eval.md`（新規）に表でまとめ、ログには要点を書く。分析のスクリプトは作業ブランチに置き、マージしない（ドキュメントだけをマージする）。結論の文は「数がこうだった」までにし、何を外に出すかの推奨はチャット側が出す

## 手順
1. #376 に着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1210-BDR-05・06 のログと docs/decisions/houou.md の BDR・FCS の節を読み、既にある数と足りない切り口を整理してログに書く
2. 上の切り口と点数のばらつきの数を出し、`docs/notes/houou-forecast-eval.md` にまとめる（各表に、対象の期・件数・N・σ の決め方を添える）
3. docs/decisions/houou.md にこの指示の決定の節を足し、文書とログを cloudflare にマージする。#376 に要点をコメントする（#376 は閉じない）

## 止まる条件
- #376 が Open でない、または他のセッションの着手中のコメントがある
- 計算に要る過去の期のデータ（`prob/<期>.json` や順位変動のデータ）が読めない、または件数が CHAT-1210-BDR-05・06 と大きく食い違う（食い違いの表を書いて止まる）
- 変わるのが docs/（docs/decisions/・docs/logs/・`docs/notes/houou-forecast-eval.md`）のほかに及ぶ
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（問い1・2 への数での答えを、それぞれ数行で書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8e146cb7）: https://github.com/retroeater/mj-logs/tree/main/guide/8e146cb7

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8e146cb7/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/784153b4.md
