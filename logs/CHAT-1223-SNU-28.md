# CHAT-1223-SNU-28

- 着手日時: 2026-12-23
- 対象issue: #577・#572・#708
- ブランチ: work/1223-snu
- 着手時HEAD: a42663cedb

## 指示

【Claude作成】Claude Code 向け指示：最強戦の ABEMA の手作業を減らす（ライブ枠から卓ごとの動画への自動の切り替え #577・新しい年度の最初の回の検知 #572）と、最強戦の改善案20個の採否の記録

Chat-Ref: CHAT-1223-SNU-28

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-snu を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
最強戦2027の開幕までに、平野さんの手作業を2つ減らす。(1) 卓ごとの動画が出た後に【3】手動補正のライブ枠の行を消す作業を無くす。(2) 新しい年度の最初の回を、手で確かめなくても毎週土曜の検知で知らせる。あわせて、最強戦の改善案20個への採否を記録する。

### 決定（2026-12-23、平野さん）
最強戦の改善案20個（SNU のチャット）への回答:
- 採用（この指示で作る）: 9 「▶ 再生」をライブ枠から卓ごとの動画へ自動で切り替える（#577 の残り）・10 新しい年度の最初の動画も自動で知らせる（#572）
- 採用（別の指示・手作業で進める。未実装）: 1 最強戦トップに現最強位と直近の結果を出す・2 `/saikyo/?q=` を個人成績への 301 にする・3 2027年度のページを日程の発表後すぐ出す準備・8 名前かなの候補がある人を入れる（#628）・12 全国アマチュア最強位の2022・2023年度を公開する（#632）・13 順位の穴埋めを「決勝」の17卓に絞る（#630）
- 検討: 11 順位を使わないランキング部門を先に足す（#633）
- 却下: 16 連盟外の出場者の個別ページを作る。理由は、自団体以外の人はデータの品質を含めて保証できないため
- 見送り: 20 個人成績のレーダーチャート（最強戦の分、#702）
- 18 読者アンケート（#574）は、アンケートを盛り上げるような1ページものを作りたい（中身は未定）
- 最強戦2027のページを日程の発表後すぐ出す作業は、SEO の系列でなく最強戦の系列で行う（SEO のチャットで決定。採用そのものは docs/decisions/seo-bing.md の 2026-12-23〈CHAT-1223-SEO-46〉に記録済み）

### 前提（チャット側。平野さんの決定ではない）
- 自動の切り替えの元の決定は docs/decisions/saikyo.md「2026-10-15（CHAT-1015-SKR-03）」の 3（【3】に「放送枠URL」の列を足し、【2】に回があればそれ、無いときだけ放送枠を使う）
- チャット側の判断:
  - 優先の順は、【3】の「URL」 → 【2】の回の URL → 【3】の「放送枠URL」。【3】の「URL」が今までどおり【2】を上書きする動きは変えない
  - 「放送枠URL」の値は列でライブ枠と分かるので、URL の形によらず（短縮 URL も）ボタンは「▶ 再生」にする。ヒーローの画像はリンクにしない今の形（2026-10-23〈CHAT-1023-SKV-03・06〉）のまま
  - 「放送枠URL」を使った卓には「ABEMA の回の URL ではありません」の警告を出さない。代わりに、放送枠を使った卓の数を生成のログに1行で出す
  - 卓に当たらない【3】の行の数え方（朝の報告の15節、`scripts/count_waiting.py`）は、「放送枠URL」だけの行も数える
- 【3】の見出しは平野さんが足す（この指示のマージの後。【3】に機械で書かない）。列が無い間も、今までと同じ生成物・同じ動きになること
- 検知は、今の「最新の年度の最大の番号の次」に加えて、次の年度の作品の最初の回（例 `68-38_s27_p1` から）も見る。作品の番号（`68-38`）が変わった年は見つけられないので、その限界を docs/notes/abema-book.md と #572 の本文に残す
- 改善案15（#708、対戦成績の候補が隠れる件）は、チャット側が 2026-12-23 に cloudflare の版をローカルの Chrome で動かして確かめた: `?name=<選手>` を開き、「変更」で左に1字入れ、0・60・400ms 後に右の欄へフォーカスを移しても、右の候補は出たまま（8件）。候補は #752 で共通の部品 `assets/suggest.js` に替わり、一覧は左右で別になり、`assets/saikyo.js` に 120ms のタイマーは無い。平野さんの回答は「確認する」

## 手順
1. 0章ゲート（#577・#572・#708 の state とコメント、未マージの work/ との重なり）を確かめ、#577・#572 に着手中のコメントを書く
2. 【3】の「放送枠URL」の切り替えを作る。列が無い・空・回がある・回が無い・【3】の「URL」もある・短縮 URL の各場合の検査を入れる。列の無い今のシートで saikyo_pages を生成し、生成物が変わらないことを確かめる
3. 次の年度の最初の回の検知を作る。今の年度の回だけ・次の年度の回が出た・確かめられない、の各場合の検査を入れる。次の年度の回が 404 なだけで「確かめられない」にしない。作業ブランチで regenerate-saikyo.yml を手動実行して、書き込まない入力で検知の結果の1行を見る（入力の意味は先に確かめる）
4. 記録とマージ: docs/notes/abema-book.md（「タブ」「生成の読み方」「新しい回の検知」）と #572 の本文の「弱点」を今の形に置き換える。決定を docs/decisions/saikyo.md に足す。#708 は、上の前提をコードで確かめ（`saikyo.js` にタイマーが無い・一覧が左右で別）、合っていれば結果をコメントして閉じる。マージの後、#577 に、済んだこと・平野さんが【3】に足す見出しの名前をコメントし、本文の「作るときに決めること」に残りが無ければ閉じる

## 止まる条件
- #577・#572・#708 に他セッションの着手中のコメントがある
- 列の無い今のシートで生成物が変わる（ほかのシートの変更による差分は、分けてログに書いて進む）
- ほかの系列の決定（docs/decisions/saikyo.md の 2026-10-23 以後）と、上のチャット側の判断が食い違う
- 新しい外部ドメイン・依存・ワークフロー・Secret が要ると分かった
- 未マージの work/ ブランチが scripts/lib/abema_book.py・scripts/update_abema_book.py・scripts/count_waiting.py・scripts/generate_saikyo_pages.py の同じ関数を変えている（work/1223-tds は判断待ちで generate_saikyo_pages.py を触っている見込み〈要確認〉。同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-SNU-28.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-23）

- 指示欄の末尾は「この行が指示文の最後の行です。」で、貼られた指示文と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 同じ Chat-Ref のコミットなし。SNU は続きの系列（-28）なので、識別子の重複の確認の対象外
- #577・#572・#708 は open。他セッションの着手中は無い（#577 の CHAT-1223-AUT-04 は同日に完了のコメントあり）。#577・#572 に着手中を書いた
- 未マージの work/ で対象の4ファイルを触るのは work/1223-tds の `generate_saikyo_pages.py` だけ。トップの題名・説明文（`TOP_TITLE`・`write_menu()`・足した `top_title()`・`top_lead()`）で、この指示の関数（`Table`・`attach_videos()`・`build_table_hero()`）と重ならない。止まらずに進めた
- docs/decisions/saikyo.md の 2026-10-23 以後の決定と、チャット側の判断に食い違いなし
- 「マージ: 条件つき承認」の「止めるもの」: 列が無い今は公開ページの見た目が変わらず、当たるものなし

### 実装

- 放送枠: `abema_book.table_cells()` が、【3】で上書きした後も URL の無い卓だけに「放送枠URL」を使い、使った印を残す。`attach_videos()` が `Table.is_slot` に移し、警告を出さず「放送枠URLを使った卓: N」を出す。ボタンは URL の形によらず「▶ 再生」
- `count_waiting.py` は「放送枠URL」だけの行も数える（列が無くても動く）
- `OVERRIDE_HEADER` にも足した（【3】が空のときだけ書く見出し。今の【3】は空でないので書かれない）
- 検知: `latest_episode_ids()` が次の年度の最初の6回も返す。注釈では「s27_p1」の形で書く。知らせの文は「【3】の『放送枠URL』は消さなくてよい」に直した

### 検証

- 単体: `python3 -m unittest discover -s scripts/tests` 4371件 OK（skipped 1）、`node --test scripts/tests/js/*.test.js` 499件 pass
- 新旧の比べ: `regenerate-page.yml` を `target_page=saikyo_pages`・`dry_run`・`compare_ref=origin/cloudflare` で手動実行（ https://github.com/retroeater/mj/actions/runs/51340738362 ）。「compare: 差分なし」、変わったファイル 0件。動画URLのある卓 639、放送枠URLを使った卓 0。列の無い今のシートで生成物は変わらない
  - 1回目（run 51340338009）は `compare_ref` を `cloudflare` と書いて失敗した（ランナーにあるのは `origin/cloudflare`）。書き方の誤りで、コードの失敗ではない
- 検知: `regenerate-saikyo.yml` を `abema=dry_run`（【2】に書かない）・`regenerate=false` で手動実行（ https://github.com/retroeater/mj/actions/runs/51340332761 ）。注釈の1行:
  「新しい回: 無し（既にある回 68-38_s26_p57 200、p58 404・p59 404・p60 404・p61 404・p62 404・p63 404・s27_p1 404・s27_p2 404・s27_p3 404・s27_p4 404・s27_p5 404・s27_p6 404）」。次の年度が 404 でも「確かめられない」にならない
- 過去の年度の最初の回をサムネイルで見た: s25・s26 は p1〜p8 が 200、s27 は p1〜p8 が 404、s22〜s24 は p1〜p8 が 404
- 404 の理由は作品の番号の違い: 生成物の回のIDを年度ごとに集めると、2018・2019 は `68-38_s18`・`s19`、2020〜2024 は `68-29_s1`・`68-32_s1`・`68-34_s1`・`68-36_s1`・`68-37_s1`、2025・2026 は `68-38_s25`・`s26`。どの年度も最小の番号は p1。検知の限界（作品の番号が変わった年）は実際に起きてきたものなので、docs/notes/abema-book.md と #572 の本文に書いた

### #708

`assets/saikyo.js`・`.min.js` に `setTimeout`・`applySuggest` は0件。候補の一覧は左右で別（`saikyo_vs_suggest`・`saikyo_vs_suggest_right`）。前提と合っていたので、結果をコメントして閉じた（ブラウザの動きはチャット側の確かめ。Code では動かしていない）

### 自己レビュー（サブエージェント）

1回目:

| 指摘 | 扱い |
|---|---|
| 要修正: 全部がタイムアウトすると、確かめる数が 7→13件になったため最長約17分かかり、ジョブ `abema` の10分を超えて知らせも注釈も出ない（`run_detect()`） | 直した（8fa7b13b59）。応答の無い回が出たら残りを確かめない。検査を足した |
| 要修正: `docs/notes/saikyo-page-design.md` の「ABEMA で見る」・「▶ 再生」・動画URLの読み方が古い | 直した（8fa7b13b59） |
| 要修正: 作品の番号が変わる限界の書き方が弱い（2020〜2024年度は毎年変わった。変わった年は「無し」と出る） | 直した（e83ccb7ef5・8fa7b13b59、#572 の本文） |
| 「放送枠URL」に http・https 以外の値を入れると、ボタンが出ないのに警告も出ない | 直した（8fa7b13b59）。警告を出す |
| 「放送枠URL」に回の URL を入れると、回として扱われ画像もリンクになる | 意図どおり（入れ間違いでしか起きず、見え方も回として正しい） |
| 見出しの書き間違いは黙って無視される | 意図どおり（任意の列）。#577 のコメントで正確な見出しと確かめ方を伝える |
| 書き方の提案2件（docstring・件数の直書き） | 直した（8fa7b13b59） |

2回目（8fa7b13b59 だけ）: 要修正なし。書き方の提案1件（`attach_videos()` の警告の「リンクだけ出し」が、http・https でない値では合わない）は直さず、#577 のコメントに書いた。

直しの後の確かめ（4dcaf78e7b。以後のコミットはログだけ）:

- 単体 4372件 OK（skipped 1。5つに分けて実行: 1390＋687＋1203＋515＋577）、JS 499件 pass
- `check-assets.yml` success（ https://github.com/retroeater/mj/actions/runs/51341286737 ）
- `saikyo_pages` の新旧の比べ「compare: 差分なし」（ https://github.com/retroeater/mj/actions/runs/51341302119 ）
- 検知「新しい回: 無し」、次の年度の6回は 404（ https://github.com/retroeater/mj/actions/runs/51341294673 ）

### マージ

- `python3 scripts/check_before_merge.py merge` が通り、`git push origin work/1223-snu:cloudflare`。範囲は `bd45dff601..794d9f9d4f`
- マージの push の全ページの再生成（ https://github.com/retroeater/mj/actions/runs/51342003878 ）は success・「変更なし」。放送枠URLを使った卓 0。Workers Builds の check-run は success
- #577: 平野さんが足す見出し `放送枠URL` と動きをコメントし、「作るときに決めること」に残りが無いので閉じた。#572: 本文（確かめる範囲・すること・弱点）を今の形に直し、コメントした（知らせ先なので開いたまま）

## 報告

- 状態: 完了
- ブランチ: work/1223-snu
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1223-SNU-28.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1223-snu
- 確認用URL: なし（生成物の変更なし）
- マージ: 済（794d9f9d4f）
- issue: #577（閉じた）・#708（閉じた）・#572（本文を更新。知らせ先なので開いたまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 「放送枠URL」の列を足した実際のシートでの動き。今は列が無いので、単体の検査だけで確かめた。平野さんが【3】手動補正の1行目に見出し `放送枠URL` を足し、最初のライブ枠を入れた後の再生成のログで「放送枠URLを使った卓: N」が入れた卓の数になるかを見れば済む
  - 予約の起動での検知。初回は 2026-12-26（土）04:00 JST の毎朝の運行。ジョブ `abema` の注釈の1行に `s27_p1` があれば済む（手動実行では確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 511a12ee）: https://github.com/retroeater/mj-logs/tree/main/guide/511a12ee

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/511a12ee/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/78274806.md
