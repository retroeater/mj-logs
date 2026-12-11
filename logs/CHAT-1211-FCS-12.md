# CHAT-1211-FCS-12

- 着手日時: 2026-12-11
- 対象issue: #376
- ブランチ: work/1210-fcs
- 着手時HEAD: ab41b93163

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測（houou/forecast/）の表の見出しの字をそろえ、work/1210-fcs を cloudflare にマージする
Chat-Ref: CHAT-1211-FCS-12
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1211-FCS-11 は判断待ち。この指示はその回答）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1210-fcs を続けて使う（CHAT-1210-FCS-01〜CHAT-1211-FCS-11 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1211-FCS-11 の判断待ちへの平野さんの回答を入れる。表の見出しの字の大きさをそろえ、work/1210-fcs（昇降級予測〈未公開〉・順位変動の行の色・検索欄の表記・取り込みのワークフロー）を cloudflare にマージする。昇降級予測は未公開（noindex・どこからも辿れない形）のまま本番に入る。

### 決定（2026-12-11、平野さん）
- 表の見出し（順位・名前・累計・昇級・降級）は、すべて 13px にそろえる（今は昇級・降級の見出しだけ 16px に見える。iPhone のプレビューで平野さんが見つけた）
- 値は、順位だけ 13px、名前・累計・昇級・降級は 16px（今の形のまま）
- FCS-11 の仮置き69〜72 は今のまま（変える指定なし）
- 見出しの直しを入れたら、下の止まる条件をすべて満たすときに限り、work/1210-fcs を cloudflare にマージしてよい（チャット側の推奨 A を、ほかの問いと分けて平野さんが「よい」とした）

### 前提（チャット側。平野さんの決定ではない）
- 昇級・降級の見出しが 16px になっているのは、値を 16px にする規則（style.css の `.mj-houou-forecast .mj-fc-table .mj-fc-prob { font-size: 1rem; }` 付近）が見出しのマスにも効いているためと見ている（要確認。原因を確かめてログに書く）
- 字の大きさは、作業ブランチのプレビューで、ブラウザが計算した値（getComputedStyle の font-size）を測ってログに表で書く（見出し5つと、値5つ。幅 360px と PC。第43期後期 C2 第4節で）
- マージで本番に出る変更（FCS-11 の報告の一覧）: 順位変動（houou・ouka・jwrc・wrcr の race/）の行と順位のマスの色が消える／選手一覧の検索欄（5つの */players/）の表記と読み上げ名が「選手を探す」になる／トップと個人成績の本の表紙・記事のサムネイルが作業ブランチで作り直したときのデータになる／未公開の昇降級予測・scripts・新しい手動だけのワークフロー `import-houou-ampai.yml`・docs。FCS-11 の報告の後に cloudflare が進んだ（CHAT-1211-PRP-165 など）ので、取り込んだ後に差分を見直す
- `style.css` を変えたら `python3 scripts/build_style_min.py` で `style.min.css` を書き直し、別のコミットにする
- マージの手順・追いの push・検査の結果の見方は docs/notes/branch-operations.md「マージするとき」のとおり

## 手順
1. CHAT-1211-FCS-11 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1211-FCS-12` を足す。#376 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 見出しの字の大きさを直し、作業ブランチの ref で `regenerate-page.yml` を手動実行して（スプレッドシートを読み書きする実行〈ほかのセッションの分を含む〉が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる）、プレビューで字の大きさを測ってログに表で書く。直しの差分のレビューを新しい文脈のサブエージェントに1回させ、要修正が出たら直さずに止まる
3. `origin/cloudflare` を取り込み、テストを回し、本番に出る変更を `git diff --stat origin/cloudflare...HEAD` と公開済みのページの差で見直してログに一覧で書く。止まる条件に当たらなければ、docs/notes/branch-operations.md「マージするとき」のとおり cloudflare にマージし、Workers Builds の成功の後に本番で昇降級予測（`/houou/forecast/?term=43-2&league=C2&round=4`、UA に mj-internal）と順位変動（`/houou/race/`）を開いて、出ていることと noindex のままであることを確かめてログに書く。最終ログを追いの push で cloudflare へ入れる。#376 に、マージしたことと本番で確かめたことを引用したコメントを書く（本文・状態・ラベルは変えない。#376 は公開の段が残るので閉じない）

## 止まる条件
- #376 が closed、または他のセッションの着手中のコメントがある
- 測った字の大きさが決定のとおりでない（見出し5つが 13px、値は順位 13px・名前・累計・昇級・降級 16px。幅 360px と PC の両方）
- 昇級・降級の確率（1万分率の値）と予想ボーダーの値が、FCS-11 の版から変わった（第43期後期 C2 第4節と第43期前期 B1 第3節で確かめる）
- 見出しの直しのレビューで要修正が出た（直さずに止まる）
- cloudflare を取り込んだ後、テスト（`python3 -m unittest discover -s scripts/tests`）が1件でも落ちる、または公開対象の検査（check）が失敗した
- 本番に出る変更が、前提の一覧より増えた（cloudflare 側の変更を取り込んだことによる差は除く。増えた分をログに書いて止まる）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う。`style.min.css` だけの衝突は cloudflare 側を採って書き直す）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（止まる条件に1つでも当たったらマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-FCS-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 174a9836）: https://github.com/retroeater/mj-logs/tree/main/guide/174a9836

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/174a9836/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4c5b8a07.md
