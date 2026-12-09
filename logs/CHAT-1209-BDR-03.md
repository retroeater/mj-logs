# CHAT-1209-BDR-03

- 着手日時: 2026-12-09
- 対象issue: #735
- ブランチ: work/1209-bdr
- 着手時HEAD: e08b399fc1

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦の半期のリーグで、各節の終了時点の点から最終ボーダーを予測するモデルを1ファイル抜きで試す（#735、調べだけ）
Chat-Ref: CHAT-1209-BDR-03
マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい（変わるのは docs/logs と docs/decisions だけ）
貼る時機: CHAT-1209-BDR-02 のマージの後（2026-12-09 にチャット側が REST で、work/1209-bdr が cloudflare より先に進んでいない〈ahead 0〉ことを確かめた）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-bdr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-bdr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）。リモートに BDR-02 の work/1209-bdr が残っていれば、それを使い、`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1209-BDR-02（判断待ち）の続き。半期のリーグ（全5節）で、第1〜4節の各節が終わった時点の点・人数・その時点のボーダーから最終ボーダーを予測するモデルを作り、1ファイルずつ抜いて当てて、節が進むごとに外れがどれだけ縮むかを測る。サイトには何も出さない。

### 決定（2026-12-09、平野さん）
- 途中抜けで降級した選手の点は、降級ボーダーから外す。降級の人数には数えたままにする（途中抜けの降級は点と関係なく決まり、その点は「下回らなければ残れる点」にならないため。CHAT-1209-BDR-02 の 42-0 A1 の件への答え）。docs/decisions/houou.md の「2026-12-09（CHAT-1209-BDR-02）」の節の「途中抜けの選手がいるリーグ×期は、除かずにそのまま使い」を、降級ボーダーの点の取り方についてだけ置き換える
- 最終的にしたいのは、全5節の対局で1節が終わるごとに、その時点のスコア・人数・ボーダーを基に、最終ボーダーを予測すること

### 前提（チャット側。平野さんの決定ではない）
- 半期のリーグ（B1〜E3）の 405 行は、すべて節数が5（チャット側が CHAT-1209-BDR-02 のログの「全件の表」で数えた）。今回は半期だけを扱い、A1・A2（節数 8〜13）は節ごとの予測の対象にしない。A1・A2 は上の決定で降級ボーダーが変わる行があれば、M1（リーグごとの平均）の外れの表だけ取り直す
- 「その時点のボーダー」（第k節の終了時点）は順位で取る: 昇級は、その時点の累計（`cum` の第k節の値）の上から「昇級人数」番目の点、降級は下から「降級人数」番目の点。昇級人数・降級人数は最終の result の人数（期の始めから分かっている枠として扱う）。途中抜けの選手もその時点の累計のまま順位に入れる
- 最終ボーダーの取り方は CHAT-1209-BDR-02 と同じ（昇級した最下位・降級した最上位）。ただし上の決定のとおり、途中抜けで降級した選手（`end < 節数` かつ result が降級）の点は降級ボーダーの候補から外す。その選手のほかに降級の選手がいなければ、その行の降級ボーダーは空欄にする
- 比べるモデル（チャット側の案。3通りに限り、これ以上は足さない）。第k節（k=1〜4）ごとに別々に作り、昇級・降級も別々にする。半期の行をまとめて学習する:
  - P0「節を見ない」: CHAT-1209-BDR-02 の M2（a + b ×人数比）をそのまま答える（比べる基準。k に関係なく同じ値）
  - P1「その時点のボーダーをそのまま」: 第k節の時点のボーダーを、最終の予測として答える
  - P2「その時点のボーダーと人数比の一次式」: 最終 = a_k + b_k ×（その時点のボーダー）+ c_k ×（人数比）を最小二乗で当てる
- 「スコア」は、その時点のボーダーを通して入れる。2位との差・点の散らばりなどほかの量は、モデルを単純に保つため今回は入れない
- 評価の形は CHAT-1209-BDR-02 と同じ1ファイル抜き（抜いたファイルの行を、残り60ファイルの半期の行で作ったモデルで当てる）。外れ = 予測 − 実際
- 実際に使うときの目安として、外れの絶対値の80パーセンタイル（8割の行がこの幅に収まる点数）も出す
- 分析のスクリプトはリポジトリに入れず、全文をログの `## 経過` に載せる。グラフはチャット側がログの表から描く

## 手順
1. CHAT-1209-BDR-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1209-BDR-03` を足す（ログが cloudflare に入っているので、このログと同じ docs/logs のみの push で入れる）。#735 の state が open で、他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く（本文・状態・ラベルは変えない）。CHAT-1209-BDR-02 の計算で、半期の行の節数がすべて5であることを確かめ、食い違えばログに書く（5でない行は今回の対象から外して進める）
2. 上の決定で降級ボーダーが変わる行（途中抜けで降級した選手の点が最大だった行）を全件、変わる前と後の値で表にする。半期の M0・M1・M2 と A1・A2 の M1 のうち、値が変わる評価だけを取り直して、BDR-02 の値と並べた表にする
3. P0・P1・P2 を第1〜4節ごとに1ファイル抜きで当て、ログの `## 経過` に次の表を載せる: (a) モデル×節×昇級／降級ごとの外れの絶対値の平均・中央値・80パーセンタイル、(b) P2 のリーグ×節ごとの外れの絶対値の平均（件数付き）、(c) 第1節と第4節の P2 の外れの大きい順の上位10行（途中抜けの印付き）、(d) P2 を全データで当てたときの a_k・b_k・c_k（節×昇級／降級）。そのうえで #735 に、決定（上の「決定」節）と (a) の表を、ログの `## 経過` から引用したコメントを書く（本文・状態・ラベルは変えない）

## 止まる条件
- #735 が closed、または他のセッションの着手中のコメントがある
- 半期の行の `cum` から第1〜4節の時点の累計を取れない（長さが節数+1でない選手がいるなど）。件数と行を書いて止まる
- ボーダーを取るのに JSON に無いデータ（元のスプレッドシートなど）が要ると分かった（作らずに、何が足りないかを報告して止まる）
- docs/logs と docs/decisions の外のファイルを変える必要が出た

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-BDR-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 同じ Chat-Ref のコミット: `git log --all --grep "CHAT-1209-BDR-03"` は0件
- 作業ブランチ: origin/work/1209-bdr はマージ済み（origin/cloudflare の祖先）、ローカルの work/1209-bdr も origin/cloudflare の祖先なので、`git merge --ff-only origin/cloudflare` で進めた（e08b399fc1）
- 0章（指示欄の末尾）: 指示欄の最後の行は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- 続きの指示の本数: BDR-02 → BDR-03 で2本目（BDR-01 は欠番）
- 指示欄の見出しの注意: 指示文に `## 目的`・`## 手順` など `## ` の見出しが含まれる。節を書き換えるときは `## 報告` の最後の一致を相手にする
- #735: state は open。コメントは BDR-02 の着手中・判断待ちの2件だけ（他セッションの着手中なし）。着手中のコメントを書いた: https://github.com/retroeater/mj/issues/735#issuecomment-7547684255
- CHAT-1209-BDR-02 のログの状態を「判断待ち / 続き: CHAT-1209-BDR-03」にした（db576054d2）
- houou/race は BDR-02 の計算の版（d138705833）から変わっていない（ff で取り込んだ e08b399fc1 までの差に houou/race は無い）

### 1. 確かめ

- 半期（B1〜E3）の行は 405 行で、節数が5でない行は0件（前提と一致）
- `cum` の長さ ≠ 節数+1 の選手は0人（全 445 行。止まる条件に当たらない）
- 第k節の時点のボーダーの取り方の確かめ: k=5（最後の節）の時点のボーダー（上から昇級人数番目・下から降級人数番目）は、半期の全行で最終ボーダー（昇級した最下位・降級した最上位）と一致した（食い違い 昇級0・降級0）
- P0 は BDR-02 の M2 と同じ値（昇級 13.2・降級 15.1）、42-0 A1 の M1 の変わる前の値は BDR-02 と同じ（55.0・37.9）で、BDR-02 の計算を再現できている
- 80パーセンタイルは `statistics.quantiles(n=10, method="inclusive")` の8番目（線形補間）

### 2. 途中抜けの降級を外して降級ボーダーが変わる行

途中抜けで降級した選手は 28-2 D2 と 42-0 A1 の2人。28-2 D2 はその選手の点（−255.1）が降級の最上位でないため変わらない。変わるのは 42-0 A1 の1行だけ。半期の行は変わらないので、半期の M0・M1・M2 の評価は BDR-02 と同じ。値が変わる評価は A1 の M1（降級）だけ。

| ファイル | リーグ | 組 | 人数 | 降級人数 | 変わる前 | 変わった後 | 途中抜けの印 |
|---|---|---|---|---|---|---|---|
| 42-0 | A1 | 0 | 15 | 2 | 101.7 | -223.9 | 途中抜け降級(第8節まで) |

| 対象 | モデル | 側 | BDR-02 件数 | BDR-02 平均 | BDR-02 中央値 | BDR-03 件数 | BDR-03 平均 | BDR-03 中央値 |
|---|---|---|---|---|---|---|---|---|
| A1 | M1 | 降級 | 19 | 55.0 | 37.9 | 19 | 46.4 | 50.8 |

（平均は 42-0 の極端な外れが消えて下がる。中央値は、ほかの期を当てるときの A1 の過去の平均が 42-0 の値〈101.7 → −223.9〉の分だけ下がり、ほかの期の外れが少しずつ変わるため上がる）

### 結果の読み（Code の見立て。平野さんの判断ではない）

- P1（その時点のボーダーをそのまま答える）は、第4節でも P0（節を見ない）と同じくらい（昇級 15.3 対 13.2、降級 15.0 対 15.1）。最後の節で上位はさらに伸び、下位はさらに沈むので、その時点のボーダーは最終より内側に寄る
- P2 は節が進むごとに縮むが、幅は小さい: 昇級 13.1（第1節）→ 11.6（第4節）、降級 14.9 → 12.7。80パーセンタイルは第4節で昇級 18.6・降級 20.4。第1〜2節の時点の点は、人数比だけ（P0）とほとんど変わらない
- 係数 b_k（その時点のボーダーの重み）は昇級 0.16 → 0.60、降級 0.33 → 0.64 と節が進むほど大きくなり、c_k（人数比の重み）は小さくなる
- 外れの大きい行は BDR-02 と同じ型（B1 の昇級〈2人昇級〉、降級人数の少ない期の降級）。34-1 B1 の昇級は第4節でも −106.5（第4節の時点で 117.2、最終 227.5）

### 計算の結果（下のスクリプトの出力そのまま）

半期の行: 405  節数が5でない行: 0 []

#### 2. 途中抜けの降級を外して降級ボーダーが変わる行

| ファイル | リーグ | 組 | 人数 | 降級人数 | 変わる前 | 変わった後 | 途中抜けの印 |
|---|---|---|---|---|---|---|---|
| 42-0 | A1 | 0 | 15 | 2 | 101.7 | -223.9 | 途中抜け降級(第8節まで) |

降級の評価のうち値が変わるもの（昇級は変わらない）

| 対象 | モデル | 側 | BDR-02 件数 | BDR-02 平均 | BDR-02 中央値 | BDR-03 件数 | BDR-03 平均 | BDR-03 中央値 |
|---|---|---|---|---|---|---|---|---|
| A1 | M1 | 降級 | 19 | 55.0 | 37.9 | 19 | 46.4 | 50.8 |

#### 3(a). モデル×節×昇級／降級の外れの絶対値（1ファイル抜き）

| 側 | モデル | 第k節の終了時点 | 件数 | 平均 | 中央値 | 80パーセンタイル |
|---|---|---|---|---|---|---|
| 昇級 | P0 | 1 | 395 | 13.2 | 10.6 | 21.0 |
| 昇級 | P0 | 2 | 395 | 13.2 | 10.6 | 21.0 |
| 昇級 | P0 | 3 | 395 | 13.2 | 10.6 | 21.0 |
| 昇級 | P0 | 4 | 395 | 13.2 | 10.6 | 21.0 |
| 昇級 | P1 | 1 | 395 | 44.9 | 42.6 | 61.5 |
| 昇級 | P1 | 2 | 395 | 30.9 | 29.4 | 43.9 |
| 昇級 | P1 | 3 | 395 | 22.3 | 20.7 | 32.8 |
| 昇級 | P1 | 4 | 395 | 15.3 | 12.7 | 24.2 |
| 昇級 | P2 | 1 | 395 | 13.1 | 10.6 | 21.2 |
| 昇級 | P2 | 2 | 395 | 13.1 | 10.4 | 19.8 |
| 昇級 | P2 | 3 | 395 | 12.4 | 9.8 | 19.6 |
| 昇級 | P2 | 4 | 395 | 11.6 | 8.8 | 18.6 |
| 降級 | P0 | 1 | 360 | 15.1 | 12.7 | 22.9 |
| 降級 | P0 | 2 | 360 | 15.1 | 12.7 | 22.9 |
| 降級 | P0 | 3 | 360 | 15.1 | 12.7 | 22.9 |
| 降級 | P0 | 4 | 360 | 15.1 | 12.7 | 22.9 |
| 降級 | P1 | 1 | 360 | 49.1 | 45.7 | 69.3 |
| 降級 | P1 | 2 | 360 | 33.2 | 31.1 | 48.4 |
| 降級 | P1 | 3 | 360 | 22.2 | 18.8 | 34.9 |
| 降級 | P1 | 4 | 360 | 15.0 | 11.1 | 25.4 |
| 降級 | P2 | 1 | 360 | 14.9 | 11.8 | 22.9 |
| 降級 | P2 | 2 | 360 | 14.6 | 11.5 | 22.8 |
| 降級 | P2 | 3 | 360 | 14.0 | 10.8 | 22.0 |
| 降級 | P2 | 4 | 360 | 12.7 | 9.7 | 20.4 |

#### 3(b). P2 のリーグ×節の外れの絶対値の平均（件数）

| リーグ | 昇級 第1節 | 昇級 第2節 | 昇級 第3節 | 昇級 第4節 | 降級 第1節 | 降級 第2節 | 降級 第3節 | 降級 第4節 |
|---|---|---|---|---|---|---|---|---|
| B1 | 24.2 (41) | 23.2 (41) | 20.5 (41) | 21.1 (41) | 19.4 (41) | 19.8 (41) | 18.8 (41) | 17.5 (41) |
| B2 | 15.1 (41) | 15.4 (41) | 15.0 (41) | 12.9 (41) | 19.8 (40) | 17.6 (40) | 19.3 (40) | 14.7 (40) |
| C1 | 13.7 (41) | 13.0 (41) | 13.5 (41) | 11.6 (41) | 16.0 (41) | 16.3 (41) | 14.7 (41) | 11.8 (41) |
| C2 | 10.3 (41) | 10.9 (41) | 10.6 (41) | 10.6 (41) | 12.9 (41) | 13.4 (41) | 11.7 (41) | 11.3 (41) |
| C3 | 13.0 (41) | 12.2 (41) | 11.9 (41) | 10.1 (41) | 13.4 (41) | 13.3 (41) | 12.5 (41) | 12.5 (41) |
| D1 | 10.4 (44) | 10.6 (44) | 10.7 (44) | 10.5 (44) | 15.8 (44) | 14.5 (44) | 13.7 (44) | 12.6 (44) |
| D2 | 10.4 (44) | 10.4 (44) | 11.0 (44) | 8.2 (44) | 12.8 (39) | 12.9 (39) | 11.4 (39) | 11.1 (39) |
| D3 | 11.0 (44) | 11.0 (44) | 8.8 (44) | 9.5 (44) | 9.8 (37) | 9.3 (37) | 10.3 (37) | 9.5 (37) |
| E1 | 12.5 (27) | 12.0 (27) | 10.2 (27) | 11.8 (27) | 11.4 (22) | 11.6 (22) | 12.3 (22) | 12.7 (22) |
| E2 | 11.8 (20) | 12.3 (20) | 11.6 (20) | 10.5 (20) | 16.2 (14) | 16.8 (14) | 15.5 (14) | 12.7 (14) |
| E3 | 9.0 (11) | 11.1 (11) | 10.4 (11) | 8.1 (11) |  |  |  |  |

#### 3(c). P2 の外れの大きい順の上位10行（第1節・第4節）

##### 第1節 昇級

| ファイル | リーグ | 組 | 人数 | 人数比 | その時点のボーダー | 実際 | 予測 | 外れ | 途中抜けの印 |
|---|---|---|---|---|---|---|---|---|---|
| 34-1 | B1 | 0 | 16 | 0.125 | 43.9 | 227.5 | 107.1 | -120.4 |  |
| 42-2 | B1 | 0 | 16 | 0.188 | 32.5 | 146.8 | 86.2 | -60.6 |  |
| 38-1 | B1 | 0 | 16 | 0.125 | 48.0 | 167.8 | 108.3 | -59.5 |  |
| 28-1 | B2 | 0 | 16 | 0.312 | 19.5 | 99.1 | 44.5 | -54.6 |  |
| 33-1 | B1 | 0 | 16 | 0.125 | 63.2 | 61.5 | 112.0 | +50.5 |  |
| 38-2 | B2 | 0 | 20 | 0.200 | 37.7 | 36.8 | 83.4 | +46.6 | 0の節1 |
| 25-2 | B1 | 0 | 15 | 0.133 | 38.4 | 149.5 | 104.1 | -45.4 |  |
| 39-2 | B1 | 0 | 16 | 0.125 | 41.9 | 151.8 | 107.5 | -44.3 |  |
| 28-2 | C1 | 0 | 37 | 0.108 | 56.0 | 157.5 | 114.8 | -42.7 | 0の節1 |
| 40-2 | C3 | 0 | 36 | 0.194 | 35.5 | 42.6 | 84.9 | +42.3 | 0の節2 |

##### 第1節 降級

| ファイル | リーグ | 組 | 人数 | 人数比 | その時点のボーダー | 実際 | 予測 | 外れ | 途中抜けの印 |
|---|---|---|---|---|---|---|---|---|---|
| 23-2 | D1 | 0 | 35 | 0.029 | -68.7 | -253.1 | -149.2 | +103.9 |  |
| 26-2 | B2 | 0 | 17 | 0.353 | -15.0 | -119.4 | -25.6 | +93.8 | 0の節1 |
| 41-2 | E2 | 1 | 31 | 0.129 | -24.8 | -183.5 | -102.7 | +80.8 | 0の節2 |
| 23-2 | C3 | 0 | 29 | 0.069 | -61.7 | -204.9 | -134.1 | +70.8 |  |
| 32-1 | C3 | 0 | 35 | 0.086 | -56.0 | -195.3 | -128.8 | +66.5 |  |
| 33-1 | D1 | 0 | 31 | 0.032 | -93.1 | -220.3 | -157.4 | +62.9 | 0の節1 |
| 23-2 | C1 | 0 | 28 | 0.071 | -69.3 | -192.6 | -135.8 | +56.8 | 0の節3 |
| 42-1 | B1 | 0 | 16 | 0.188 | -59.8 | -150.9 | -95.9 | +55.0 |  |
| 24-1 | B1 | 0 | 16 | 0.125 | -74.3 | -75.1 | -123.2 | -48.1 | 0の節1 |
| 30-1 | D2 | 0 | 39 | 0.051 | -89.9 | -198.7 | -150.6 | +48.1 |  |

##### 第4節 昇級

| ファイル | リーグ | 組 | 人数 | 人数比 | その時点のボーダー | 実際 | 予測 | 外れ | 途中抜けの印 |
|---|---|---|---|---|---|---|---|---|---|
| 34-1 | B1 | 0 | 16 | 0.125 | 117.2 | 227.5 | 121.0 | -106.5 |  |
| 29-1 | B1 | 0 | 16 | 0.125 | 109.0 | 74.0 | 118.4 | +44.4 | 0の節1 |
| 28-1 | B1 | 0 | 15 | 0.133 | 64.7 | 132.1 | 89.7 | -42.4 |  |
| 24-1 | B1 | 0 | 16 | 0.125 | 141.0 | 98.7 | 138.3 | +39.6 | 0の節1 |
| 28-1 | B2 | 0 | 16 | 0.312 | 65.0 | 99.1 | 60.0 | -39.1 |  |
| 34-2 | C1 | 0 | 31 | 0.129 | 90.4 | 67.2 | 106.0 | +38.8 |  |
| 37-1 | B1 | 0 | 16 | 0.125 | 88.4 | 143.8 | 105.1 | -38.7 |  |
| 40-2 | C3 | 0 | 36 | 0.194 | 62.4 | 42.6 | 78.4 | +35.8 | 0の節2 |
| 25-2 | B1 | 0 | 15 | 0.133 | 106.5 | 149.5 | 114.6 | -34.9 |  |
| 41-2 | B1 | 0 | 16 | 0.188 | 85.0 | 58.7 | 93.0 | +34.3 |  |

##### 第4節 降級

| ファイル | リーグ | 組 | 人数 | 人数比 | その時点のボーダー | 実際 | 予測 | 外れ | 途中抜けの印 |
|---|---|---|---|---|---|---|---|---|---|
| 26-2 | B2 | 0 | 17 | 0.353 | -55.8 | -119.4 | -45.5 | +73.9 | 0の節1 |
| 23-2 | D1 | 0 | 35 | 0.029 | -203.1 | -253.1 | -187.8 | +65.3 |  |
| 32-1 | C3 | 0 | 35 | 0.086 | -124.4 | -195.3 | -132.5 | +62.8 |  |
| 27-1 | B1 | 0 | 15 | 0.133 | -111.3 | -68.1 | -117.2 | -49.1 |  |
| 42-1 | B1 | 0 | 16 | 0.188 | -103.5 | -150.9 | -103.3 | +47.6 |  |
| 43-1 | B1 | 0 | 16 | 0.188 | -64.3 | -124.4 | -78.1 | +46.3 |  |
| 31-2 | C3 | 0 | 34 | 0.118 | -108.3 | -72.2 | -117.7 | -45.5 | 0の節2 |
| 25-1 | B1 | 0 | 16 | 0.188 | -58.8 | -117.2 | -74.4 | +42.8 |  |
| 39-2 | E1 | 2 | 32 | 0.094 | -93.8 | -152.8 | -111.0 | +41.8 | 0の節11 |
| 41-2 | E2 | 1 | 31 | 0.129 | -151.3 | -183.5 | -142.4 | +41.1 | 0の節2 |

#### 3(d). P2 を全データ（半期）で当てたときの係数: 最終 = a_k + b_k ×その時点のボーダー + c_k ×人数比

| 側 | k | 件数 | a_k | b_k | c_k |
|---|---|---|---|---|---|
| 昇級 | 1 | 395 | 140.7 | 0.158 | -316.6 |
| 昇級 | 2 | 395 | 113.3 | 0.399 | -254.2 |
| 昇級 | 3 | 395 | 92.8 | 0.526 | -211.2 |
| 昇級 | 4 | 395 | 72.9 | 0.600 | -165.6 |
| 降級 | 1 | 360 | -138.9 | 0.331 | 330.9 |
| 降級 | 2 | 360 | -116.2 | 0.453 | 278.0 |
| 降級 | 3 | 360 | -100.1 | 0.490 | 240.3 |
| 降級 | 4 | 360 | -66.7 | 0.638 | 155.8 |

- P0（M2）を全データで当てた a・b: 昇級 a = 150.8・b = -339.5（395件）
- P0（M2）を全データで当てた a・b: 降級 a = -163.0・b = 387.5（360件）

### スクリプトの全文（リポジトリには入れていない）

実行: `python3 -I bdr03.py houou/race`（origin/cloudflare e08b399fc1 の houou/race。標準ライブラリだけ）

```python
"""鳳凰戦の半期のリーグで、第k節の終了時点から最終ボーダーを当てる（CHAT-1209-BDR-03、リポジトリには入れない）。
使い方: python3 bdr03.py <houou/race のディレクトリ>  → 標準出力に Markdown。標準ライブラリだけ"""
import glob
import json
import os
import statistics
import sys

HALF = ["B1", "B2", "C1", "C2", "C3", "D1", "D2", "D3", "E1", "E2", "E3"]
FULL = ["A1", "A2"]
EXPECTED = {"昇級", "残留", "降級", "決定戦"}
HALF_ROUNDS = 5
KS = [1, 2, 3, 4]
SIDES = (("up", "昇級"), ("down", "降級"))


def fmt(v):
    return "" if v is None else f"{v:.1f}"


def pct80(xs):
    """80パーセンタイル（線形補間、statistics.quantiles の inclusive と同じ）"""
    return statistics.quantiles(xs, n=10, method="inclusive")[7]


def load(dirpath):
    rows, bad = [], []
    for path in sorted(glob.glob(os.path.join(dirpath, "*.json")),
                       key=lambda p: tuple(int(x) for x in os.path.basename(p)[:-5].split("-"))):
        fname = os.path.basename(path)[:-5]
        for u in json.load(open(path, encoding="utf-8")):
            ps, rounds = u["players"], u["rounds"]
            if {p["result"] for p in ps} - EXPECTED:
                sys.exit(f"想定外の result: {fname} {u['league']}")
            bad += [(fname, u["league"], u["group"]) for p in ps if len(p["cum"]) != rounds + 1]
            up_res = "決定戦" if u["league"] == "A1" else "昇級"
            ups = [p for p in ps if p["result"] == up_res]
            downs = [p for p in ps if p["result"] == "降級"]
            stopped = [p for p in ps if p["end"] < rounds]
            downs_kept = [p for p in downs if p["end"] == rounds]  # 途中抜けの降級は点を候補から外す（人数には数える）
            late = [p for p in ps if any(round(p["cum"][k] - p["cum"][k - 1], 1) == 0.0 for k in range(1, p["end"] + 1))]
            mark = []
            if stopped:
                mark.append("途中抜け" + "・".join(f"{p['result']}(第{p['end']}節まで)" for p in stopped))
            if late:
                mark.append(f"0の節{len(late)}")
            rows.append({
                "file": fname, "league": u["league"], "group": u["group"], "n": len(ps), "rounds": rounds,
                "n_up": len(ups), "n_down": len(downs),
                "up": min(p["cum"][-1] for p in ups) if ups else None,
                "down": max(p["cum"][-1] for p in downs_kept) if downs_kept else None,
                "down_old": max(p["cum"][-1] for p in downs) if downs else None,
                "stopped": len(stopped), "mark": "・".join(mark),
                "cums": [p["cum"] for p in ps],
            })
    return rows, bad


def ratio(r, side):
    return (r["n_up"] if side == "up" else r["n_down"]) / r["n"]


def interim(r, side, k):
    """第k節の終了時点のボーダー: 昇級は上から昇級人数番目、降級は下から降級人数番目の累計"""
    count = r["n_up"] if side == "up" else r["n_down"]
    if not count or k >= len(r["cums"][0]):
        return None
    vals = sorted((c[k] for c in r["cums"]), reverse=(side == "up"))
    return vals[count - 1]


def solve(a, b):
    """小さな連立一次方程式（ガウスの消去法、部分ピボット）"""
    n = len(b)
    m = [row[:] + [b[i]] for i, row in enumerate(a)]
    for c in range(n):
        piv = max(range(c, n), key=lambda i: abs(m[i][c]))
        m[c], m[piv] = m[piv], m[c]
        for i in range(n):
            if i != c:
                f = m[i][c] / m[c][c]
                m[i] = [x - f * y for x, y in zip(m[i], m[c])]
    return [m[i][n] / m[i][i] for i in range(n)]


def lstsq(xs, ys):
    """ys ≈ 切片 + Σ係数×x（xs は特徴量の列のリスト）"""
    design = [[1.0] + list(x) for x in xs]
    p = len(design[0])
    ata = [[sum(d[i] * d[j] for d in design) for j in range(p)] for i in range(p)]
    aty = [sum(d[i] * y for d, y in zip(design, ys)) for i in range(p)]
    return solve(ata, aty)


def mean_model(train, r, side, model):
    t = [x for x in train if x[side] is not None]
    if model == "M0":
        return statistics.fmean(x[side] for x in t)
    if model == "M1":
        same = [x[side] for x in t if x["league"] == r["league"]]
        return statistics.fmean(same) if same else (mean_model(train, r, side, "M0") if r["league"] in HALF else None)
    a, b = lstsq([[ratio(x, side)] for x in t], [x[side] for x in t])
    return a + b * ratio(r, side)


def predict_k(train, r, side, k, model):
    if model == "P0":
        return mean_model(train, r, side, "M2")
    now = interim(r, side, k)
    if now is None:
        return None
    if model == "P1":
        return now
    t = [x for x in train if x[side] is not None and interim(x, side, k) is not None]
    a, b, c = lstsq([[interim(x, side, k), ratio(x, side)] for x in t], [x[side] for x in t])
    return a + b * now + c * ratio(r, side)


def loo(rows, leagues, fn):
    """fn(train, row) → [(キー, 予測, 実際)]。抜いたファイルの行を残りのファイルの行で当てる"""
    out = []
    for f in sorted({r["file"] for r in rows}):
        train = [r for r in rows if r["file"] != f and r["league"] in leagues]
        for r in rows:
            if r["file"] == f and r["league"] in leagues:
                out += [dict(key=key, row=r, pred=p, err=p - actual) for key, p, actual in fn(train, r) if p is not None]
    return out


def table(head, lines):
    print("| " + " | ".join(head) + " |")
    print("|" + "---|" * len(head))
    for ln in lines:
        print("| " + " | ".join(str(x) for x in ln) + " |")
    print()


def stats(es):
    a = [abs(e) for e in es]
    return [len(a), fmt(statistics.fmean(a)), fmt(statistics.median(a)), fmt(pct80(a))]


def main():
    rows, bad = load(sys.argv[1])
    if bad:
        sys.exit(f"cum の長さが節数+1でない選手: {len(bad)}人 {sorted(set(bad))}")
    half = [r for r in rows if r["league"] in HALF]
    not5 = [(r["file"], r["league"], r["group"], r["rounds"]) for r in half if r["rounds"] != HALF_ROUNDS]
    print(f"半期の行: {len(half)}  節数が5でない行: {len(not5)} {not5}\n")
    half = [r for r in half if r["rounds"] == HALF_ROUNDS]

    print("### 2. 途中抜けの降級を外して降級ボーダーが変わる行\n")
    changed = [r for r in rows if r["down"] != r["down_old"]]
    table(["ファイル", "リーグ", "組", "人数", "降級人数", "変わる前", "変わった後", "途中抜けの印"],
          [[r["file"], r["league"], r["group"], r["n"], r["n_down"], fmt(r["down_old"]), fmt(r["down"]), r["mark"]] for r in changed])
    old_rows = [dict(r, down=r["down_old"]) for r in rows]
    lines = []
    for grp, leagues, models in (("半期（B1〜E3）", HALF, ["M0", "M1", "M2"]), ("A1", ["A1"], ["M1"]), ("A2", ["A2"], ["M1"])):
        for m in models:
            res = {}
            for label, data in (("BDR-02", old_rows), ("BDR-03", rows)):
                res[label] = loo(data, HALF if leagues == HALF else FULL,
                                 lambda t, r, m=m: [(None, mean_model(t, r, "down", m), r["down"])] if r["down"] is not None else [])
                res[label] = [x["err"] for x in res[label] if x["row"]["league"] in leagues]
            o, n = stats(res["BDR-02"]), stats(res["BDR-03"])
            if o != n:
                lines.append([grp, m, "降級", o[0], o[1], o[2], n[0], n[1], n[2]])
    print("降級の評価のうち値が変わるもの（昇級は変わらない）\n")
    table(["対象", "モデル", "側", "BDR-02 件数", "BDR-02 平均", "BDR-02 中央値", "BDR-03 件数", "BDR-03 平均", "BDR-03 中央値"], lines)

    def per_k(train, r):
        out = []
        for side, _ in SIDES:
            if r[side] is None:
                continue
            for k in KS:
                for m in ("P0", "P1", "P2"):
                    out.append(((m, k, side), predict_k(train, r, side, k, m), r[side]))
        return out
    res = loo(half, HALF, per_k)

    print("### 3(a). モデル×節×昇級／降級の外れの絶対値（1ファイル抜き）\n")
    lines = []
    for side, label in SIDES:
        for m in ("P0", "P1", "P2"):
            for k in KS:
                es = [x["err"] for x in res if x["key"] == (m, k, side)]
                lines.append([label, m, k] + stats(es))
    table(["側", "モデル", "第k節の終了時点", "件数", "平均", "中央値", "80パーセンタイル"], lines)

    print("### 3(b). P2 のリーグ×節の外れの絶対値の平均（件数）\n")
    lines = []
    for lg in HALF:
        ln = [lg]
        for side, _ in SIDES:
            for k in KS:
                es = [abs(x["err"]) for x in res if x["key"] == ("P2", k, side) and x["row"]["league"] == lg]
                ln.append(f"{fmt(statistics.fmean(es))} ({len(es)})" if es else "")
        lines.append(ln)
    table(["リーグ"] + [f"{lb} 第{k}節" for _, lb in SIDES for k in KS], lines)

    print("### 3(c). P2 の外れの大きい順の上位10行（第1節・第4節）\n")
    for k in (1, 4):
        for side, label in SIDES:
            top = sorted([x for x in res if x["key"] == ("P2", k, side)], key=lambda x: -abs(x["err"]))[:10]
            print(f"#### 第{k}節 {label}\n")
            table(["ファイル", "リーグ", "組", "人数", "人数比", "その時点のボーダー", "実際", "予測", "外れ", "途中抜けの印"],
                  [[x["row"]["file"], x["row"]["league"], x["row"]["group"], x["row"]["n"], f"{ratio(x['row'], side):.3f}",
                    fmt(interim(x["row"], side, k)), fmt(x["row"][side]), fmt(x["pred"]), f"{x['err']:+.1f}", x["row"]["mark"]]
                   for x in top])

    print("### 3(d). P2 を全データ（半期）で当てたときの係数: 最終 = a_k + b_k ×その時点のボーダー + c_k ×人数比\n")
    lines = []
    for side, label in SIDES:
        for k in KS:
            t = [r for r in half if r[side] is not None and interim(r, side, k) is not None]
            a, b, c = lstsq([[interim(r, side, k), ratio(r, side)] for r in t], [r[side] for r in t])
            lines.append([label, k, len(t), f"{a:.1f}", f"{b:.3f}", f"{c:.1f}"])
    table(["側", "k", "件数", "a_k", "b_k", "c_k"], lines)
    for side, label in SIDES:
        t = [r for r in half if r[side] is not None]
        a, b = lstsq([[ratio(r, side)] for r in t], [r[side] for r in t])
        print(f"- P0（M2）を全データで当てた a・b: {label} a = {a:.1f}・b = {b:.1f}（{len(t)}件）")
    print()


main()
```

### 仕上げ

- #735 に判断待ちのコメント（決定と (a) の表を引用）を書いた: https://github.com/retroeater/mj/issues/735#issuecomment-7547724204 （本文・状態・ラベルは変えていない）
- 決定を docs/decisions/houou.md に足し、CHAT-1209-BDR-02 の節の該当の行の末尾に「→ 降級ボーダーの点の取り方についてだけ置き換え」を付けた（前の行は消していない）
- 差は docs/logs と docs/decisions だけ。`python3 -m unittest discover -s scripts/tests` を手元で流して OK

## 報告

- 状態: 判断待ち / 続き: CHAT-1209-BDR-04
- ブランチ: work/1209-bdr
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-BDR-03.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-bdr
- 確認用URL: なし
- マージ: ログと決定のみ
- issue: #735
- 判断が必要なこと:
  - 次の段に進むか（結果: 1ファイル抜きの P2 の外れの絶対値の平均は、昇級 13.1〈第1節〉→ 11.6〈第4節〉、降級 14.9 → 12.7。節を見ない P0 は昇級 13.2・降級 15.1。80パーセンタイルは第4節で昇級 18.6・降級 20.4。表は `## 経過`「計算の結果」の 3(a)）
  - CHAT-1209-BDR-02 で伺った「休場・途中参加の印のためにスプレッドシートの節の値（空欄か0か）を読むか」は、この指示文に答えが無く、まだ判断待ち（今回も印は JSON から取れる「0の節N」のまま）
- 未確認の項目:
  - E1 の 29-2・30-2・32-1〜35-2（8件）は全員が残留で昇級ボーダーが取れない（CHAT-1209-BDR-02 から持ち越し。平野さんかチャット側が、スプレッドシートのその期の E1 の「結果」を見れば分かる）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 2788820a）: https://github.com/retroeater/mj-logs/tree/main/guide/2788820a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/2788820a/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
