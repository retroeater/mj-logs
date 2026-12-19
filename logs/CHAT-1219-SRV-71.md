# CHAT-1219-SRV-71

- 着手日時: 2026-12-19
- 対象issue: #734
- ブランチ: work/1219-srv-icon（origin/cloudflare から作った）
- 着手時HEAD: 6fe9b078f5（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：タブとホーム画面のアイコンを見直す（ICO に明るい縁、明暗で色が入れ替わる SVG を足す）

Chat-Ref: CHAT-1219-SRV-71

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1219-SRV-69・70 と別のセッションに貼ってよい。作業ブランチは別）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-srv-icon を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
サイトのアイコン（紺 #001e62 の丸に白の「R」）が暗いタブ・暗い壁紙で輪郭が溶ける（地との比 1.19〜1.36、CHAT-1219-SRV-67 の調べ）のを直す。どのブラウザでも丸の輪郭が見えるようにする（#734）。

### 決定（2026-12-19、平野さん）
- CHAT-1219-SRV-67 の判断4 の A と B の両方を行う
  - A: `favicon.ico`（16・32・48px）に、紺の丸の外周に明るい細い縁（1〜2px）を足して描き直す
  - B: SVG のアイコン（`<link rel="icon" type="image/svg+xml">`）を足し、中で `prefers-color-scheme` を見て、暗い配色では地を明るく・字を紺に入れ替える
- 「R」の字は今と同じフォント「Alfa Slab One」（Regular 400）にする。今のアイコンは、平野さんが favicon の生成サイトで、文字 R・字の色 #FFFFFF・地の色 #001E62・地の形 Circle・Alfa Slab One で作ったもの
- 見本（チャットで平野さんが見た図）: 案A は今の丸の外周に淡い青の細い縁（見本では #dbe4f5）。案B は暗いタブで淡い色の丸（見本では #dbe4f5）に紺の「R」。見本の字は近似の書体で、色の値は見本の仮置き

### 前提（チャット側。平野さんの決定ではない）
- Alfa Slab One のライセンス（Google Fonts。SIL Open Font License の見込み〈要確認〉）を確かめ、字の形を SVG のパスに変えて埋め込んでよいことと、表示の要否（OFL なら `/about/` のクレジットに1行足すか）を報告に書く。ライセンスが違えば止まる
- SVG の字は Alfa Slab One の「R」のグリフをパスに変えて使う（フォントのファイルは配信しない）。フォントのファイルを取得できなければ、今の 180px の `apple-touch-icon.png` から輪郭をなぞる形に替えてよい（替えたことと理由を報告に書く）
- 縁と入れ替えの色・縁の太さは、見本の値を出発点に、暗い地（#35363a・黒・iPhone の暗い壁紙 #141418）と明るい地（#ffffff）で丸の輪郭の比が 3:1 以上になる値を Code が選ぶ（docs/notes/design.md のコントラストの基準の「操作に要る境界・図形は 3:1」の段に合わせる）。選んだ値と比を表に書く
- ICO は今の画像の字の形をそのまま残して縁だけ足す（描き直しで字の形を変えない）。ICO の16px で縁が字や丸を潰すときは、16px だけ縁を外すなど Code が決めてよい（理由をログに書く）
- `apple-touch-icon.png`（180×180、紺の正方形の地。iOS が角を丸める）と `apple-touch-icon-precomposed.png` は、地が正方形なので縁は足さない。字の形は今のまま（チャット側の案。直したほうがよい点があれば報告の「判断が必要なこと」に書く）
- SVG の宣言は、生成の共通部品（`scripts/lib/page.py` ほか）と手書きのページに足す。`<link rel="icon">` の今の6種の書き方（相対・ルート相対）はそのまま残し、SVG の行を前に置く（ICO は SVG を使わないブラウザ〈iPhone の Safari のタブなど〉のために残す）。宣言の追加で全ページ（CHAT-1219-SRV-67 の数で 3,821 枚）が作り直しになる
- 見え方の確かめ: タブ・ホーム画面は撮影の道具の外なので、CHAT-1219-SRV-67 と同じ形（絵を明暗の地に置いた模擬）に加え、Chromium の明暗でページを開いてタブのアイコンを撮れるなら撮る。iPhone の実機は平野さんに頼む（確かめてほしいページと操作を報告に書く）

## 手順
1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。`git branch -r --no-merged origin/cloudflare` で、`scripts/lib/page.py` の同じ関数と `favicon.ico` を変えている未マージの work/ が無いかを確かめる。Alfa Slab One のライセンスを確かめる
2. ICO の縁・SVG のアイコンを作り、宣言を足して全ページを再生成する。テストを足して流す（SVG の宣言が全ページにあること、SVG の中の明暗の色の比など。足したテストは、確かめる対象を外すと落ちることを確かめる）
3. 見え方を確かめて表・画像をログに添付し、差分だけのサブエージェントのレビュー（docs/notes/self-review.md）を行い、判断待ちで止まる。HTML の差分が宣言の1行の追加だけであることを確かめて書く

## 止まる条件
- #734 が閉じている、同じ論点の open issue・他セッションの着手中コメントがある
- Alfa Slab One のライセンスが、字をパスに変えて埋め込むことを認めていない
- 未マージの work/ ブランチが `scripts/lib/page.py` の同じ関数か `favicon.ico` を変えている
- 再生成した HTML の差分に、アイコンの宣言の行のほかが入る（毎朝のデータの変化を除く。除いた分は比べる相手を示して書く）
- テストが通らない
- レビューで、決定の外の変更が要る指摘が出た（直さずに報告する）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SRV-71.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 57c0de6c）: https://github.com/retroeater/mj-logs/tree/main/guide/57c0de6c

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/57c0de6c/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/7ab9338f.md
