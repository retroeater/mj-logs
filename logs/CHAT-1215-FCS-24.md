# CHAT-1215-FCS-24

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-desc

## 指示

【Claude作成】Claude Code 向け指示：昇降級予測の description と llms.txt の行を「昇降級確率の予測」の言い方にそろえる（#758）
Chat-Ref: CHAT-1215-FCS-24
マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-15、平野さん。文言の直し）
貼る時機: いつでも（告知の投稿 2026-12-15 18:00 より前に）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1215-fcs-desc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1215-FCS-23 の判断待ちへの答え。昇降級予測のページの description（`FORECAST_DESCRIPTION`）と `llms.txt` の昇降級予測の行を、houou/ のトップのカードの「リーグごとの昇降級確率の予測」と同じ言い方にそろえる。

### 決定（2026-12-15、平野さん）
- 昇降級予測のページの description と `llms.txt` の行を、「昇降級確率の予測」の言い方にそろえる（CHAT-1215-FCS-23 の判断待ちへの答え）

### 前提（チャット側。平野さんの決定ではない）
- 文の案（実物に合わせて Code が整えてよい。変えたら報告に書く）:
  - description: 「日本プロ麻雀連盟の鳳凰戦のリーグごとに、各節の終了時点からの昇降級確率を予測した目安です。」
  - `llms.txt`: 今の行の「各選手の昇級・降級の確率と、昇級・降級のボーダーの予測」を「各選手の昇降級確率と昇降級ボーダーの予測」にし、ほかの部分（URL・期の範囲・シミュレーションの説明）は変えない
- description は og:description・twitter:description にも使われていれば一緒に変わる（それでよい）。ページの本文の説明文（「…昇降級確率をまとめています。」）は変えない
- 「目安」の語は残す（確率を断定に見せないため）

## 手順
1. CHAT-1215-FCS-23 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1215-FCS-24` を足す。#758 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. `FORECAST_DESCRIPTION` と `llms.txt` の行を直し（テストに文言があれば直す）、作業ブランチで昇降級予測を作り直す。docs/decisions/houou.md の CHAT-1215-FCS-23 の節に追記する。テストと公開対象の検査（check）を回し、止まる条件に当たらなければ cloudflare にマージする
3. 本番の HTML（description・og:description）と `llms.txt` の行を確かめ、#758 に結果をコメントする（#758 は閉じない）

## 止まる条件
- #758 が Open でない、または他のセッションの着手中のコメントがある
- 生成物の差分が昇降級予測のページ（と `llms.txt`）のほかに及ぶ（想定外の行は全部ログに書く）
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、直した後の2つの文を書く）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-24.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`FCS` の重複は最初の指示ではないので対象外。0章: 指示欄の末尾が指示文の最後の行と一致（push 後に確かめた）。#758 は open、ほかのセッションの着手中のコメントなし（最後は CHAT-1215-FCS-23 の結果）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。「マージ: 承認済み」は条件なし
- 作業ブランチ: work/1215-fcs-desc はローカル・リモートとも無かったので `git checkout -b work/1215-fcs-desc origin/cloudflare` で作り、`push -u` した
- 手順1: CHAT-1215-FCS-23 のログの `## 報告` の状態に「/ 続き: CHAT-1215-FCS-24」を足した。#758 に着手中のコメント（7705568812）
- 直し（c555036f74）:
  - `scripts/generate_houou_pages.py` の `FORECAST_DESCRIPTION`: 「{org}の{contest}のリーグで、ある節の終了時点から各選手が昇級・降級する確率を出す目安です。」→「{org}の{contest}のリーグごとに、各節の終了時点からの昇降級確率を予測した目安です。」（チャット側の案のまま。団体名と大会名は今までどおり定数から入れる）
  - `llms.txt` の昇降級予測の行: 「各選手の昇級・降級の確率と、昇級・降級のボーダーの予測」→「各選手の昇降級確率と昇降級ボーダーの予測」（ほかの部分は変えていない。チャット側の案のまま）
  - テストに古い文言は無い（`git grep` で0件）ので、テストは変えていない
  - description を使うのは `render_forecast()` だけで、生成物では `<meta name="description">` と `<meta property="og:description">` の2つ（twitter:description は出していない）。ページの本文の説明文は変えていない
- 作業ブランチで houou_pages を再生成（regenerate-page.yml、手動実行）: run 49331890557 success → 71e16f2c8d（github-actions[bot]）。差分は `houou/forecast/index.html` の description・og:description の2行と、`sitemap-pages.xml` の houou/forecast/ の lastmod（2026-12-14 → 2026-12-15。中身が変わったページの JST の日付）だけ。止まる条件に当たらない
- docs/decisions/houou.md の CHAT-1215-FCS-23 の節に、この指示の決定の1行を足した（02b0587699）
- テスト: Python 3339件 OK（skipped=1）、JS pass 195・fail 0
- 公開対象の検査（check-assets.yml、手動実行）: run 49332322808 success（02b0587699）
- 未マージの work/ ブランチで、変えるファイル（`scripts/generate_houou_pages.py`・`llms.txt`・`houou/forecast/index.html`・`sitemap-pages.xml`・`docs/decisions/houou.md`）に触れるもの: なし
- 自己レビュー（新しい文脈のサブエージェント、1回。対象は cloudflare との差〈docs/logs を除く〉）: 要修正なし・任意なし。生成物の差は description・og:description の2行だけでスクリプトと一致（twitter:description は無く、本文の説明文・JSON-LD にも写らない）、`FORECAST_DESCRIPTION` の参照は1か所、古い文言は docs/logs のほかに無い、llms.txt は変えた部分のほか同じ、lastmod は 71e16f2c8d の JST の日付で規則どおり、との結果。参考として「予測した目安」の「予測」と「目安」が少し重なって読めるとあったが、「目安」は残す前提なのでそのまま
- マージ: 再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真。`git push origin work/1215-fcs-desc:cloudflare` → `51dda7773e..8e146cb75e`
- マージのビルド: 8e146cb75e の Workers Builds: mj success。regenerate（push で起動、run 49332814702、全ページ）success、「変更なし」で自動再生成のコミットなし
- 本番の確かめ（curl、UA に mj-internal）: https://ryoei.pro/houou/forecast/ の `<meta name="description">` と `<meta property="og:description">` が直した文。https://ryoei.pro/llms.txt の昇降級予測の行が直した文
- #758 に結果のコメント（7705844033）。閉じていない

## 報告

- 状態: 完了
- ブランチ: work/1215-fcs-desc（指示のとおり）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1215-FCS-24.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1215-fcs-desc
- 確認用URL: なし（本番で確かめた。https://ryoei.pro/houou/forecast/ の description・og:description と https://ryoei.pro/llms.txt の行）
- マージ: 済（8e146cb75e、`51dda7773e..8e146cb75e`）。マージ後の自動再生成は「変更なし」。マージ前: テスト OK（Python 3339・JS 195）、公開対象の検査 run 49332322808 success（02b0587699）、レビュー要修正なし
- 直した後の2つの文（どちらもチャット側の案のまま）:
  - description（og:description も同じ）: 「日本プロ麻雀連盟の鳳凰戦のリーグごとに、各節の終了時点からの昇降級確率を予測した目安です。」
  - `llms.txt`: 「- [昇降級予測](https://ryoei.pro/houou/forecast/): 期・リーグ（組）・節ごとに、その時点の累計から残りの節をシミュレーションした各選手の昇降級確率と昇降級ボーダーの予測（第23期前期以降と進行中の期）。選手名で検索できる。」
- issue: #758（open。コメント 7705568812〈着手中〉・7705844033〈結果〉）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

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
