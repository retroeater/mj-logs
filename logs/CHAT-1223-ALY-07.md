# CHAT-1223-ALY-07

- 着手日時: 2026-12-24
- 対象issue: #186
- ブランチ: work/1223-aly-doc
- 着手時HEAD: be81660aee

## 指示

【Claude作成】Claude Code 向け指示：順位変動の「PO」のボタンの読み上げ名を直し、実機確認の手順書を今のページに合わせる（案10）
Chat-Ref: CHAT-1223-ALY-07
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-aly-doc を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-aly-doc の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-aly-doc を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1223-ALY-06 で残した「PO」のボタンの名前を直し、見える字と読み上げを合わせる。`docs/notes/a11y-manual-check.md` は、もう無いページの手順が残っていて使えないので、今のページで使える形にする。
決定（2026-12-23、平野さん）

* 案10（実機確認の手順書を今のページに合わせる）を採用する（docs/decisions/site-review.md「2026-12-23（CHAT-1223-ALY-01、…）」で後の指示に回したもの）
* iPhone で頼んだ確認4つは OK（平野さんの申告。ここからは検証できない）: 成績詳細の X のアイコンは少し外側を押してもポストが開く／鳳凰戦の個人成績の▲が VoiceOver で「マイナス」と読まれる／個人成績の検索欄に1文字打つと候補の人数が読まれる／連盟プロの「所属」で並べ替わる

前提（チャット側。平野さんの決定ではない）

* 「PO」のボタンを直すことは平野さんに伝えただけ（見た目は変わらない）。名前は「PO（プレーオフ）の終わりへ」を案とする。見える字「PO」が名前に含まれればよく、よりよい言い方があれば選んで理由をログに書く
* 直した後は、自動検査（`scripts/check_a11y.mjs`）の除き方から、「PO」だけのための例外を外す（axe が塗り用の同じ字を足して数える誤検知は残るので、節のボタンの除き方そのものは要る）
* #186（NVDA での通し確認）は保留のまま。この指示では再開しない。手順書を直すだけで、確認を平野さんに頼むものではない
* 手順書は平野さんが Windows で使う。前提は Windows 11 と NVDA

手順

1. 「PO」のボタンの名前を直す。圧縮した JS を作り直し、検査の除き方とテストを合わせる。`scripts/check_a11y.mjs` を全ページで流し、違反0件を確かめる
2. `docs/notes/a11y-manual-check.md` を今のページに合わせて書き直す
   * 無くなったページの節（jpml_pros・video_wayhome・houou_leagues など）は消し、同じことを確かめられる今のページに置き換える。各項目に開くページの URL と「正しいときに聞こえる・見える形」を書く
   * #186 の本文とコメントに集約された確認項目（#347、タイトル戦の検索欄など）のうち、今も当てはまるものを入れる。当てはまらなくなったものは、理由を添えてログに書く
   * 機械で毎週確かめているもの（自動検査の対象）は外し、人にしか確かめられないもの（読み上げの順と自然さ、キーボードでの操作の流れ）に絞る。最初に見る3ページと、それぞれの目安の時間を先頭に置く
   * 上の iPhone の確認4つの結果を「確かめ済み」として書く
3. #186 に、手順書を今のページに合わせたことと、上の4つの確認の結果を1件コメントする（本文・状態・ラベルは変えない。本文の古いページ名は、コメントの中で「手順書を見る」と案内する）

止まる条件

* 画面の見た目が変わる
* 差分が、`assets/league_race.js` と圧縮版、`scripts/check_a11y.mjs` とテスト、docs の外に出る（JS の変更でページの中の参照が機械的に変わる分は許す。種類と件数をログに書く）
* 自動検査で新しい違反が出る（ページ・規則・要素を報告に書く）
* 手順書の直しに、ガイド文の規則を変える・足すことが要る（手順と確認項目の置き換えは当たらない）
* #186 に他セッションの着手中コメントがある（手順3だけ外して進め、報告に書く）
* 未マージの work/ ブランチが、節のボタンを作る箇所か手順書を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く、#277）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* 上の「決定」を docs/decisions/site-review.md に記録する。「前提」の内容は決定と分けて書く
* 本番の反映が15分で確かめられなければ、「未確認の項目」に書いて進む
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-ALY-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a0e053f9）: https://github.com/retroeater/mj-logs/tree/main/guide/a0e053f9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a0e053f9/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a0e053f9.md
