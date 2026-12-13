# CHAT-1213-FCS-20

- 着手日時: 2026-12-13
- 対象issue: #376
- ブランチ: work/1213-fcs-drop

## 指示

【Claude作成】Claude Code 向け指示：進行中の期の昇降級予測で、最新の節にいない選手を前の節の表からも消し、前の節の枠も最新の節に合わせる（#376）
Chat-Ref: CHAT-1213-FCS-20
マージ: 判断待ちで止まる
貼る時機: CHAT-1213-FCS-19 のマージの後（0章で、work/1213-fcs-csv が origin/cloudflare に入っていることを確かめる。入っていなければ何もせず止まる）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1213-fcs-drop を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
進行中の期（取り込みの表）で、途中で抜けた選手を「抜けた後は最終結果に固定」して残す今の形（CHAT-1211-FCS-04・CHAT-1213-FCS-17〜19）をやめ、最新の取り込みの節にいない選手はどの節の表にも載せない形にする。前の節の枠（ボーダーの人数）も最新の節に合わせて遡って直す。

### 決定（2026-12-13、平野さん）
- 後の節の順位表にいない選手は、前の節の表にも載せない。次の節の順位表が入った時点で前の節からも消し、ボーダー（枠）も後の節に合わせて遡って直す（CHAT-1211-FCS-04 の「途中で抜けた選手は抜けた後は最終結果に固定、降級なら降級の枠を1つ減らす」を、進行中の期について置き換える。CHAT-1213-FCS-19 で docs/decisions に記録済み）
- 当てるのは進行中の期（取り込みの表）だけ。過去の期は変えない。過去の期の元データ（順位変動）は最終節にいた選手だけが載っており、最終節の後に入るデータはいつもこの形で洗い替えられるため、遡って直す必要があるのは進行中の期だけ
- 第1〜3節の枠は第4節の枠を使う（CHAT-1213-FCS-17 の決定。上の決定の「最新の節に合わせる」と同じ向き）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の案: 進行中の期の各表について、最新の取り込みの節にいる選手だけを全部の節に残し、前の節の順位はその選手たちの中で付け直し（同点は今の同点の扱いのまま）、全部の節の枠を最新の節の枠にする。点は各節の値のまま。これで前の節の確率を計算し直す。実物に合わせて変えてよい（変えたら報告に書く）
- 今の第43期後期では、E3 2組の3名が第1節だけにいる（CHAT-1213-FCS-18 の報告）。直した後は第1節の表が 50名になり、第1〜4節とも 50名になる見込み（要確認）。E3 は降級の枠が無いので枠は変わらない
- 次の取り込み（第5節、1/14 の予定）で抜けた選手が出たら、その選手は第1〜4節の表からも消え、第1〜4節の枠も第5節の枠になる。取り込みのたびに前の節の確率を計算し直す（進行中の期の表は古いまま使わない、今のまま）
- 途中で抜けた選手の「降級（途中棄権）」「残留（途中棄権）」の表示は、進行中の期では出なくなる。過去の期の表示の部品は残す（過去の期のデータに出る場合のため。出るかは要確認で、出なければその旨を報告に書く）
- シートの行は消さない（読み取りと生成で除く）。「鳳凰」シートには書き込まない

## 手順
1. #376 に着手中のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、`lib/houou_live.py`・`generate_houou_pages.py`・`scripts/houou_forecast_calc.js`・`assets/houou_forecast.js` を変えている未マージの work/ を確かめる
2. 上の案で `build_units()` などを直し、テストを足す（最新の節にいない選手が前の節から消えること、前の節の枠が最新の節の枠になること、過去の期の表が変わらないこと）。作業ブランチで昇降級予測を再生成する（シートには書かない）
3. プレビューで、第43期後期 E3 2組の第1〜4節（人数がそろうこと）・C2 の第1節・過去の期の途中で抜けた選手のいる表（第42期 A1 第10〜12節など）が変わらないことを、360px と 1280px で確かめる。docs/decisions/houou.md にこの指示の節を足し、判断待ちで止まる。平野さんに見てほしいページを報告に書く

## 止まる条件
- 0章の前提（work/1213-fcs-csv が origin/cloudflare に入っている）が合わない
- #376 が Open でない、または他のセッションの着手中のコメントがある
- 生成物の差分が、第43期後期の昇降級予測の json（`43-2.json`・`prob/43-2.json`・`players.json`）のほかに及ぶ（過去の期の json が変わったら止まる。想定外の行は全部ログに書く）
- 「鳳凰」シートに書き込む形になった
- 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
- docs/decisions/houou.md の追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら置き換え・拡張してよい）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（第43期後期の表ごとの各節の人数の表〈直す前と後〉を書く）
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-FCS-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`FCS` の重複は最初の指示ではないので対象外。0章: 指示欄の末尾が指示文の最後の行と一致（push 後に確かめた）。work/1213-fcs-csv は origin/cloudflare に入っている（`git merge-base --is-ancestor origin/work/1213-fcs-csv origin/cloudflare` が真）。#376 は open、ほかのセッションの着手中のコメントなし（最後は CHAT-1213-FCS-19 の結果）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- 作業ブランチ: work/1213-fcs-drop はローカル・リモートとも無かったので `git checkout -b work/1213-fcs-drop origin/cloudflare` で作り、`push -u` した
- 手順1: #376 に着手中のコメント（7664079245）
- 未マージの work/ ブランチで4ファイル（`scripts/lib/houou_live.py`・`scripts/generate_houou_pages.py`・`scripts/houou_forecast_calc.js`・`assets/houou_forecast.js`）を変えているもの: work/1212-fcs-pub と work/1213-sug が `scripts/generate_houou_pages.py` を変えている。この作業は `generate_houou_pages.py` を変えない（変えるのは `scripts/lib/houou_live.py` だけ）ので止まらない。`houou_live.py` を変えている未マージのブランチは無い
- 実物の確かめ:
  - 途中で抜けた選手の扱いは `houou_live.build_units()`（進行中の期の表）だけにあり、ブラウザ（`assets/houou_forecast.js` の `positions()`）と計算（`scripts/houou_forecast_calc.js`）は、表の選手の `end`・`result` があるときだけ「（途中棄権）」として扱う。進行中の期の表から抜けた選手を除けば、ブラウザ・計算とも変えずに済む（前の節の順位はブラウザ・計算とも各節の累計で並べるので、残った選手の中で付け直しになる。枠は表に1つで全部の節に使う）
  - 過去の期の元データ（順位変動 `houou/race/*.json`）で途中で抜けた選手のいる表は3つ: 24-1 D2（第4節まで・残留）、28-2 D2（第4節まで・降級）、42-0 A1（第8節まで・降級）。過去の期の表示の部品は使われているので残す（指示の前提の「要確認」の答え。指示の例の「第42期 A1 第10〜12節」は第8節で抜けた選手のいる表）
- 直し（64f1bed8b7）: `build_units()` で、表に載せる選手を最後の取り込み（asof）の行のうち帯が「途中棄権」でない選手だけにし（並びは asof の順位）、前の節の行もその選手だけを使う。昇級・降級の人数は asof の行（「途中棄権」を除く）の帯の数（抜けた選手の分の足し戻しはやめた）。使われなくなった `last_round()`・`STAY_RESULT` を消した。シートの行は消さず、「鳳凰」シートには書かない（取り込みのコードは変えていない）
  - チャット側の案との違い: なし（前の節の順位の付け直し・同点の扱いはブラウザ・計算の今の並べ方のまま）
- テスト: 旧仕様を確かめていた3本（`test_houou_forecast.BuildUnitsTest.test_withdrawn`、`test_houou_csv_import.BuildUnitsCsvTest` の2本）を新しい決定に合わせて書き換えた（最後の取り込みにいない選手・「途中棄権」の選手が前の節から消えること、前の節の降級の帯を数えず最後の取り込みの枠になること、順位変動にある期の行は使わないこと）。直す前のコードでは3本とも落ちることを確かめた（コードを一時的に戻して回し、元に戻した）。全体: Python 3275件 OK（skipped=1）、JS pass 166・fail 0

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 1ca5bad3）: https://github.com/retroeater/mj-logs/tree/main/guide/1ca5bad3

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/1ca5bad3/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/20e7812b.md
