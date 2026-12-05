# CHAT-1205-PRP-79

- 着手日時: 2026-12-05
- 対象issue: #641
- ブランチ: work/1205-prp
- 着手時HEAD: cf4b1cc20

## 指示

【Claude作成】Claude Code 向け指示：pro/ の個別ページの「すべての…（N件）」の文言・書籍の「もっと見る」・所属の正式な書き方を直してマージする Chat-Ref: CHAT-1205-PRP-79 マージ: 承認済み（条件: テスト〈CLAUDE.md の Python・Node すべて〉が通り、生成物の差が pro/ の中だけ〈pro/ のサイトマップの lastmod を含む〉で、作業ブランチの配信の中身のある最新のコミットの `Workers Builds: mj` が success であること） 貼る時機: いつでも（CHAT-1205-PRP-78 は完了・マージ済み） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp の作成と push、cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1205-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1205-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
公開した pro/ の個別ページを平野さんが見て出た直しを入れる。
決定（平野さん、2026-12-05）

* 個別ページのリンクの文言
   * 「すべての決勝進出」→「すべての決勝進出（N件）」
   * 放送対局の面の「すべて（N件）」→「すべての放送対局（N件）」
   * 放送対局（実況・解説）の面の「名前で検索（N件）」→「すべての実況・解説（N件）」
* 書籍の面の「もっと見る」は青字にしない。ほかのページの「もっと見る」と見た目をそろえる
* 所属は「東京」→「東京本部」のように正式な書き方にする（「支部」「本部」の両方があるので対応表を使う）。対応はブック `1WpSXlEKHw5-GUIxH0G9eSW2TUHRh6oc56FX57jRNqOM` の「所属」シートを正とする
   * 替えるのは個別ページ（名前の面のチップと説明文の「（東京本部・34期）」の所）と比較ページ（pro/compare/）だけ。pro/ のトップの表の列と絞り込みは今の短い書き方のまま
* このマージは承認済み（上の条件つき）

前提（チャット側。平野さんの決定ではない）

* 件数 N は、そのリンクの先で出る件数と同じ数にする（今の「すべて（N件）」「名前で検索（N件）」の N と同じ作り方。決勝進出は個別ページで数えているのと同じ数）。0件のときは今と同じくリンクを出さない
* 「もっと見る」: サイトの中のほかの「もっと見る」（houou/・live/・トップなど）の class と見た目を `git grep` で調べ、書籍の面をそれにそろえる。ほかのページの間でも見た目が違えば、いちばん多い形に合わせ、違いをログに書く（ほかのページは直さない）
* 「所属」シート: 生成と同じ読み取りの経路（サービスアカウント）で読む。読めなければ止まる（平野さんにシートの共有を頼むため）。シートの列・行の形をログに書き、短い書き方→正式な書き方の対応表を、全件ログに表で書く（所属の名前だけ。選手の名前は書かない）。在籍者の所属の値で対応表に無いものがあれば、生成は止めずに今の短い書き方のまま出して警告し、ログに書く。シートの値は手で直さない
* 比較ページで所属から絞り込みへ移るリンク（PRP-70）の行き先は、今の短い値（`?place=`）のまま
* 説明文（meta description・og:description を含む）の所属も正式な書き方にする
* 新しくシートを読むので、読み取りの回数（Sheets API の 429、#662）が増えすぎないかを確かめる（ほかの読み込みとまとめられるならまとめる）
* 記録: `docs/decisions/pros.md` に 2026-12-05（CHAT-1205-PRP-79）の節を足し、`docs/notes/pro-pages.md` を直す（読むシートが増えたこと）。#641 にコメントする

手順

1. 文言3つと「もっと見る」を直す。テストを直す・足す
2. 「所属」シートを読み、対応表で個別ページと比較ページの所属を正式な書き方にする。テストを足す（対応表に無い値・支部と本部）
3. テストを全部回す（AI 検索の player・redo などのテストが落ちた場合は、落ちたテストの名前をログに書いて止まる）。作業ブランチの ref で pro/ を作り直し、生成物の差が pro/ の中だけであることを確かめる。条件を満たせば cloudflare へマージし、マージの後の作り直しと本番の `Workers Builds: mj` が success か、本番の個別ページ（阿久津翔太 `shota.akutsu.34` と、支部の選手を1人）で新しい形であることを確かめる

止まる条件

* 「所属」シートが読めない
* 上の手順3 のテストの止まる条件
* pro/ の外の生成物に差が出た
* 作業ブランチの `Workers Builds: mj` が failure（原因の見込みを報告して止まる）、またはマージの後の本番の `Workers Builds: mj` が failure（マージは戻さずに報告して止まる）
* 外のサイト・API に触れるワークフローの一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 待機は、同じセッションで合計45分まで延長してよい

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-79.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続きの指示。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はあるが、貼られた指示文では見出しから「作業ブランチの片付け」までが改行なしの1行につながっていた（中身の欠けは無い）。#641 は open
- 作業ブランチ: origin/work/1205-prp・ローカルとも origin/cloudflare の祖先（マージ済み）。`git merge --ff-only origin/cloudflare` で進めた
- #641 に着手のコメント（7431764229）
- 文言（1cdd3eb2b）: 「すべての決勝進出（N件）」（N は `title_finals()`、比較ページの「タイトル戦決勝」と同じ数）・「すべての放送対局（N件）」・「すべての実況・解説（N件）」。行き先・件数の作り方・0件で出さないのは今のまま
- 「もっと見る」: 手を入れていない（前提と実物の食い違い）。`git grep` の結果、サイトの「もっと見る」は次の4つの形で、いずれも紺（強調色 `--mj-n-accent`）の文字:

| ページ | class | 文字の色（明るい地／暗い地、Playwright の計算値） |
|---|---|---|
| top/（新着の番組・誕生日・お気に入りの予定） | `mj-houou-card mj-houou-ask-more` | rgb(20,69,155)／rgb(138,180,248) |
| pro/ の個別ページの今後の予定 | `mj-houou-card mj-houou-ask-more` | 同上 |
| pro/ の個別ページの書籍 | `mj-houou-card mj-houou-ask-more`（`FOLD_MORE`） | 同上（top/ と色・大きさ・区切り線・左寄せまで同じ） |
| saikyo/vs/（対戦回数の多いペア） | `mj-saikyo-n-more` | rgb(20,69,155)／rgb(138,180,248)（白地のボタン・中央寄せ） |
| log/（店の一覧、JS が作る） | `mj-log-more` | `--mj-n-accent`（紺） |

  houou/・live/ に「もっと見る」は無い。書籍の面の「もっと見る」は、いちばん多い形（top/ と今後の予定）とすでに同じで、どれも紺の文字。
  「青字にしない」と「ほかのページとそろえる」を両方は満たせないので、指示に合わせて手を入れず「判断が必要なこと」に書いた
- 所属（aa4c58cc0・8031a4aac、テスト dcbdda794）: 「所属」シート（R_その他、`other_book.SPREADSHEET_ID`）を `sheets.fetch_records()`（生成と同じサービスアカウントの Sheets API）で読む。作業ブランチの dry_run（47478504635）で読めた。
  シートの形: 1行目が見出しで列は「所属」「日本語」「英語」の3つ、データは12行（1行1所属）。「所属」が名簿の値（短い書き方）、「日本語」を正式な書き方として使う（「英語」は読まない）
- 対応表（シートの全件、dry_run 47478632450 のログから）:

| 所属 | 正式な書き方（「日本語」） |
|---|---|
| 東京 | 東京本部 |
| 北海道 | 北海道本部 |
| 東北 | 東北本部 |
| 中部 | 中部本部 |
| 関西 | 関西本部 |
| 九州 | 九州本部 |
| 静岡 | 静岡支部 |
| 北陸 | 北陸支部 |
| 北関東 | 北関東支部 |
| 四国 | 四国支部 |
| 山口 | 山口支部 |
| 沖縄 | 沖縄支部 |

- 在籍者の所属の値（pro/ のトップの12種）はすべて表にあり、表に無い値の警告は0件
- 実装: `office_table()`（空の行は飛ばす、同じ所属に2つの書き方があれば警告して先の行、在籍者の所属で表に無い値は警告して短い書き方のまま）・`office_label()`。名前の面のチップの文字・説明文（画面・meta description・og:description）を正式な書き方に。チップの行き先（`?place=`）とトップの表・絞り込みは短い書き方のまま。
  比較ページは `compare.json` の値に `office`（正式な書き方。短い書き方と同じなら省く）を足し、`assets/pro.js` の `compareView()` が search.json の所属に重ねる（JS は変えていない。所属の欄の行き先は `filters` の `place=<短い書き方>` のまま）。search.json（ほかのページも読む）は変えていない。
  シートが読めない（無い・見出しの欠け・隠れた行）ときは生成を止める（正式な書き方の正なので。--check では理由にして続ける）
- 読み取りの回数（#662）: pro_pages の作り直しの Sheets API の呼び出しは 39（PRP-77 の 47469508818）→ 41（dry_run 47478632450、values.get が2つ増。ブックの情報〈spreadsheets.get〉は「書籍」と同じブックで使い回し、増えない）。上限の待ち 0 回。
  値の要求は `_select()` が生の値と表示の値の2回読む作りで、ほかのシートとまとめるには `lib/sheets.py` の変更（batchGet）が要るので、まとめていない
- テスト（`OfficeTest`、5件）: 本部と支部・表に無い値（警告して短い書き方）・空の行と二重の書き方・シートが読めないと止まる・チップの行き先と説明文（meta・og も）・トップは短い書き方のまま・比較ページの値。修正前のコードには `office_table()` などが無いので落ちる
- テスト: `python3 -m unittest discover -s scripts/tests` 2681件 OK。Node: workers/ask 257・pros-redirect 7・scheduler 47 pass（AI 検索の player・redo を含めて失敗なし）
- 作業ブランチで `regenerate-page.yml`（pro_pages）を実行（47478892998、success、e000b1100）。差は pro/ の 1099 ファイルだけ（個別ページ 1098・`pro/compare.json`）。`pro/index.html`・`pro/search.json` は変わらず（トップは短い書き方のまま）。
  shota.akutsu.34 は説明文が「…（東京本部・34期）。…」、チップは「東京本部」で行き先 `../?place=東京`、「すべての決勝進出（4件）」「すべての放送対局（12件）」「すべての実況・解説（90件）」
- e000b1100 の `Workers Builds: mj` success。プレビューの比較ページ（shota.akutsu.34 と支部の選手 hiroki.aoshima.33）で所属の欄が「東京本部／静岡支部」、行き先は `/pro/?place=東京`・`/pro/?place=静岡`。hiroki.aoshima.33 の個別ページのチップは「静岡支部」
- docs（609bca09c）: `docs/notes/pro-pages.md`（文言・「所属の書き方」・説明文・比較ページ・読むシート）。`docs/decisions/pros.md` に節
- レビュー（新しい文脈のサブエージェント、1往復）: 直すべき1件は「実況・解説の面が無い人にも『すべての実況・解説（N件）』が出る（N は名前の部分一致で、対局者として出た対局も入る）」。文言だけを変える決定どおりの実装で、行き先と件数は前の「名前で検索」のまま。
  生成物では「すべての実況・解説」の出る 474 ページのうち 365 ページに実況・解説の面が無い（例「すべての放送対局（7件）」「すべての実況・解説（7件）」が並ぶ）→ 手を入れず「判断が必要なこと」へ。
  軽微: 比較ページの JS で正式な書き方を重ねるテスト → 足した。--check でシートが読めないとき所属の全部に警告が並ぶ → 表が空なら警告しないようにした（b6f4a9939）。
  比較ページの選手の候補の一覧の「（東京・34期）」は search.json の短い書き方のまま → 範囲外として「判断が必要なこと」へ。`prepare()` の配線のテストは足していない
- b6f4a9939 の `Workers Builds: mj`・check success。テストは 2682 件 OK、Node は失敗なし
- マージ: push 直前に HEAD = origin/work/1205-prp と `merge-base --is-ancestor origin/cloudflare HEAD` を確かめ `git push origin HEAD:cloudflare`（cf4b1cc20..8f469c51d）
- マージの後: 「ページの再生成」success（47479695511、差が無くコミットなし）、「サイトマップの lastmod の同期」success、本番の `Workers Builds: mj` success（8f469c51d）
- 本番: shota.akutsu.34 は説明文（meta description・og:description も）が「…阿久津翔太（東京本部・34期）。…」、チップ「東京本部」（行き先 `../?place=東京`）、「すべての決勝進出（4件）」「すべての放送対局（12件）」「すべての実況・解説（90件）」。
  支部の選手 hiroki.aoshima.33 は「…（静岡支部・33期）。…」、チップ「静岡支部」（行き先 `../?place=静岡`）、「すべての放送対局（2件）」「すべての実況・解説（2件）」（実況・解説の面は無い。レビューの指摘の例）。
  比較ページ（`?a=shota.akutsu.34&b=hiroki.aoshima.33`、Playwright）の所属の欄は「東京本部／静岡支部」で行き先は短い書き方。pro/ のトップに「本部」「支部」は0件
- #641 に完了のコメント（7432031402）

## 報告
- 状態: 判断待ち / 続き: CHAT-1205-PRP-81
- ブランチ: work/1205-prp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-79.md
- 比較URL: https://github.com/retroeater/mj/compare/cf4b1cc20...8f469c51d
- 確認用URL: プレビューあり（URL は最終報告）。阿久津翔太・青嶋宏樹の個別ページと比較ページで所属が正式な書き方、リンクが「すべての…（N件）」
- マージ: 済（8f469c51d）
- issue: #641（着手と完了のコメント）
- 判断が必要なこと:
  1. 書籍の「もっと見る」は変えていない。書籍の面の「もっと見る」は top/・個別ページの今後の予定と同じ class・同じ紺の文字（`--mj-n-accent`）で、saikyo/vs/・log/ の「もっと見る」も紺の文字（`## 経過` の表）。「青字にしない」と「ほかのページとそろえる」を両方は満たせない。案: (a) サイトの「もっと見る」を全部ふつうの文字の色にする、(b) 書籍の面だけふつうの文字の色にする（ほかとそろわない）、(c) 今のまま
  2. 「すべての実況・解説（N件）」は、実況・解説の面が無い人にも出る（474 ページのうち 365）。N は名前の部分一致の件数（前の「名前で検索」の作り方）で、対局者として出た対局も入る。案: (a) 実況・解説の面が無い人には出さない、(b) N を実況・解説の件数にする（live/ に実況・解説だけで絞る指定は無いので行き先は検索のまま）、(c) 文言を戻す、(d) 今のまま
  3. 比較ページで選手を選ぶ候補の一覧の「（東京・34期）」は search.json の短い書き方のまま（決定の範囲は表の所属の欄と読んだ）。そろえるかどうか
- 未確認の項目: ブラウザでの本番の見え方（本番の HTML と Playwright での比較ページの描画までは確かめた）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj b202462d）: https://github.com/retroeater/mj-logs/tree/main/guide/b202462d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/b202462d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/420dd030.md
