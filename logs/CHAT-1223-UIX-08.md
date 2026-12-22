# CHAT-1223-UIX-08

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-uix-band
- 着手時HEAD: d682ad219b

## 指示

【Claude作成】Claude Code 向け指示：タイトル戦の年の並びの帯を期が先の順に・放送対局の「動画」の段から決勝を除く（マージまで）

Chat-Ref: CHAT-1223-UIX-08

マージ: 承認済み（チャットで）

貼る時機: CHAT-1223-UIX-06 のマージの後（cloudflare の `scripts/generate_live_pages.py` の `build_top_rows()` が「決勝」「ライブ」「動画」の順になっていることで確かめる。なっていなければ何もせず止まる）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-uix-band を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-uix-band の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-uix-band を使う（同じ系列の未マージのブランチと分けるため）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1223-UIX-02・03 で残った2件をそろえ、本番に入れる。

### 決定（2026-12-23、平野さん）
- タイトル戦の入口を年で絞ったとき、同じ年に2期以上ある大会のカードの帯も「第19期 WRCリーグ」の順（期が先）にそろえる。docs/decisions/title.md の「同じ年に同じ大会が2〜3期あるときは、そのカードだけ帯に期まで出す（例「JPML WRCリーグ 第14期」）。1期だけの大会は大会名だけ」のうち、順だけを置き換える（1期だけの大会は大会名だけのまま）
- 放送対局 /live/ のトップの「動画」の段からも決勝を除く（CHAT-1223-UIX-03 で「動画」の決勝を残した形を置き換える）
- この2件は、下の止まる条件に1つも当たらなければ、プレビューを見ずに cloudflare へマージしてよい（マージの可否を単独で聞いた答え）

### 前提（チャット側。平野さんの決定ではない）
チャット側で cloudflare（08fe82cae）と work/1223-uix-live のコードを読んだ。
- 帯: `scripts/generate_title_pages.py` の `build_years_data()` の `band = ... f"{p.taikai.name} {p.label}"`。出力の `title/years.json` は 54年・368枚で、期の付いた帯は 53枚（桜蕾戦・若獅子戦・WRCリーグ・WRC-Rリーグ・女流桜花・鳳凰戦）。描くのは `assets/title.js` の `card()`（帯を1つの文字列で出す）
- 入口のカード（`holder_band_html()`）は期と大会名を別の要素にし、1行に入らないときだけその間で折る。年の並びでも、390px の折れる所が入口と違って大会名の途中で折れるなら、同じ形にそろえる
- 西暦の大会が同じ年に2期以上ある例は今は無い。出たときは入口と同じ「大会名＋年」の順にする
- 「動画」: `build_top_rows()` の「動画」の条件に、「ライブ」と同じ決勝を除く条件（`p.slug != FINAL_SLUG`）を足す見込み。2026-12-23 の時点で「動画」にある決勝は2枚（第12期桜蕾戦 決勝・第7期WRC-Rリーグ 決勝）。空いた分は次の新しい対局が入り、12枚のまま
- 絞り込みの「配信: 動画」は変えない（決勝も出す）。コード・docstring・docs/notes で「動画の決勝は残す」と書いた所は直す
- 生成は、作業ブランチで `regenerate-page.yml` を手動実行する（title/ と live/ のトップ。dry_run で範囲を見てから本実行）。日付が進んだ分・シートの変更の分の差は想定内とし、件数と中身を報告に書く

## 手順
1. 2件を直し、生成し直す。直す前のコードで落ちる検査を、帯の順と「動画」に決勝が無いことについて1本ずつ残す（既にある検査を直してもよい）
2. 確かめる: `title/years.json` は、期の付いた帯の順のほかは一字一句同じ（カードの並び・行き先・名前・写真・字数）。/live/ の3段は、「決勝」が前と同じ、「ライブ」「動画」に決勝が0枚、どの段も12枚。390px・1280px の明・暗で、/title/ の年を絞った画面（2026年と、帯が最も長い年）と /live/ を開き、帯の字のはみ出し・切れが0であることを測る。画像は `docs/logs/` に残さなくてよい
3. 全テスト（Python・JS）と check-assets（作業ブランチで手動実行）を通してから cloudflare へマージする。マージの後、自動の再生成の後の本番で `/title/?year=2026` と `/live/` を確かめる。15分で本番が古いままなら判断待ちにせず「未確認の項目」に回して完了にする

## 止まる条件
- 手順2の確かめが1つでも合わない（日付が進んだ分・シートの変更の分と説明できる差を除く）
- 期の付いた帯の数が 53枚から ±3枚を超えてずれる
- 決定に無い見た目の変更が要る（前提に書いた、入口と同じ折れ方にそろえる分を除く）
- 未マージの work/ ブランチが `build_years_data()`・`assets/title.js` の `card()`・`build_top_rows()` を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる、#277）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-UIX-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。


<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d682ad21）: https://github.com/retroeater/mj-logs/tree/main/guide/d682ad21

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d682ad21/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
