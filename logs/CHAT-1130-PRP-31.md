# CHAT-1130-PRP-31

- 着手日時: 2026-11-30
- 対象issue: #641
- ブランチ: work/1130-prp-pre
- 着手時HEAD: 2810eeaf8

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの放送対局のカードに、サムネイルが読めないときの代わりの画像（live/ と同じ形）を入れ、プレビューで止まる
Chat-Ref: CHAT-1130-PRP-31
マージ: 判断待ちで止まる（平野さんがプレビューを見てから、別の指示でマージする。公開の前に入れる変更を同じブランチに重ねてから、まとめて確認する）
貼る時機: CHAT-1130-PRP-29 の完了または判断待ちの後（0章で確かめる。同じブランチを続けて使うため。PRP-29 と同じセッションでも、新しいセッションでもよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1130-prp-pre を続けて使う（公開の前に入れる変更を1つのプレビューでまとめて確かめるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込む（rebase しない。live/ の直し〈CHAT-1130-LVP-66〉を読むために要る）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページ・データだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-29 のログの `## 報告` を読み、状態が完了か判断待ちで、PRP-29 の変更が origin/work/1130-prp-pre にあることを確かめる（無ければ何もせず止まる）。PRP-29 のログの状態の末尾に ` / 続き: CHAT-1130-PRP-31` を足して push する。

## 目的
live/ で、YouTube のサムネイルが読めないときの代わりの画像が直った（CHAT-1130-LVP-66、cloudflare にマージ済み）。pro/ の個別ページの放送対局のカードには、差し替えがまだ無い（CHAT-1130-PRP-21 のレビューの表の L22）。live/ と同じ形を pro/ に入れる。

### 決定（2026-11-30、平野さん）
- L22: 読めないサムネイルの代わりの画像を、live/ が直した形で pro/ にも入れる。公開の前に、公開の前の変更のブランチに足す（先の決定「live/ の代わりの画像を直すときに、pro/ にも同じ形を入れる」の条件がそろった）
- 質問52（PRP-29 の判断待ちへの回答）: AI 検索の名簿に在籍者の全員を足し、5大会に記録の無い在籍者のページでも「記録がありません」の趣旨で答えられるようにする。公開のブランチの作業（AI 検索の選手のカードの行き先）と一緒に入れる（この指示ではしない。docs/decisions に記録するだけ）
- 進め方: 公開の前に入れられる変更をまずすべて入れてプレビューで確認し、問題が無ければ本番に反映する

### 前提（チャット側。平野さんの決定ではない）
- 写す形の正は、CHAT-1130-LVP-66 のログの `## 報告`「pro/ に写すときの形（PRP 側へ）」の節（LVP のチャットの伝言）。要点: `data-fallback` に log/・live/ と同じ透明の GIF の data URI（live/ は `scripts/generate_live_pages.py` の定数 `THUMB_FALLBACK`、log/ の `BLANK_IMAGE` と同じ値）／差し替える JS は `assets/live.js` の `error` を捕まえる処理と同じ役のものを `assets/pro.js` に／枠の地の色（CSS）を付ける（付けないと透明の画像の下の面の色がそのまま見えて枠が見えなくなる）／CSP は `data:` を許しているので変えない
- 同じ値の定数を pro/ の生成に写すなら、live/ の定数を読む形にするか、同じ値であることを確かめる検査（LVP-66 の ThumbFallbackTest と同じ考え方）を足す。live/・log/ の側のファイルは変えない。共通の部品に出す必要があるなら、出さずに報告する
- 枠の地の色は、pro/ の個別ページのカードの面（ライト・ダーク）に合う変数を、LVP-66 の節の使い分けを読んで選ぶ。新しい色は作らない（PRP-26 で色の定義を1か所にまとめた後の変数を使う）
- 対象は pro/ の個別ページの放送対局のカード（「放送対局」と「放送対局（実況・解説）」の両方）と、「今後の予定」のサムネイルがあればそれも。選手の写真（X の画像）の扱いは変えない
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

## 手順
1. LVP-66 の節と、cloudflare の live/ の今の形（生成・JS・CSS）を読んで表にする。pro/ に同じ形を入れ、検査を足す（代わりの指定があること・値が live/ と同じこと。足した検査は修正前のコードで失敗することを確かめる）
2. pro/ を Actions の生成（`regenerate-page.yml`、`target_page: pro_pages`）で作業ブランチに作り直す
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests`）。生成物の差分を種類ごとに数えた表（見込み: pro/ の個別ページのうち放送対局のカードがある人だけ。トップ・ほかのページは 0）。プレビュー（付かなければローカル）で、サムネイルの要求を 404 にして、代わりの画像と枠の地の色を 360px と広い幅・ライトとダークで見る（LVP-66 と同じ確かめ方）。ふだんの見た目が変わらないこと。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」を docs/decisions/pros.md に足す

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 0章の確かめで、PRP-29 の変更が作業ブランチに無い
- 生成した pro/ の全ページに `<meta name="robots" content="noindex">` が残っていない（1件でも無い）
- 生成物の差分が pro/ の外に出た（毎朝の生成などで動いた差分・取り込みで入った差分として分けられるものは除き、分けたものを書く。PRP-25 の4大会の差分はそのまま残る）
- live/・log/ の見た目・ファイルが変わる
- テストが1つでも落ちる、または `regenerate-page.yml` の `check`（`pro_pages`）で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチ（work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- この指示では `cloudflare` へマージしない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く
- マージは冒頭の「マージ:」の行のとおり（しない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-31.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。同じ Chat-Ref のコミットは無い。#641 は open
- PRP-29 のログの状態は「判断待ち」で、PRP-29 の変更（最後は 2810eeaf8）は origin/work/1130-prp-pre にある。ローカルの work/1130-prp-pre はリモートと同じ。PRP-29 のログの状態に「 / 続き: CHAT-1130-PRP-31」を足し、このログと同じコミット（ec2e9cba5）で push
- `git merge origin/cloudflare`（db92c4756）: 衝突は `docs/decisions/pros.md` の末尾の追記どうし（こちらの PRP-29、cloudflare の PRP-30）だけ。両方を残した。解いた後:

```
## 2026-11-30（CHAT-1130-PRP-29）

- T3・K4・K5・K8（AI 検索にページの選手名を渡す・個別ページの例文・ローマ字の名前）の決定は docs/decisions/houou.md の同じ見出し（#654・#641）

## 2026-11-30（CHAT-1130-PRP-30）

- 最強戦の再生成（`regenerate-saikyo.yml`）の対象に、AI 検索の予定のデータ（`ask_data_schedule`）も足す（pro/ と AI 検索が同時に新しくなる）（#641）
（以下 PRP-30 の2行）
```

- 重なり: 未マージの work/（1101-prp-pub を除く）のうち、変えるファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・`style.css`・pro/ のテスト）に触れるのは 1028-lgn と 1104-lgn-policy の `style.css` だけ。どちらも log/・policy/ の規則で、`.mj-pro` の節とは別の箇所
- #641 に着手中のコメント（issuecomment-7275316563。コードを触った後に出したので順が逆になった）

### 1. live/ の今の形（cloudflare、LVP-66 の節と実物）と pro/ に入れた形

| 項目 | live/（写す元） | pro/ に入れた形 |
|---|---|---|
| 代わりの画像 | `generate_live_pages.py` の `THUMB_FALLBACK`（透明の GIF の data URI。log/ の `BLANK_IMAGE` と同じ値、ThumbFallbackTest） | `live_row()` が `live_pages.THUMB_FALLBACK` をそのまま使う（`generate_pro_pages.py` は前から `generate_live_pages` を読んでいる。定数は写していない） |
| 差し替える JS | `assets/live.js` の DOMContentLoaded の後の、捕捉段階の `error` で `data-fallback` があれば src を替えて属性を消す | `assets/pro.js` の個別ページの処理に同じ役の処理。pro.js は `defer` なので、読み込みの前に失敗していた画像（`complete` かつ `naturalWidth` 0）も替える（log.js と同じ考え方） |
| 枠の地 | 白地の行 `.mj-live-n-thumb` は `--mj-n-avatar`（面の上なので。暗い配色では groove が面と同じ色） | `.mj-pro-live .mj-pro-thumb` に `--mj-n-avatar`（カードは面〈ライト #fff・ダーク #1c1c1e〉の上。新しい色は作っていない）。`.mj-pro-live` に絞ったので top/ の `mj-pro-thumb` には効かない |
| CSP | `img-src` が `data:` を許す | 変えていない |

- 対象: 「放送対局」と「放送対局（実況・解説）」の面はどちらも `live_row()` を通る。「今後の予定」の行（`plan_row()`）には画像が無い。選手の写真は変えていない。top/ のサムネイル（`generate_top_page.py`）は対象外で変えていない
- 検査: `test_pro_pages.py` の `test_thumb_falls_back_like_live`（サムネイルのある行だけに live/ と同じ値の `data-fallback`・値が log/ と同じ・CSS の地）。修正前のコード（生成と CSS を戻す）では FAILED（failures=1）
- コミット 723d16bc8

### 2. 生成（Actions、作業ブランチ）

- 起動の前に、動いている・待っている実行が無いことを確かめた。`regenerate-page.yml` の `pro_pages` はスプレッドシートを読むだけ
- `check: true`（run 46398096442）success、「pro_pages: 通る(--check)」「止まるページなし」→ 本生成（run 46398305660）success、コミット b69a1c0a0

| 種類 | 件数 |
|---|---|
| pro/<slug>/index.html（放送対局のカードのある人） | 473（473人全員。カードのある個別ページは 473） |
| pro/index.html（トップ）・pro/ のほかのファイル | 0 |
| pro/ の外 | 0 |

- 変わった行は 1,393行で、足した行から ` data-fallback="…"` を除くと消えた行とすべて一致（ほかの違いは無い）。`mj-pro-thumb` の 1,393枚すべてに付いた
- pro/ の noindex: 1,099ページすべてにある（欠け0件）
- live/・log/ のファイルの差分（origin/cloudflare との比べ）は0。作業ブランチの pro/ の外の差分は前からの PRP-25 の4大会の分で、この指示のコミットには無い

### 3. 画面の確かめ（プレビュー、Workers Builds: mj success）

- `/pro/sho.shiratori.23/`（放送対局のカード6枚）で、サムネイル（img.youtube.com）の要求を 404 にした場合とふだんを、360px・1024px、ライト・ダークで見た（Playwright、UA に mj-internal）

| 配色 | 幅 | 404 のとき | ふだん |
|---|---|---|---|
| ライト | 360・1024 | 6枚とも透明の画像（`data-fallback` は外れた）、地は rgb(209,209,214) の枠が見える | 6枚ともサムネイル（320px の画像） |
| ダーク | 360・1024 | 同じ、地は rgb(72,72,74) | 同じ |

- ふだんの見た目: 足した地の色を外した描画と画素で比べ、ライト・ダークとも同じ（画像が枠を覆うので地は見えない）
- 画面外の lazy の画像（読み込みの前）は差し替わらない（360×640 で開いた直後、下の6枚とも元の src のまま・`data-fallback` が残る。Chromium）

### 4. 差分レビュー（新しい文脈のサブエージェント、1回）

- must-fix・should-fix なし。勧め: 起動時の走査（`complete && naturalWidth === 0`）が古い WebKit・Chromium の lazy の実装で画面外の画像を替えないかを実機で見る → Chromium は上のとおり確かめた。Safari はこの環境に無く未確認
- nit: コメントの形（pro.js の関数の説明はほかも `/* */` なので残した）／検査の中の import（残した）／地の色は読み込み中にも見える（live/ の行と同じ）／top/ のサムネイルに差し替えが無い（指示の対象外）／img.youtube.com は消えた動画に 404 で灰色の JPEG を返すことがあり、その場合は差し替わらない（live/ も同じ）
- 確かめられたこと（レビュー）: 生成物の行はすべて属性を足しただけ／処理は node のテストの経路に入らない／無限ループは無い／img 以外の error は除く

### 5. 決定

- docs/decisions/pros.md に L22・質問52・進め方（54f8f828c）

## 報告

- 状態: 判断待ち / 続き: CHAT-1201-PRP-32
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1130-PRP-31.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: プレビューあり（URL は最終報告）。この版の印: pro/ の個別ページの放送対局のサムネイルの `<img>` に `data-fallback` がある
- マージ: 未（判断待ち。PRP-23・25・26・29・31 が同じブランチにある）
- issue: #641（コメント）
- 判断が必要なこと:
  - マージの時機（同じブランチの PRP-23・25・26・29・31 をまとめて）
  - top/ のサムネイル（`mj-pro-thumb`、`generate_top_page.py` の `thumb_html`）には差し替えが無い（この指示の対象外。入れるなら別の指示で）
- 未確認の項目:
  - Safari での見え方（この環境に WebKit が無い。画面外の行が替わらないことは Chromium で確かめた）
  - 本番での見え方（マージしていない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 47f7c6f5）: https://github.com/retroeater/mj-logs/tree/main/guide/47f7c6f5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/47f7c6f5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/47f7c6f5.md
