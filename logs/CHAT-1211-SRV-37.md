# CHAT-1211-SRV-37

- 着手日時: 2026-12-11
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 0af029260f（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：最強戦・動画の一覧・log/ の検索を直す（読みで探せる・「戻る」で読み直す・重さ。プレビューで止まる）
Chat-Ref: CHAT-1211-SRV-37
マージ: 判断待ちで止まる
作業ブランチ: クラウドセッションで実行する。work/1211-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1211-SRV-32 で見つかった検索の不具合のうち、いま動いているチャットが無い系列（最強戦・動画の一覧・log/）の分を、SRV が直す。作業ブランチのプレビューまで作って止まり、マージは平野さんがプレビューを見た後にする。

### 決定（2026-12-11、平野さん）

- 動いているチャットが無い系列（最強戦〈HTH・SKD・SKP〉・動画の一覧〈WHS、video_wayhome.js〉・log/〈LGN〉）の分は、SRV が全体の直し（#734）の続きとして直す（案A）
- 直すもの（SRV-32 の (b) の番号。SRV-32 の判断6・7 で、伝言して直すと決めたもの）:
  - (b)8 saikyo/vs（左右の欄）: 名前だけで照合していて、読み・ローマ字で探せない（ひらがな「かつまた」で候補が0件。SRV-35 の判断4 も同じ件）
  - (b)32 のうち saikyo.js の最近見た選手: pageshow の読み直しが無く、ブラウザの「戻る」で戻ると古い一覧が残りうる（league.js の分は #752 で扱う）
  - (b)10 動画の一覧（帰り道・プロテスト・Mつく・女流勉強会、video_wayhome.js）: `toLowerCase` だけで、全角半角・カタカナとひらがなを寄せず、出演者の読みも持たない
  - (b)11 log/: 駅名にだけ読みを持たせる（案A）。店名には持たせない（使われ方を見てから足す）
  - (b)22 log/ の結果と候補: 打つたびに店1,595・投稿2,305を走査している（297ms）
- 最近見た選手の行の消すボタン「✕」は、操作の印（図形）として 3:1 の段で扱い、今のまま（CHAT-1211-SRV-36 の判断1・案B）

### 前提（チャット側。平野さんの決定ではない）

- 直し方の案（SRV-32 の (b) の「直し方の案」の列。実物に合わせて変えてよい）:
  - (b)8: `saikyo_vs_data` に読み・ローマ字を足し、照合を search_match.js の `mjSearch`（normalize）に寄せる。読みの出どころは、pro/ の search.json と同じ選手マスタ
  - (b)32: pro/・calendar と同じ形で、pageshow（`persisted`）で最近見た選手を読み直す
  - (b)10: 照合を search_match.js の normalize に寄せ、出演者の読みを `data-info` に足す（4番組の生成スクリプトのうち、出演者を書く1か所ずつ）
  - (b)11: 駅名の読みの表を1つ作り（log/ に出る駅だけ。表の置き場は docs/notes/log-page.md の決まりに合わせる）、生成のときに検索の索引へ足す。読みは確かな出典で作り、出典の分からない駅は空のままにして報告に一覧を書く
  - (b)22: 店と投稿の検索の索引を前もって作り（生成時か読み込み時に1回）、打つたびの走査をやめる
- 確かめ方（docs/instruction-template.md の入力の部品の行）: 直した欄ごとに、ひらがな・カタカナ・ローマ字・全角半角で打つ、変換中、指（touch）、絞り込みとの組み合わせを試す。遅い端末（CPU 6倍遅く、SRV-32 と同じ計測）で、log/ の打つたびの時間を直す前後で比べる。「戻る」は saikyo/players で、選手のページへ移ってから戻る操作を試す
- 候補の見た目は CHAT-1211-SRV-36 で直した（ed39588765）。この指示では見た目を変えない
- 動きの差（Esc・Enter・Tab など）は #752 で扱うので、この指示では変えない
- 未マージの work/ ブランチとの重なり（要確認）: 最強戦・動画の一覧・log/ のファイルを変えているもの。JBK（女流勉強会）は動いているので、video_wayhome.js と勉強会の生成スクリプトの重なりは特に確かめる
- 全ページの再生成が要るとき（`data-info`・索引を変えるため、当たる系統の再生成）は CLAUDE.md「判断・作業の原則」のとおり

## 手順

1. work/1211-srv を用意する。未マージの work/ ブランチのうち、変えるファイル（saikyo.js・saikyo/vs の生成・video_wayhome.js と4番組の生成スクリプト・log/ の JS と生成）の同じ関数を変えているものを表にする。前提の直し方の案が実物と食い違えば止まる。
2. 直す。当たる系統を再生成し、`python3 -m unittest discover -s scripts/tests` と、当たる JS のテストを回す。直した照合には、ひらがな・カタカナ・ローマ字・全角半角で引けることを確かめるテストを足す。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-11（CHAT-1211-SRV-37）` の節で書く。
3. 確かめる: (a) 前提の確かめ方のとおりに試した表（欄ごとに、打った語・直す前の結果・直した後の結果）(b) log/ の打つたびの時間の前後 (c) 駅名の読みの表の件数と、空のままにした駅の一覧 (d) 候補を出さないページで、画面・計算済みスタイルが直す前と同じ（CHAT-1211-SRV-27 と同じ代表13ページ×明暗×390/1280。ノイズは SRV-27 のログの既知のもの）(e) 差分をサブエージェントに1回レビューさせる（docs/notes/self-review.md。観点: 決定のとおりか・照合の寄せ方の漏れ・読みの出典・受け持ちの外の変更）。要修正が出たら、直さずに止まる。作業ブランチを push し、`## 報告` の「判断が必要なこと」に、平野さんに iPhone で見てほしいプレビューのページと操作（saikyo/vs で「かつまた」と打つ・帰り道で出演者の読みで打つ・log/ で「しんじゅく」と打つ・saikyo/players で選手へ移って戻る、など）を書いて止まる。マージはしない。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない
- 前提の直し方の案が実物と食い違う
- 未マージの work/ ブランチが、この指示で変える同じ関数・行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- 最強戦・動画の一覧・log/ のほかの系列の受け持ちのファイルを変える必要が出た（変えずに止まる）
- (d) で、ノイズ以外の違いが出た。レビューで要修正が出た
- 再生成で、Sheets API の 429 などによりページが欠けた

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（手順3 の (a)〜(c) の表、プレビューで見てほしいページと操作を含める）
- マージは冒頭の「マージ:」の行のとおり（プレビューで止まり、マージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1211-SRV-37.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed395887）: https://github.com/retroeater/mj-logs/tree/main/guide/ed395887

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed395887/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/c6f543a3.md
