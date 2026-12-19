# CHAT-1219-SNU-20

- 着手日時: 2026-12-19
- 対象issue: なし
- ブランチ: work/1219-snu
- 着手時HEAD: 57c0de6c03

## 指示

【Claude作成】Claude Code 向け指示：SRV-70 の差分（フリー素材の画像3点をやめる）のうち、最強戦の受け持ちの分を見る（調査だけ。何も直さない）

Chat-Ref: CHAT-1219-SNU-20

マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1219-snu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1219-snu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SRV のチャットから、CHAT-1219-SRV-70（作業ブランチ work/1219-srv-img、未マージ）の差分のうち最強戦の受け持ちの分を見て、「入れてよい」か直してほしい点を返すよう頼まれた。チャット側は mj の差分を読めないので、Code が読んで材料を出す。この指示では何も直さない（work/1219-srv-img にも cloudflare のコード・生成物にも手を入れない。ワークフローは動かさない。変わるのはこの指示のログだけ）。

### 決定（平野さん）
- なし（この指示は、伝言への返事の材料を作るだけ。SRV-70 の中身の決定は SRV の系列のもの）

### 前提（チャット側。平野さんの決定ではない）
- SRV の伝言（2026-12-19）による SRV-70 の最強戦の分: `generate_saikyo_pages.py`（`AVATAR_FALLBACK`・`SUB_AVATAR_FALLBACK` を消した、`image_url()` は既定のアイコンを空にした、`build_player_html(player, unplayed, role="", slug="")`、未対局の行の印は span、`saikyo_vs_view` の data-avatar-fallback を外した）、`assets/saikyo.js`（`initialMark()` に名前の引数を足し、avatarFallback を外した）、生成物 saikyo/ 667
- 伝言の「見てほしい点」: 1. 自分の系列の今の作り・未マージのブランチと食い違いや重なりがないか　2. 関数の引数を変えた箇所で、ほかに呼んでいるところが漏れていないか。あわせて「#754 のコードの直し（原寸の写真を 3x で足す）と、同じ `generate_saikyo_pages.py` を触ります。重なりがあれば教えてください」
- CHAT-1219-SNU-19 は cloudflare にマージ済み（a134aa4a6f、再生成のコミット 2bb20d8161）。`build_player_html()` の srcset に原寸を 3x で足し、3x が取れないときの `assets/saikyo.js` の処理も確かめた。SRV-70 のログによると、work/1219-srv-img は 1ed6a6b699（origin/cloudflare）から作られ、今は origin/cloudflare より後ろ。1ed6a6b699 が SNU-19 のマージより前か後かは、チャット側は確かめていない（要確認）
- SNU の系列に未マージの作業ブランチは無い見込み（要確認）。残っている作業は、平野さんの SNS ブック【4】への入力（案2）と、その後の再生成と確かめだけ
- SRV-70 のログ（docs/logs/CHAT-1219-SRV-70.md）の「受け持ちの外のファイルと差分の要点（伝言用）」と、レビューの節を先に読む

## 手順
1. work/1219-srv-img の最強戦の分の差分（`scripts/generate_saikyo_pages.py`・`assets/saikyo.js`・その検査・saikyo/ の生成物の代表の数ページ・最強戦に効く style.css の行・docs/notes/saikyo-page-design.md）を読む。SNU-19 の直し（3x の srcset、docs の節）と同じ関数・行に当たるかを見る。作業ブランチに origin/cloudflare を取り込んだとき（手元の一時の場所で試すだけ。push しない）に衝突が出るか、取り込んだ後も 3x が出るか、最強戦の検査が通るかを確かめる
2. 見てほしい点を確かめる: 引数を変えた `build_player_html()`・`image_url()`・`initialMark()` と、消した定数・data 属性の、ほかの呼び出し元・読み手の漏れ（最強戦の年度ページ・トップ・個人成績・ランキング・対戦成績〈saikyo_vs_view〉・毎朝の写真の検知 `collect_saikyo_images.py`・pro/ など最強戦の部品を使う所）。写真の読み込み失敗の2段の処理（#406。srcset を外して src を読み直す → 代わりの絵）が、代わりの絵が頭の1字になった後も、1x・2x・3x のどれが失敗しても効くか。既定のアイコンを空にしたことで、写真の無い 125 人と SNS ブック【4】で差し替える写真の出方に食い違いが出ないか
3. 返事の材料を報告に書く: 「入れてよい」か「直してほしい点がある」か、直してほしい点（あれば、ファイル・関数・何が起きるか）、SRV がマージの前にすること（origin/cloudflare の取り込み・作り直しの要否など）、確かめられなかった所

## 止まる条件
- work/1219-srv-img が無い、またはすでに cloudflare にマージ済み（その旨を書いて止まる）
- 調べるために work/1219-srv-img・cloudflare のコード・生成物・シート・ワークフローを変える・動かす必要が出た（変えずに、分かった所までを書いて止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（返事の材料〈入れてよいか・直してほしい点・SRV がマージの前にすること〉を報告の先頭に置く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-SNU-20.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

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
