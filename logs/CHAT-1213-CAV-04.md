# CHAT-1213-CAV-04

- 着手日時: 2026-12-13
- 対象issue: なし（#727・#728 は経緯の参照。どちらも closed）
- ブランチ: work/1213-cav-furuhashi
- 着手時HEAD: 2fd1556a6f

## 指示

【Claude作成】Claude Code 向け指示：/calendar/ の告知動画の見本の選手を古橋崇志に替えた第3版を作って確定し、制作のスクリプトと文書をマージする Chat-Ref: CHAT-1213-CAV-04 マージ: 承認済み（チャットで。下の「止まる条件」をすべて満たすときだけ。告知の期間中だが、変わるのは scripts/promo_video/calendar/ と文書だけで、/calendar/ とそれが読むファイルは変えない） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1213-cav-furuhashi を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
/calendar/ の告知動画（CHAT-1213-CAV-03 で第2版を確定・マージ済み）の見本の選手を、白鳥翔から古橋崇志に替えた第3版を作って平野さんへ送る。平野さんは、2026-12-14 18:00 に予約した X の投稿の動画を、この第3版に差し替える。第3版を確定版として、制作のスクリプトと文書を cloudflare へマージする。
決定（2026-12-13、平野さん）

* 告知動画の見本の選手を古橋崇志にする（CHAT-1213-CAV-02 の「見本の選手は白鳥翔」を置き換える。docs/decisions/page-release.md の「2026-12-13（CHAT-1213-CAV-02）」の節）
* 予約済みの投稿（2026-12-14 18:00）の動画を、古橋崇志の版に差し替える（白鳥翔の版は投稿に使わない）
* 古橋崇志と、検索の途中で候補に並ぶほかの選手の写真・名前・「（所属・入会期）」は、そのまま映してよい
* 構成・秒・テロップ・題は第2版のまま（題の2行目「推しの予定を、自分のカレンダーに」、最後のテロップ「カレンダーに追加して、自動で更新」）。変わるのは選手にかかわる所（入力する名前・候補・写真・シートの見出し）だけ
* 下の止まる条件を満たせば、第3版を平野さんが見る前でも確定として扱い、マージしてよい（見て直したくなったら、別の指示で直す）

前提（チャット側。平野さんの決定ではない）

* チャット側が 2026-12-13 にその時点の origin/cloudflare の実物で確かめたこと: 見本の選手は scripts/promo_video/calendar/capture.mjs の定数 `PLAYER`（'白鳥翔'）と `SLUG`（'sho.shiratori.23'）。README.md の撮り方・止まる条件の行と、docs/notes/page-announcement.md「実例」の表の /calendar/ の行（「カレンダー /calendar/（動画の確定 2026-12-13）」で始まる行）に白鳥翔の名前がある
* チャット側が同じ時に確かめたこと: 古橋崇志の予定のファイルは pro/takashi.furuhashi.21/plans.ics。2026-12-13 以降の予定は1件（2026-12-15 の放送）。2026-12-16 以降に撮ると0件になり、capture.mjs の止まる条件に当たる
* （要確認）入力の途中（「古」「古橋」「古橋崇」）で候補に並ぶ選手と件数、古橋崇志のシートの見出し。撮る前に本番で確かめ、報告に書く
* チャット側の判断: 選手を切り替えられる仕組み（引数・環境変数）は作らず、定数を古橋崇志に置き換える（見本の選手は1人で、白鳥翔の版は投稿に使わないため）
* チャット側の判断: 名前が3字から4字になるので、場面「選手」（13〜19秒）の中の打つ時機は動いてよい。場面の境目の秒（2.5・6・9.5・13・19・23.5・27）は第2版と同じにする
* チャット側の判断: docs/notes/page-announcement.md「実例」の表の /calendar/ の行は、古い記述を消して第3版の内容に置き換える（選手の名前・第3版で確定・「投稿は平野さん（未）」のまま）。規則の行は変えない。投稿の日時・URL・投稿文の実例は、投稿の後の指示で足す

手順

1. 本番の /calendar/ を capture.mjs と同じ条件（iPhone 13 の幅・空の localStorage・UA に mj-internal）で開き、古橋崇志の名前を1字ずつ入れたときの候補（名前と件数）・古橋崇志のシートの見出しと選択肢・plans.ics の撮る日以降の予定の件数を確かめる。古橋崇志が候補に出ない・シートが開かない・予定が0件なら止まる。
2. capture.mjs の見本の選手を古橋崇志に置き換え、コメント・README.md の記述も合わせる。第3版を撮って合成し、合成後の mp4 から題・候補・古橋崇志のシート・最後のテロップのコマを抜いて目で確かめる（写真が白いままでない、古橋崇志の名前が映る、白鳥翔のシートが映らない）。長さ・解像度・音量・場面の境目の秒・撮った日時・候補に並んだ選手を報告に書く。
3. 自己レビュー（docs/notes/self-review.md）を行う。動画の画面・秒を変えない要修正は直して上限内で再レビューし、変えるものと上限超えは止まる。通ったら mp4（calendar-promo-v3.mp4）を SendUserFile で平野さんへ送り、docs/notes/page-announcement.md「実例」の表の /calendar/ の行を置き換え、「マージ:」の行のとおりマージする。動画はリポジトリに入れない。

止まる条件

* 古橋崇志が候補に出ない、古橋崇志のシートが開かない、シートの選択肢が3つでない
* 撮る時点で、古橋崇志の予定（plans.ics の当日以降）が0件（別の選手に替えず、止まって報告する）
* 本番の /calendar/ の形が capture.mjs の止まる条件（見出しと行・placeholder・Mリーグのシート）に当たった
* 場面の境目の秒・題・テロップが第2版から変わる、または選手にかかわる所のほかの画面が第2版から変わる（本番の表示が変わっていたときを含む。変わった点を報告に書いて止まる）
* 長さが型の 15〜30秒から外れる、またはテロップが 2秒未満になる
* cloudflare との差分が scripts/promo_video/calendar/・docs/notes/page-announcement.md・docs/logs/・docs/decisions/ の外に及ぶ（/calendar/ のページ・assets・生成のスクリプトは変えない）
* docs/notes/page-announcement.md「実例」の表に、前提の /calendar/ の行が無い、または別の指示で既に書き換えられている
* 未マージの work/ ブランチが scripts/promo_video/calendar/ の同じ行（見本の選手の定数とその記述）を変えている
* 自己レビューの要修正が、動画の画面・秒を変える直しを求める、または上限を超える
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1213-CAV-04.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 0: このログの「## 指示」欄の末尾は、指示文の最後の行「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」と一致
- 着手前の確認: 同じ Chat-Ref のコミット無し。識別子 CAV は同じ会話の続きで重複ではない。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠け無し。#727・#728 は経緯の参照で issue の操作は無い。続きの指示の本数: CAV-03（完了）を置き換える新しい指示で、前の判断待ちへの回答ではないので数えない
- 作業ブランチ: `git fetch --prune origin` の後、origin/work/1213-cav-furuhashi もローカルも無かったので `git checkout -b work/1213-cav-furuhashi origin/cloudflare`（着手時 HEAD 2fd1556a6f）
- 未マージのブランチ: `git branch -r --no-merged origin/cloudflare` の各ブランチで scripts/promo_video/calendar/・calendar/・assets/calendar.js・assets/calendar.css・scripts/generate_calendar_page.py・docs/notes/page-announcement.md を変えているものは0本
- docs/notes/page-announcement.md「実例」の表に、前提の /calendar/ の行（「カレンダー /calendar/（動画の確定 2026-12-13）」で始まる、CAV-03 で足した行）があり、ほかの指示で書き換えられていなかった
- 手順1（本番の確かめ、2026-12-13 22:3x JST、iPhone 13・空の localStorage・UA に mj-internal）:
  - 見出しと行・placeholder「選手を探す」・Mリーグのシート（見出し「Mリーグ 試合日程」、選択肢3つ）は第2版のときと同じ
  - 1字ずつの候補: 「古」→ 6人（古小路亜美（東京・39期）・古川彩乃（東京・31期）・古川孝次（中部・1期）・古谷知美（東京・25期）・古橋崇志（東京・21期）・古本和宏（東京・29期））、「古橋」「古橋崇」「古橋崇志」→ 古橋崇志（東京・21期）だけ
  - 古橋崇志のシート: 見出し「古橋崇志」、選択肢「カレンダーのアプリ」「Google カレンダー（PCのみ）」「URL をコピー」の3つ、カレンダーのアプリの href は webcal://ryoei.pro/pro/takashi.furuhashi.21/plans.ics
  - 本番の https://ryoei.pro/pro/takashi.furuhashi.21/plans.ics（200）の 2026-12-13 以降の予定は1件: 2026-12-15 12:00【放送】Focus M season13
- 手順2（直し、b27e8bb42e）: capture.mjs の `PLAYER` を「古橋崇志」、`SLUG` を takashi.furuhashi.21 に置き換え、選手名を含むコメントを合わせた。README.md の撮り方（打つ字「古」「橋」「崇」「志」、「古」で6人の候補）・止まる条件・facts の記述を合わせ、構成の行に CAV-04 で替えたことを足した（CAV-02 の当時の「見本の選手は白鳥翔」は経緯として残した）。切り替えの仕組みは作っていない
- 手順2（第3版）: `bash scripts/promo_video/calendar/build.sh <scratchpad>/cal b`。撮影 2026-12-13T13:44:18Z（22:44 JST）。capture.mjs の止まる条件には当たらなかった（facts: groups・options・playerOptions は前提どおり、playerTitle「古橋崇志」、plans 1件〈12/15〉、頭の1字に替わった写真0、favStart null）
  - 出力: 27.0秒・1080×1920・30fps・H.264 High・yuv420p・AAC 48kHz 2ch・2.1MB。ebur128 の Integrated は -15.9 LUFS（第2版と同じ）
  - 場面の境目: groups 0・pick 3.5・options 7・search 10.5・player 16.5・end 21（動画では 2.5・6・9.5・13・19・23.5・27）で第2版と同じ。字幕5つの文言・始まり・長さ（3.5・3.5・3.5・6・4.5秒）と題の2行も第2版と同じ（合成に使った index.html で確かめた）
  - 第2版と ffmpeg の psnr で比べた: 0〜12.2秒は最小 58.3dB（3.9秒の1フレームだけが 60dB 未満で、目に見えない差）、23.5〜27秒は全フレームが同一。違いは 12.2〜23.5秒（入力する名前・候補・写真・シートの見出し）だけで、選手にかかわる所のほかの画面は変わっていない
  - 4字になったので、場面「選手」の中で打ち終わるのは 15.8秒、候補に押す印は 15.9秒から（第2版は打ち終わりが 15.05秒）。場面の境目の 16.5秒には収まった（余裕は 0.1秒。打つ・送る・見せる秒を伸ばすと capture.mjs が止まる）
  - 合成後のコマを抜いて目で見た（0・14.9・15.6・17.0・18.7・20・23.0・26.9秒）: 題「カレンダー」「推しの予定を、自分のカレンダーに」、「古」で6人の候補の写真は白くない、「古橋崇」で古橋崇志だけ、候補の古橋崇志に押す印、19〜23.5秒は古橋崇志のシートと字幕「カレンダーに追加して、自動で更新」、白鳥翔のシートは映らない、締めは ryoei.pro
- 手順3（自己レビュー1回目、新しい文脈のサブエージェント。渡したもの: 目的・決定・前提の判断・撮影で得た事実・`git diff origin/cloudflare...HEAD -- scripts/`・コード規約）: 要修正1件・提案2件

| 指摘 | 扱い |
|---|---|
| `PLAYER` のコメントが「第2版までの古橋崇志から替えた」になっている（一括置換で元の選手名まで置き換わった）（capture.mjs:18） | 直した（1d60b61013、「白鳥翔から替えた」。コメントだけで、動画の画面・秒は変わらない） |
| 場面「選手」の余裕は 0.1秒しかない（打ち終わり 15.8秒・押す印 15.9秒） | 意図どおり（場面の境目の秒は第2版と同じにする前提で収まっている。上の経過に書いた） |
| 古橋崇志の予定は 12/15 の1件だけで、2026-12-16 以降に撮り直すと「予定が0件」で止まる | 意図どおり（前提に書かれたとおり。撮り直すなら 12/15 まで。報告の「未確認の項目」ではなく経過に残す） |

- 自己レビュー2回目（新しい文脈のサブエージェント。渡したもの: `git diff b27e8bb42e HEAD -- scripts/` と一括置換の洗い出しの観点）: 指摘なし（置き換わった各行が今の見本の選手を指すものとして正しく、残る「白鳥」は README.md:4 の当時の事実だけ）
- 手順3: 第3版（calendar-promo-v3.mp4、b27e8bb42e で撮ったもの。後の 1d60b61013 はコメントだけ）を SendUserFile で送った。動画はコミットしない
- 手順3（文書）: docs/notes/page-announcement.md「実例」の /calendar/ の行を第3版の内容に置き換えた（選手の名前・第3版で確定・「投稿は平野さん（未）」のまま。規則の行は変えていない）
- 決定: docs/decisions/page-release.md に「2026-12-13（CHAT-1213-CAV-04）」の節を足し、CAV-02 の「見本の選手は白鳥翔」の行に置き換えの印を付けた
- マージ前の検査: 作業ブランチの c94af02a2a で check-assets.yml を手動実行 → run 49117521709 success
- マージ: 再 fetch で `git merge-base --is-ancestor origin/cloudflare HEAD` が真、差は scripts/promo_video/calendar/ の2ファイル・docs/notes/page-announcement.md・docs/logs/CHAT-1213-CAV-04.md・docs/decisions/page-release.md だけを確かめて `git push origin work/1213-cav-furuhashi:cloudflare` → `2fd1556a6f..c94af02a2a`。/calendar/ のページ・assets・生成のスクリプトは変えていない

## 報告

- 状態: 完了
- ブランチ: work/1213-cav-furuhashi
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1213-CAV-04.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1213-cav-furuhashi
- 確認用URL: なし（変えたのは scripts/promo_video/calendar/ と docs/ だけで、ページは変えていない。動画は SendUserFile で送った calendar-promo-v3.mp4）
- マージ: 済（c94af02a2a）
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj e24df93b）: https://github.com/retroeater/mj-logs/tree/main/guide/e24df93b

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/e24df93b/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f41e2de5.md
