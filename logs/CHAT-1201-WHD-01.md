# CHAT-1201-WHD-01

- 着手日時: 2026-12-01（UTC）
- 対象issue: #545
- ブランチ: work/1201-whd
- 着手時HEAD: 436b4d0（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：帰り道の新しい回チェックを切り出し、毎朝の運行（run-daily）に1ジョブとして足す Chat-Ref: CHAT-1201-WHD-01 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たさないときは止まる） 貼る時機: CHAT-1201-WHN-04 の完了または判断待ちの後（手順2の見込みに、その取り込みの結果を使う） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1201-whd の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1201-whd を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1201-whd origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確かめ、一致しなければ作業せず報告する。続けて CHAT-1201-WHN-04 のログの `## 報告` を読み、状態が完了または判断待ちでなければ何もせず止まる。

目的
帰り道の新しい回の知らせ（常設 issue #545）は、今は週次の再生成（run-weekly → fetch-youtube.yml → regenerate-page.yml の `all`）の最後でだけ出る。知らせまで最長1週間かかるので、知らせを出す部分だけを切り出して毎朝の運行で回す。Actions の使用量（#298）の増加は1日1分以内に抑える。
決定（2026-12-01、平野さん）

* 新しい回チェックを毎日にする。重い処理（YouTube の情報の取得・全ページの再生成）は毎日にせず、チェックだけを切り出して毎朝の運行（run-daily）に1ジョブ足す形を採る（2026-11-30 の「1日1分以内なら日次にする」による）
* マージは条件付きで承認（条件は下の「止まる条件」。1つでも満たさなければ止まる）

前提（チャット側。平野さんの決定ではない）

* 今の仕組み（docs/notes/video-wayhome.md「新しい回を追加する手順」で読んだもの）: `regenerate-page.yml` の「帰り道の取り込みを調べる」（`scripts/check_wayhome.py`）が、/live の層1 `data/live_channel_raw.jsonl` の題名と帰り道タブを突き合わせ、#545 にコメントする。前回の状態はコメントの末尾の `<!-- wayhome-state: … -->`、知らせは前回と変わったときだけ。知らせの種類は「新しい回」（成功）・「シートにあって YouTube の情報が無い回」（失敗）・「YouTube で見られなくなった回」（成功）の3つ（要確認。実物で確かめ、食い違えば止まる）
* 層1は毎朝の運行の `live`（update-live-channel）で更新されるので、毎朝の新しいジョブは `live` の後に `needs` で置き、`!cancelled()` で動かす案（チャット側の案。実物の並びに合わせて変えてよい）
* 毎日回すのは「新しい回」の知らせだけにする案。残り2種類は YouTube の情報（`data/youtube_meta.json`）に依るので、毎日回すと「シートに貼った後、次の週次まで毎朝失敗する」ことになる。この2種類は今までどおり週次の再生成に残す（チャット側の案）。前回の状態の注記を週次と毎朝で共有するときに、知らせの重複・取りこぼしが起きないことを確かめる。今の作りのままではできない場合は、作らずに案を並べて止まる
* 新しいジョブは YouTube の情報の取得・Pillow・再生成・コミットをしない。要るのはチェックアウト・Python・帰り道タブの読み取り（Secret `SHEETS_READER_SA_KEY`）・issue への書き込み（`issues: write`）だけの見込み（要確認）
* 呼ばれ方（チャット側が docs/notes/github-actions.md で読んだもの。`git grep` で洗い直してログに表で書く）: run-daily.yml は毎日 04:00 JST に Worker `mj-scheduler` から（入力 `scheduled`）と手動（書かない道筋）。手動実行の run-daily では、新しいジョブも書かない道筋（issue に書かず、書くはずの本文を実行サマリに出す）にする。Secret と権限は docs/notes/github-actions.md の呼び出しの表の手順（上の段の `secrets:`・`permissions` まで足す）に従う
* 使用量: 請求はジョブごとに分単位へ切り上げなので、ジョブの所要時間が60秒以内なら1日1分（月に約30分）の見込み。#298 の数え方と食い違えば、実物の数え方で書く
* 差分に入れてよいファイル: 新しいワークフロー（またはジョブ）、run-daily.yml、regenerate-page.yml（週次の知らせを3種類から2種類へ減らす分）、`scripts/check_wayhome.py`・そのテスト、docs/notes/github-actions.md・docs/notes/video-wayhome.md、docs/decisions/（wayhome.md・automation.md など分野のファイル）、docs/logs/。運行表（mj-logs の actions/index.html）は同期で起こし直されるので触らない（要確認）

手順

1. #545 と、論点の open issue（「帰り道」「check_wayhome」「#545」「run-daily」で検索。クローズ済みも見る）を確かめ、同じ論点で着手中のものがあれば止まる。上の「前提」の今の仕組み・呼ばれ方を実物（ワークフロー・`check_wayhome.py` の関数名と行番号）で確かめ、表でログに書く。食い違えば止まる
2. 「前提」の案で作る。テストは既存の置き場所に足し（毎日の知らせが「新しい回」だけであること、週次が残り2種類を出すこと、状態の注記を共有して重複・取りこぼしが無いことを含める）、全部通す。新しいジョブを作業ブランチで書かない道筋で手動実行し、ジョブの所要時間（開始〜終了の秒）・書くはずの本文・判定をログに書く。同じ手動実行をもう1回行い、2回の秒を両方書く。見込みは、CHAT-1201-WHN-04 で bD_I1lc9uZE が取り込まれていれば「新しい回なし（書かない）」、取り込まれていなければ「bD_I1lc9uZE の1件（前回の知らせと同じなので書かない）」
3. 止まる条件に当たらなければ cloudflare へマージする。docs/notes/github-actions.md（run-daily の並び・新しいジョブの項）・docs/notes/video-wayhome.md（「新しい回を追加する手順」の 1. の「週次の再生成が知らせる」を毎朝に）・docs/decisions/ を直す。今の内容を読んでから直し、同じ趣旨の記述は置き換え・拡張してよい（処理を報告に書く）。矛盾してどちらが正か判断が要るときは止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。
止まる条件

* 前提（今の仕組み・呼ばれ方・知らせの3種類）が実物と食い違う、または同じ論点の issue・他セッションの着手中コメントがある
* 前回の状態の注記を週次と毎朝で共有すると、知らせの重複・取りこぼしが起きる（作らずに案を並べて止まる）
* テストが1件でも通らない
* 手動実行2回のどちらかで、新しいジョブの所要時間が60秒を超えた（ジョブの手順ごとの秒を書いて止まる。マージしない）
* 書かない道筋の手動実行で、issue への書き込み・コミット・push のどれかが起きた、または書くはずの本文が手順2の見込みと違う
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない
* 未マージの work/ ブランチ（`git branch -r --no-merged origin/cloudflare` の一覧で確かめる）が run-daily.yml・regenerate-page.yml・`scripts/check_wayhome.py` の同じジョブ・同じ関数を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）。docs の衝突で、両方の変更が両立するもの（追記どうし・隣り合う行）は両方を残して解いてよい（解いた後の該当箇所をログに引用する）。それ以外の衝突は解かずに止まる
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。翌朝（マージ後の最初の run-daily）の新しいジョブの結果は確かめなくてよい（チャット側が mj-logs の actions/status.md で見る）。報告に、新しいジョブの名前・run-daily でのジョブ名・手動実行2回の秒・使用量の見込み（1日あたり・月あたりの分）を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1201-WHD-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中
- ブランチ: work/1201-whd
- ログ: https://github.com/retroeater/mj/blob/work/1201-whd/docs/logs/CHAT-1201-WHD-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1201-whd
- 確認用URL:
- マージ:
- issue: #545
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 436b4d0d）: https://github.com/retroeater/mj-logs/tree/main/guide/436b4d0d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/436b4d0d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/3f9ebd3e.md
