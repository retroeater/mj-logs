# CHAT-1130-PRP-25

- 着手日時: 2026-11-30
- 対象issue: #641・#644
- ブランチ: work/1130-prp-pre
- 着手時HEAD: 8ef3ae52c

## 指示

【Claude作成】Claude Code 向け指示：鳳凰戦・女流桜花・WRC リーグ・WRC-R の個人成績の名前の面を、最強戦と同じ形（写真はリンクなし、SNS のアイコン）にそろえ、プレビューで止まる
Chat-Ref: CHAT-1130-PRP-25
マージ: 判断待ちで止まる（平野さんがプレビューを見てから、別の指示でマージする。公開の前に入れる変更を同じブランチに重ねてから、まとめて確認する）
貼る時機: CHAT-1130-PRP-23 の完了または判断待ちの後（0章で確かめる。同じブランチを続けて使うため。PRP-23 と同じセッションでも、新しいセッションでもよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1130-prp-pre を続けて使う（公開の前に入れる変更を1つのプレビューでまとめて確かめるため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。取り込みで両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。生成されたページだけの衝突は、取り込んだ後のスクリプトで生成し直して解く。それ以外の衝突は解かずに止まる

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。CHAT-1130-PRP-23 のログの `## 報告` を読み、状態が完了か判断待ちで、PRP-23 の変更が origin/work/1130-prp-pre にあることを確かめる（無ければ何もせず止まる）。PRP-23 のログの状態の末尾に ` / 続き: CHAT-1130-PRP-25` を足して push する。

## 目的
個人成績のページの名前の面（選手の名前と写真が出る部分）の形が、最強戦とほかの4大会で分かれている（CHAT-1130-PRP-21 のレビューの表の S6）。pro/ の公開の後は「写真＝連盟プロの個別ページ、アイコン＝SNS」の役割で全部をそろえたいので、先に4大会を最強戦と同じ形にする。この指示では pro/ へのリンクは足さない（それは公開のブランチ work/1101-prp-pub にある）。

### 決定（2026-11-30、平野さん）
- S6: 鳳凰戦・女流桜花・WRC リーグ・WRC-R の個人成績の名前の面を、最強戦と同じ形にする。写真の X へのリンクを外し、X・note・YouTube の SNS のアイコンを出す
- 公開中の4大会のページの見た目が変わるので、プレビューで止めて、平野さんが見てからマージする
- 進め方: 公開の前に入れられる変更をまずすべて入れてプレビューで確認し、問題が無ければ本番に反映する

### 前提（チャット側。平野さんの決定ではない）
- 今の形（PRP-21 の表の S6 の行。要確認）: 4大会は `assets/league.js` の `renderPlayer()`（cloudflare の 639〜655行目あたり）で写真が `https://x.com/` へのリンク、アイコンなし。最強戦は `assets/saikyo.js` の `snsIcons()`（957行目あたり）・`renderPlayer()`（977行目あたり）で、写真はリンクなし、アイコンは pro/ と同じ `scripts/lib/sns_icons.py` の形
- SNS の ID は、最強戦と同じ読み方（「プロ」シートと SNS ブック〈`sns.fetch_pros()`〉）で4大会の生成（`scripts/generate_houou_pages.py` の `result_files()`、4大会共通）に通す。新しい読み取りの経路・名前の表は作らない（CLAUDE.md「コード規約」）
- アイコンの見た目・並び・読み上げ・在籍者でない人の扱い（ID が無ければアイコンを出さない など）は、最強戦の今の形にそろえる。最強戦の側のファイル（`assets/saikyo.js`・`scripts/generate_saikyo_pages.py`）は変えない。共通の部品に出す必要があるなら、出さずに報告する
- 変えるのは個人成績の名前の面だけ。順位変動・成績・ランキングなど、ほかの面の写真やリンクは変えない
- 公開のブランチ work/1101-prp-pub は同じ `renderPlayer()` に「slug があれば写真を /pro/ へ、無ければ X へ」を足している（PRP-19）。この指示の後、取り込み直しの指示で「slug があれば /pro/ へ、無ければリンクなし＋アイコン」に通し直す。その取り込みが楽になる形（写真のリンクの有無を1か所で決める）にしておく
- 本番（ryoei.pro）へのリクエストは、この指示の全体で20件まで、1分に10件以下（CLAUDE.md）

## 手順
1. 最強戦の今の形（アイコンの HTML・CSS・データの持ち方）を読んで表にし、4大会の名前の面を同じ形にする。検査を足す（X・note・YouTube の ID がある人・一部だけの人・無い人・在籍者でない人。写真にリンクが無いこと。足した検査は修正前のコードで失敗することを確かめる）
2. `regenerate-page.yml` で4大会のページを作業ブランチに作り直す（`check` で止まらないこと）
3. 確かめ: テスト（`python3 -m unittest discover -s scripts/tests`）。生成物の差分を種類ごとに数えた表（見込み: 4大会の個人成績のデータとページ。最強戦・pro/・live/・title/ は 0）。プレビュー（付かなければローカル）で、4大会それぞれの個人成績を1人以上（SNS が3つある人・無い人）と、最強戦の個人成績を並べて、360px と広い幅・ライトとダークで見る。新しい文脈のサブエージェントの差分レビュー（CLAUDE.md「判断・作業の原則」）。上の「決定」を docs/decisions/houou.md に足す（pros.md から参照する）。#644 にコメントする

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる

## 止まる条件
- 0章の確かめで、PRP-23 の変更が作業ブランチに無い
- 生成物の差分が4大会の個人成績のほかに出た（毎朝の生成などで動いた差分として分けられるものは除き、分けたものを書く。PRP-23 の pro/ の差分はそのまま残る）
- 最強戦の個人成績の見た目・データが変わる
- テストが1つでも落ちる、または `regenerate-page.yml` の `check` で止まる理由が出た（一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない）
- 未マージの work/ ブランチ（work/1101-prp-pub を除く）が、変えるファイルの同じ行・関数・節を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
- この指示では `cloudflare` へマージしない

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。プレビューの URL はターミナルにだけ書く。報告に、平野さんがプレビューで見るページと見どころを表で書く
- マージは冒頭の「マージ:」の行のとおり（しない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1130-PRP-25.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 作業中
- ブランチ: work/1130-prp-pre
- ログ: https://github.com/retroeater/mj/blob/work/1130-prp-pre/docs/logs/CHAT-1130-PRP-25.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1130-prp-pre
- 確認用URL: 作業中
- マージ: 未（判断待ち）
- issue: #641・#644
- 判断が必要なこと: 作業中
- 未確認の項目: 作業中
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj d51c75f4）: https://github.com/retroeater/mj-logs/tree/main/guide/d51c75f4

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/d51c75f4/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/0084b298.md
