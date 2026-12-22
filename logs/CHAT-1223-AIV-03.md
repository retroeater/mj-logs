# CHAT-1223-AIV-03

- 着手日時: 2026-12-23
- 対象issue: #227（クローズ）、#226・#230・#734（本文の直し）
- ブランチ: work/1223-aiv
- 着手時HEAD: a7cec7c6dc

## 指示

【Claude作成】Claude Code 向け指示：選手の構造化データに職業と獲得タイトルを足し、AIO の改善案の残りの回答を記録して #227 を閉じる

Chat-Ref: CHAT-1223-AIV-03

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aiv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aiv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-aiv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
AIO の改善案20個（docs/decisions/aio.md「2026-12-23（CHAT-1223-AIV-01、AIO の改善案20個への回答）」）の19を入れ、その後に出た回答を記録する。

### 決定（2026-12-23、平野さん）
- 案19: 選手の構造化データに職業や受賞歴を足す（採用）
- 案14（昇降級予測の最新値を HTML に入れる）は検討のまま。案16（note や X からのリンク）は却下。案18（選手ページの英語版、#226）は保留
- 案20（`llms.txt` の自動生成）は却下し、#227 を閉じる。docs/decisions/site-review.md の D10（CHAT-1209-SRV-02 の節）のうち「`llms.txt` を生成に替える」を取り消す（CLAUDE.md「構成」を書き直す部分は変えない）

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断:
  - 直すのは `scripts/generate_pro_pages.py` の `person_json_ld()` だけ（在籍者の個別ページ。2026-12-23 の生成物では 1,097ページ）。未公開の `r/`（`generate_ryoei_pages.py`）は変えない
  - 職業は `"jobTitle": "プロ雀士"` を全員に入れる
  - 受賞歴は `"award"` に、優勝した期を文字の配列で入れる（例「第42期鳳凰戦 優勝」）。値と並びは画面の「獲得タイトル」の面と同じ `title_wins()` から取り、件数を切らずに全部入れる。優勝の無い人には `award` を付けない（該当は、AIV-02 の確かめで優勝のある人が 119人）
  - ページに見えていない事実（年・生年月日・性別・出身地など）は足さない
- 案1（「このサイトについて」の公開）は、番号の書き方から保留と読んだもの。案6（AI クローラーへの 403、#554）は別の系列で扱っている。どちらもこの指示では決定として記録しない
- #227 を参照している所: #226 の本文の「`llms-en.txt`（#227）」、#230 の本文の手順5「#227・#239 の前後で比較」、#734 の本文の一覧「`llms.txt` を生成に替える（#227）」、docs/decisions/site-review.md の D10 と同じ節のチャット側の仮置きの順（`llms.txt` の生成）、docs/decisions/houou.md、docs/notes/search-for-agents.md
- 「止めるもの」には当たらない見込み（画面の見た目・公開・費用・データの削除・ガイド文の規則は変えない）

## 手順
1. 検査を先に書き、直す前のコードで落ちることを示す: 優勝のある人・決勝だけの人・決勝に出ていない人の3通りで、`jobTitle` と `award` の有無と値、画面の「獲得タイトル」の行との一致、JSON として読めることを確かめる。続けて `person_json_ld()` を直し、pro/ を作り直して作業ブランチに入れる。docs/notes/pro-pages.md の構造化データの行を直す
2. 決定を docs/decisions/aio.md に記録し（案19 は pros.md にも）、site-review.md の D10 に一部置き換えの印を付ける。AIV-01 の節の「検討」などの行は書き換えず、新しい節に書く
3. マージの後、本番の個別ページを優勝のある人・無い人で1件ずつ、未使用のクエリを付けて読み、構造化データを確かめる。その後 #227 に着手中のコメント → 決定と理由（手書きのままにする。正確な件数を載せない 2026-12-08 の決定で、ずれの大半は無くなった）のコメントを書いて閉じる。#226 の要件8から `llms-en.txt` を外し、#230 の手順5と #734 の一覧の行を今の決定に合わせて直す

## 止まる条件
- 前提の関数・要素が実物に無い
- #227 に他セッションの着手中コメントがある、または閉じると残る作業がほかに見つかった（起票が要るか報告する）
- `jobTitle` の入ったページの数が在籍者の数と違う、または `award` の人数が画面の「獲得タイトル」の面のある人のうち優勝のある人の数と違う
- 差分が次のほかに出る: 構造化データの行、テスト、docs、sitemap の lastmod、日付の変化とシートの変化で説明できる生成物の行
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが `person_json_ld()`・`title_wins()` の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（氏名と優勝の有無を結びつけた一覧は書かず、人数だけにする）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-AIV-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e8a13770）: https://github.com/retroeater/mj-logs/tree/main/guide/e8a13770

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e8a13770/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e8a13770.md
