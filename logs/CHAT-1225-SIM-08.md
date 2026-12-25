# CHAT-1225-SIM-08

- 着手日時: 2026-12-25（JST）
- 対象issue: #601
- ブランチ: work/1225-sim
- 着手時HEAD: 8917e54358

## 指示

【Claude作成】Claude Code 向け指示：認証情報の台帳に、画面で確かめた結果と棚卸しの日・見る項目を書き足し、古い説明を1か所直す
Chat-Ref: CHAT-1225-SIM-08
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-sim の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-sim を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
認証情報の台帳（docs/notes/credentials.md）を今の状態に合わせ、2027-01-11 の初回の棚卸しで見ることを決まった形にしておく。
決定（平野さん）

* 2026-12-23: 認証情報の棚卸しは、2027-01-11 から四半期ごと（1・4・7・10月の11日）に行う
* 2026-12-23: 棚卸しで、鍵ごとの「最後に使われた日」も見る（docs/decisions/cloudflare.md の案23、#601 の 2026-12-23 のコメント）
* 2026-12-25: 台帳の「確認中」2件は、どちらも平野さんが画面で削除した

前提（チャット側。平野さんの決定ではない）

* 「確認中」2件の根拠は、平野さんの画面の写真（チャット側が 2026-12-23 と 2026-12-25 に見た）。削除の前: Codespace は0件、登録は3つ（台帳に挙がっている4つのうち、YouTube のキーは無かった）、classic のトークンは1つで期限なし。2026-12-25 には、どちらの一覧も空だった。セッションからは検証できないので、台帳では申告値として扱う
* 台帳に見る項目を足すのは、平野さんが採用済みの項目を台帳に書くことで、チャット側・Code の運用の規則は変えない（チャット側の判断）
* docs/notes/cloud-sessions.md「作業ログ」のガイド文書の説明（写す範囲・定数の名前・末尾のリンク）は、CHAT-1223-SIM-05 で未マージのブランチとの重なりのため外した残り。その後、そのブランチは cloudflare に入っている

手順

1. 台帳の「確認中」2件を、削除済みとして今の一覧から外す（過去の事実は、必要な分だけ短く残してよい）。「確認中」の印を使う所が無くなるなら、印の説明も直す。棚卸しの日（四半期ごとの11日）を書く。
2. 台帳の「四半期の棚卸しで見ること」に、「最後に使われた日」を見る項目と、見た結果の扱い（使っていないはずの鍵が最近使われていれば失効、長く使われていなければ削除を検討）を足す。画面に出ないサービスは「出ない」と書く、とする。
3. docs/notes/cloud-sessions.md「作業ログ」の古い説明を、今の `scripts/sync_guides.py` に合わせて直す。#601 に、棚卸しの日・足した項目・「確認中」が済んだことをコメントする。#601 は閉じない。

止まる条件

* 前提が食い違う、#601 に他セッションの着手中コメントがある
* 差分が、docs（docs/decisions を含む）と、台帳の書き方に合わせるための照合のテストの直しのほかに出る
* 未マージの work/ ブランチが、直す文書の同じ行・節を変えていて、試しに合わせると（`git merge-tree`）衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。重なる対象だけ外して進め〈外したものと理由を報告に書く〉、全部が重なるときだけ止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。ログは公開の mj-logs に写るので、台帳の中身（鍵の名前・権限・期限の一覧）はログに書かず、件数だけを書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-SIM-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミット0件、`work/1225-sim` は無し。雛形の行の欠けは無し。#601 は open で、他セッションの着手中コメントで続いているものは無し。着手中コメントを付けた
- 前提の確かめ: SIM-05 で重なりのため外した `work/1223-aut-wait` は cloudflare に入っている。案23の決定は docs/decisions/cloudflare.md、#601 の 2026-12-23 のコメントにある。食い違いなし
- 未マージの `work/` との重なり: 直した文書を変えているものは無し（`git merge-tree` は不要だった）
- 台帳（docs/notes/credentials.md）
  - 「確認中」2件を今の一覧から外し、削除済みとして1行だけ残した（申告値。ここからは検証できない）。使う所が無くなった「確認中」の印の説明も消した
  - 棚卸しの日（1・4・7・10月の11日、初回 2027-01-11）と、「最後に使われた日」を見る項目と結果の扱いを足した。画面に出ないサービスは「出ない」と書く
  - 「未確認」の件数は変わらず20件（うち画面で埋まるもの17件）。「確認中」は0件になった
- docs/notes/cloud-sessions.md「作業ログ」: 写す範囲・定数の名前・末尾のリンクを今の `scripts/sync_guides.py` に合わせた
- 照合のテストは「確認中」を見ていないので、直していない
- 決定3件を docs/decisions/security.md に足した
- 自己レビューは、docs だけの変更なので対象外
- 検査: Python 4641件・JS 719件が通った。check-assets は run 51767814524（success、96dec27062）
- マージ: `8917e54358..96dec27062` を cloudflare へ push した。差分は docs だけ
- #601: 棚卸しの日・足した項目・「確認中」が済んだことをコメントした。閉じていない

## 報告

- 状態: 完了
- ブランチ: work/1225-sim
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-SIM-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1225-sim
- 確認用URL: なし
- マージ: 済（96dec27062。範囲 `8917e54358..96dec27062`）
- issue: #601（コメントした。開いたまま）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ed118d6a）: https://github.com/retroeater/mj-logs/tree/main/guide/ed118d6a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ed118d6a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/4ca6686a.md
