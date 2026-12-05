# CHAT-1205-PRP-86

- 着手日時: 2026-12-05
- 対象issue: #135
- ブランチ: work/1205-prp-audit
- 着手時HEAD: 31aad4178

## 指示

【Claude作成】Claude Code 向け指示：もう使われていない関数・スクリプト・画像・CSS・JS・データをリポジトリ全体で洗い出す（読むだけ）。あわせて #135 を閉じる
Chat-Ref: CHAT-1205-PRP-86
マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい
貼る時機: いつでも（CHAT-1205-PRP-85 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-audit の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1205-prp-audit を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp-audit origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
旧 jpml_pros.html の退役（#645、CHAT-1205-PRP-84・85）の後に、リポジトリ全体で、もうどこからも使われていない関数・スクリプト（.py・.mjs・.js）・画像・CSS・データのファイル・ワークフロー（の段）を洗い出し、消す候補の表を作る。この指示では何も消さない（消すのは表を見て平野さんが決めた後の指示）。あわせて、平野さんが閉じると決めた #135 を閉じる。

### 決定（2026-12-05、平野さん）
- #135 は閉じる（20:54）
- `generate_title_pages.final_counts()`（CHAT-1205-PRP-84 で呼び手が無くなった）は今消してよい（20:55）。`scripts/check_unused_names.py` の名指し（69行のあたり）も一緒に消す。未マージの work/1115-rsc-autowrite との衝突は、そちらを取り込むときに解く。実際に消すのは、この洗い出しの後の片付けの指示（この指示では消さない）
- ほかに、もう使われていない関数・.py・画像・CSS 等が無いかを包括的に確かめる（20:55）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1205-PRP-84 の `## 報告` の「判断が必要なこと」の 5 に、残した項目がある: `final_counts()`・`lib/pro_stats.fetch_sources()` が今は使わない「最強戦」タブ・旧「対局」・「鳳凰」の組も読む（毎朝の check_ampai）・`.github/workflows/check-meibo.yml`・`fetch-youtube.yml` のコメントに jpml_pros が残る・`fetch_youtube_channels.py`・`data/youtube_channels.json`（SNS ブックの YouTube の画像と帰り道の動画の情報のため）。これらも表に入れる。4 の work/1205-top と重なる文書5か所は、この指示の対象外（そちらのマージの後）
- `scripts/check_unused_names.py` はシートの登録（「連盟プロ以外」「別名」）の未使用を調べるもので、コードの未使用を調べる道具ではない（2026-12-05 に先頭の docstring で確かめた）
- 「使われていない」の判定で取りこぼしやすい参照（チャット側の案。実物に合わせて足してよい）: 文字列で組み立てた参照（`f"img/ogp/{page}..."`・`getattr`・ワークフローの `run:` の中のパス・`regenerate.py` の表）、HTML・JS・CSS・Python・ワークフロー・`_headers`・`_redirects`・`llms.txt`・サイトマップ・`wrangler.jsonc`・`.assetsignore`・`workers/` の参照、テストからだけの参照（テストだけが呼ぶ関数は「テストだけ」と分けて書く）、`docs/` の手順に書かれた手動のスクリプト（docs/notes/static-generation.md「メンテナンス用スクリプトの詳細」など。手で使う道具は未使用に数えない）
- 公開しているファイル（画像・ページ・JSON）は、サイトの中から参照が無くても外から参照されていることがある（過去の X の投稿の OGP 画像、検索エンジン・ほかのサイトからのリンク）。これは「消すと外の参照が切れうる」と分けて書く
- `books/`（凍結中、docs/notes/books-freeze.md）と `gh-pages` ブランチは消す候補にしない（凍結のため。表には「凍結」と書いて残す）
- 既に消すと決まって issue があるもの（例: 共有ボタンの部品 #530）は、表に issue 番号を添える

## 手順
1. 同じ論点の issue を検索する（`gh issue list --state all --search` で「未使用」「使われていない」「片付け」「削除」「unused」など。クローズ済みも）。見つかったら番号と状態を表の前に一覧で書く（止まらない）。#135 に CHAT-1205-PRP-85 の中断のコメントがあることを確かめ、上の決定のとおり、閉じる理由（配信するページの `abs.twimg.com/sticky` は0件、CSP の img-src は `'self' data: https:` で名指しが無く外す行も無い。CHAT-1205-PRP-84 の `## 報告` の 3）を1〜2行のコメントにして `gh issue close` で閉じる（「状況:」ラベルがあれば外す）
2. 今の origin/cloudflare で、種類ごとに使われていないものを洗い出す: (a) Python・JS・Worker の関数・定数・クラス (b) スクリプトのファイル（`scripts/`・`workers/`・ルートと `assets/` の .js）(c) 画像（`img/` ほか）(d) CSS のセレクタ（`style.css` ほか。HTML の焼き込みと JS・生成スクリプトの文字列の両方で引く）(e) データのファイル（`data/` ほか）(f) ワークフローとその段。調べ方（grep の語・道具）はログの `## 経過` に書く。新しい依存（pip・npm のパッケージ）は入れない（標準ライブラリと既にある道具で調べる）
3. ログの `## 経過` に表を全件で書く（略さない）: 種類・場所（ファイルと行）・最後に使っていたもの（分かれば、退役・置き換えたページや issue）・調べた参照（どこを見て無かったか）・処理の案（消す／残す／要判断）・理由。`git branch -r --no-merged origin/cloudflare` の各ブランチが使っているものは、その名前を書いて「要判断」にする。`## 報告` の「判断が必要なこと」には、表の「消す」「要判断」の件数と、平野さんが決める項目を短く書く（表への参照でよい）。#135 を閉じたことも書く

## 止まる条件
- 同じ論点の open issue に、他セッションの着手中コメントがある（表を作らずに止まり、番号を報告する）
- 洗い出しに新しい依存（パッケージ）が要ると分かった（入れずに、標準の道具でできた範囲の表を書いて止まる）
- 1つのセッションで全部を調べ切れない（調べた種類の表を書き、残った種類を報告に書いて止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（変わるのは docs/logs と docs/decisions だけ）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-86.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1205-prp-audit は無い → `git checkout -b work/1205-prp-audit origin/cloudflare`（31aad4178）。実装を含まない（読むだけ・ログのみ）ため 0章ゲートの対象外

## 報告
- 状態: 作業中
- ブランチ: work/1205-prp-audit
- ログ: https://github.com/retroeater/mj/blob/work/1205-prp-audit/docs/logs/CHAT-1205-PRP-86.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: #135
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 31aad417）: https://github.com/retroeater/mj-logs/tree/main/guide/31aad417

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/31aad417/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
