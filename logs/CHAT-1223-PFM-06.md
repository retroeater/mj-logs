# CHAT-1223-PFM-06

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm
- 着手時HEAD: 7a5f74f20d

## 指示

【Claude作成】Claude Code 向け指示：連盟プロの一覧と選手のページの間で、選手の写真がつながって動く形を試作する（案16、プレビューで止まる）

Chat-Ref: CHAT-1223-PFM-06

マージ: 判断待ちで止まる（平野さんが iPhone でプレビューの動きを見て決める）

貼る時機: いつでも（CHAT-1223-PFM-05 はマージ済み）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
/pro/ の一覧で選手の行を押したとき、押した選手の写真がそのまま選手のページの写真へ動き、「戻る」では逆に動く形を試作する。どの選手を開いたかを目で追えるようにするのが狙いで、読み込みを速くするものではない。

### 決定（2026-12-23、平野さん）
- 案16（ページ移動の動き、#798）は「C 写真がつながる」にする。見本で「A 今のまま」「B フェード」と比べて選んだ
- CHAT-1223-PFM-04 で「未確認の項目」に残した iPhone での先読みは、title/ で「佐」と打って確かめ、OK

### 前提（チャット側。平野さんの決定ではない）
- 範囲はチャット側の提案: まず /pro/ の一覧と `/pro/<slug>/` の間だけで試作し、平野さんがプレビューで見てから、本番に入れるか・ほかの一覧へ広げるかを決める。平野さんには見本を出したときに伝えてある
- 見本の動き: 押した行の丸い写真が、次のページの大きい写真の位置と大きさへ 0.28秒（ease-out）で動く。残りの画面は同じ時間で入れ替わる（薄くなって切り替わる）
- 使う仕組みの案: 別ページへの View Transitions（`@view-transition { navigation: auto }` と `view-transition-name`）。Chrome 126・iOS の Safari 18.2 から使え、Firefox は未対応。`pagereveal` の対応はこれより新しい版から（Safari 26.2・Firefox 147。Chrome の開発者向けの文書による）。使えないブラウザでは今のまま切り替わればよい
- 動きの方針は「意味のある動きだけ、短く。`prefers-reduced-motion` で止める」（docs/notes/design.md、docs/decisions/site-review.md の D5）
- 実物で見た今の形: 一覧の行は `a.mj-pro-row-link` の中の `.mj-houou-suggest-photo`（40px、80x80 と 200x200 の srcset）、選手のページは `.mj-pro-face .mj-pro-photo`（72px、200x200）。写真の無い選手はどちらも `.is-initial`（頭の1字）。選手のページは 1,097枚。CSP は `style-src-elem 'self'` で、HTML の中の `<style>` は効かない
- 書き方の案: `style.css` に `@view-transition` を書くと全ページが対象になるので避ける。`navbar.js` は `<body>` の直後に同期で動くので、/pro/ の下でだけ規則を足せれば、1,097枚の HTML を変えずに済む（この方法で最初の描画に間に合うかは（要確認））。できなければ /pro/ だけが読む小さい CSS を足す形にし、その場合は HTML が全部変わることと枚数を報告に書く

## 手順
1. 作る:
   - 行（写真・名前）を押したときだけ、その行の写真に名前（`view-transition-name`）を付け、選手のページの写真とつなぐ。1,097行に始めから名前を付けない
   - 「戻る」（ブラウザの戻る・iPhone の端からの操作・パンくずの「連盟プロ」）でも、一覧のその行の写真が画面の中にあればつなぐ。画面の外・絞り込みで消えている・写真が見つからないときは、動きを付けずに今のまま切り替える
   - 一覧と選手のページの間のほかの移動（選手のページのチップから絞り込みへ、選手から別のページへ など）は、今のまま動きを付けない
   - `prefers-reduced-motion: reduce` では動きを付けない
2. 確かめる（手元の Chromium。390px と 1280px。できれば WebKit でも。できなければ「未確認の項目」に書く）:
   - 押す・戻るの両方で、途中のコマの画像を、開始・中ほど・終わりの3枚ずつ撮る。写真あり・写真なし（頭の1字）・一覧を下まで送った位置・絞り込んだ後の4通り
   - 次のページの写真がまだ読めていないとき（写真の応答を 1秒遅らせる）に、写真が消えたり、灰色の丸が飛んだりしないか。崩れるときは、一覧で読み済みの写真を先に見せるなどで直す
   - 遅い回線（PFM-05 の測定と同じ条件）で、押してから選手のページの最初の表示（FCP）までと LCP を、直す前と後で5回ずつ測る
   - 戻ったときの一覧の位置・検索の語・絞り込み・bfcache（`pageshow` の `persisted`）が、直す前と同じこと。新しいタブで開く操作（長押し・Ctrl＋クリック）に影響が無いこと。コンソールのエラーが出ないこと
   - テストを足して全件を流し、自己レビューを受け、作業ブランチで check-assets を手動実行する
3. 止まる・記録する:
   - 画像を `docs/logs/CHAT-1223-PFM-06/` に置いて push し、プレビューのビルドが success になったことを確かめる。プレビューの URL はログ・issue に書かず、ターミナルへの最終報告にだけ書く
   - #798 の表の案16 を「採用（C。/pro/ で試作中）」に直し、結果をコメントする（閉じない）

## 止まる条件
- /pro/ の下のほかに、動きや表示が変わるページが出る
- 押してから選手のページの最初の表示までが、直す前より中央値で 100ms を超えて遅い、または戻ったときの bfcache が効かなくなる（その形をやめ、測定値と別の案を報告に書いて止まる）
- 未マージの work/ ブランチが `assets/pro.js`・`navbar.js`・`scripts/generate_pro_pages.py`・`style.css` の同じ行・関数・規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。対象が複数なら重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる、#277）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 新しい依存（ライブラリ・外部のドメイン）や、CSP の許可の追加が要る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、本番に入れるかと、平野さんが iPhone で試す手順（開くページ・押す所・見る所）を書く
- 決定を docs/decisions の分野のファイルに足す
- cloudflare へはマージしない
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-06.md?v=<SHA>。プレビューの URL の書き方は同じ節のとおり）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
