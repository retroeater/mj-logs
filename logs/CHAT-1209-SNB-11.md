# CHAT-1209-SNB-11

- 着手日時: 2026-12-09
- 対象issue: #724
- ブランチ: work/1209-snb
- 着手時HEAD: a01e48e502（origin/cloudflare から作成）

## 指示

【Claude作成】Claude Code 向け指示：SNB のチャットの振り返りの申送り（決定の記録・規則2行・#724 を閉じる）
Chat-Ref: CHAT-1209-SNB-11
マージ: ドキュメントのみなので cloudflare へ入れてよい（規則を2行足す・直す。(イ) は平野さんの決定、(ア) はチャット側の案で平野さんは申送りに入れることを見ている）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-snb の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1209-snb を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
SNB のチャット（2026-12-08〜09、CHAT-1208-SNB-01〜10。SNS ブックの空欄の調べものと X の表示の決まり、#724）の振り返りとレビューの申送り。決定と約束を docs/decisions に記録し、チャット側の規則を2行足す・直し、#724 を閉じる。変更は docs のみ（docs/decisions/・docs/notes/・docs/logs/）と issue #724。

### 決定（2026-12-09、平野さん）
- 振り返り（チャット側）とレビュー（同じチャットの Fable 5.2 による読み直し）を受けて「申送り」を指示した（中身と層はチャット側の案）
- #724 を閉じる。未照合の候補（約190行）の見直しは、必要になったら新しい issue で扱う。レビューで出た書き方の提案（#724 のコメント 7512327046・7513937152 ほか）は見送る
- チャット側が直接起動してよいワークフローに、読むだけの実行（dry-run・check。本番に書き込まないもの）を足す。本番に書き込む実行は今までどおり（既にある2つを除き、平野さんか Code）。起動したら実行の記録のリンクを返信に貼る
- 越後良太さんは RMU の現役プロ。「連盟プロ以外」シートの所属団体を平野さんが RMU に直した（2026-12-09。dry-run の run 48225102998 で、入力済みの X で「-」の対象に当たる人が0になったことをチャット側が確かめた）
- 2026-12-09 04:00 JST 起動の毎朝の運行（run 48136908545）で、X の空欄368件に「-」が入り、帰り道の検知は0件だった（チャット側がジョブのログで確かめた）

### 前提（チャット側。平野さんの決定ではない）
- 記録先は docs/decisions/operations.md（直近の TOP・UHB の振り返りの申送りの節と同じ形。「うまくいかなかったこと」には「チャット側の振り返り。平野さんが1件ずつ承認したものではない」と付ける）
- うまくいかなかったこと（記録する中身。名前は書かない）:
  - (i) 区分1（連盟プロ 1,051人）に $42.24 を使い、照合済みは 5 行だった。試しの20人で区分1の当たりは0件だったが、チャット側は「1月に回す（推奨）／今月に上限を上げて回す」の2択で伺い、試しの当たりの数を質問に書かず、「少数で試す」「回さない」を選択肢に入れなかった。クレジットの失効の補足が今月を選ぶ方向に働いた
  - (ii) X を表示する対象の決まり（他団体プロ・最強戦・Mつく・一般）が SNB-05〜08 で1問ずつ決まり、指示が10本になった。決めることが多い題材で、指示文の前に grill で詰める提案をしなかった
  - (iii) 数の見込みを確かめずに条件・説明に書いた: 「入力済みの X で対象に当たる人は0人」（本番のページの名前で照らし、司会・実況・解説が混ざった。実際は6人）、SNB-08 のマージの条件3（Mつくだけの人の X が空欄だという思い込み。合わずに SNB-09・10 の2本が増えた）。chat-side-operations.md「指示文を書くときの注意」の数の閾値の規則があるのに守れなかった
  - (iv) 平野さんの手作業の説明の不足（候補タブの「見つからない」の行の扱い、モデルごとに行が2つあること）と、数の誤り（「4人分」は4件・3人分）
  - (v) 区分の結果を事実として案内した（越後さんを「決まりの上では X を出さない人」と書いた。実際はシートの所属団体が古かった）
  - (vi) チャット側が 2026-12-09 に `update-sns-book.yml` の dry-run を2回、直接起動した（run 48224558655・48225102998）。docs/notes/chat-routines.md「ワークフローを直接動かすとき」の「直接動かしてよいのは2つだけ」に反していた（その節を読まずに起動し、平野さんに「規則がまだ無い」と伝えたのも誤り）。上の決定で、読むだけの実行は許す形に変わる
  - (vii) 確かめる前に断定した: 「決定は記録済み（21か所）」（行の数で、節の中身を見ていなかった。後で SNB-01〜10 の10節を確かめた）、「上限超過でも毎朝の D に影響しない」（後でコードと当日の run で確かめた）
- 次に SNB を継ぐ系列（または費用のかかる一括の実行を扱うチャット）の振り返りで確かめる約束: (a) 費用のかかる実行の可否の質問に、その母集団の試しの当たりの数を書いたか (b) 数を使う条件・説明を書く前に、その数を実物（Code の報告・シートを読む実行）で確かめたか (c) チャット側が起動したワークフローが読むだけの実行で、リンクを返信に貼ったか
- 足す・直す規則（文面は案。追記先の今の内容に合わせて直してよい）:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| (ア) 費用のかかる一括の実行（Claude API など）の可否を平野さんに伺う質問には、対象の母集団ごとの試しの当たりの数と割合を書き、選択肢に「少数で試す」か「回さない」を入れる | ガイド文（docs/notes/chat-routines.md「指示の種類ごとの確かめ」に1行。費用のかかる一括の実行の指示の行として） | 失敗はチャット側の質問の出し方で起きた。計算的センサー（dry-run の出力に既存の候補の確度の内訳を出す）は、質問に書くかどうかを確かめられず、種別 G の実行は終わっている。受け手側（Code）の着手前の確認では、質問の時点に間に合わない |
| (イ) チャット側が直接動かしてよいワークフローに、読むだけの実行（dry-run・check の入力で、本番のシート・カレンダー・リポジトリに書き込まないもの。cloudflare の ref）を足す。起動の前にそのワークフローの入力で書き込まないことを確かめ、動かしたら実行の URL と結果を返信に書く | ガイド文（docs/notes/chat-routines.md「ワークフローを直接動かすとき」の既存の行を置き換え・拡張） | 平野さんの決定（2026-12-09）。既存の規則「次の2つだけ」と食い違うので、置き換えないと規則どうしが矛盾する。計算的センサー（起動した主体の検査）は、チャット側と平野さんが同じ権限で起動するので見分けられない |

- docs/notes/chat-routines.md は上限のある4文書ではない（要確認。上限があれば残りを測って報告に書く）

## 手順
1. 同じ論点の open issue を検索し（クローズ済みも含めて確認。語は「ワークフローを直接動かす」「チャット側 手動実行」「費用 試し」）、あれば止まって報告する。#724 に着手中のコメントを書く。追記先（docs/decisions/operations.md の直近の申送りの節、docs/notes/chat-routines.md の2つの節）の今の内容を読む
2. docs/decisions/operations.md に申送りの節を足し（決定・うまくいかなかったこと・約束）、docs/notes/chat-routines.md に (ア) を足し (イ) を直す。「ワークフローを直接動かす」をほかの文書（CLAUDE.md・docs/handover.md・docs/notes/・docs/instruction-template.md・docs/logs/_template.md）が指していれば、食い違いが無いかを確かめて合わせる
3. #724 に結果のコメント（実装は SNB-01〜10 で本番に入ったこと、未照合の見直しは必要になったら新しい issue で扱うこと、レビューの書き方の提案は見送ること）を書き、「状況:」ラベルを外して閉じる。マージする

## 止まる条件
- 同じ論点の open issue がある、#724 に他セッションの着手中コメントがある
- 追記先と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（(イ) が「次の2つだけ」を置き換えるのは決定のとおりで、止まらない。同じ趣旨の記述があるだけなら止めず、既存の記述を置き換え・拡張して処理を報告に書く）
- 範囲の外（スクリプト・hook・ワークフロー）の食い違いは直さずに報告に書く。範囲の内の直しはマージしてよい
- 未マージの work/ ブランチが docs/notes/chat-routines.md の同じ節を変えている、または取り込みで衝突する（docs/decisions の末尾の追記どうしは既定どおり解いてよい。同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した・直した行の文面、#724 の状態、ほかの文書の参照の有無）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SNB-11.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。SNB は既存の識別子の続き。issue #724 は open、他セッションの着手中コメントなし（コメントはすべてこのセッション）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）は欠けなし
- 同じ主題の open の issue: search/issues で見つからず
- 未マージの work/ ブランチ: docs/notes/chat-routines.md・docs/decisions/operations.md を変えるものなし（`git branch -r --no-merged origin/cloudflare` の各ブランチの差分で確認）
- #724 に着手中のコメント（issuecomment-7540274008）、ラベル「状況: 対応中」
- docs/decisions/operations.md に「2026-12-09（CHAT-1209-SNB-11、#724）」の節を足した（決定・直したもの・うまくいかなかったこと (i)〜(vii)〈チャット側の振り返りで、平野さんが1件ずつ承認したものではない旨を付けた〉・約束 (a)(b)(c)・そのほかの事実・作業中の回答 なし）。人の名前は書かず、#724 を参照にした
- docs/notes/chat-routines.md
  - 「指示の種類ごとの確かめ」に (ア) を足した: 費用のかかる一括の実行の可否を伺うとき、母集団（区分）ごとの試しの当たりの数と割合を書き、選択肢に「少数で試す」か「回さない」を入れる
  - 「ワークフローを直接動かすとき」の先頭の項を (イ) に直した: チャット側が直接動かしてよいのは本番に書き込む2つと読むだけの実行。読むだけの実行（cloudflare の ref・dry-run／check の入力・書き込まない）の小項目を足し、起動前に入力の説明と手動実行の節で書き込まないことを確かめる、確かめられなければ動かさない、とした。報告の項に「読むだけの実行は出力の要点」を足した
- 節を参照するほかの文書: docs/notes/dojo-guest-calendar.md（道場の書き込みの実行で参照。書き込む2つの側の話で食い違いなし）、docs/notes/cloud-sessions.md（Code の dry-run の話で食い違いなし）。CLAUDE.md・handover.md・chat-side-operations.md・instruction-template.md・_template.md に参照・食い違いなし。直したものなし
- コミット c4901eb92d を work/1209-snb に push。check（check-assets）success
- #724 に結果のコメント（issuecomment-7540350649）、「状況: 対応中」を外して閉じた（state closed）
- マージ: 再 fetch 後に `git merge-base --is-ancestor origin/cloudflare HEAD` を確かめ、`a01e48e502..c4901eb92d`（2026-12-09 13:28 JST ごろ）。差分は docs/decisions/operations.md・docs/logs/CHAT-1209-SNB-11.md・docs/notes/chat-routines.md

## 報告

- 状態: 完了
- ブランチ: work/1209-snb
- ログ: https://github.com/retroeater/mj/blob/work/1209-snb/docs/logs/CHAT-1209-SNB-11.md
- 比較URL: https://github.com/retroeater/mj/compare/a01e48e502...c4901eb92d
- 確認用URL: なし（ページは変えていない）
- マージ: 済み（`a01e48e502..c4901eb92d`）
- issue: #724（結果 https://github.com/retroeater/mj/issues/724#issuecomment-7540350649 、閉じた）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 75c8afcf）: https://github.com/retroeater/mj-logs/tree/main/guide/75c8afcf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/75c8afcf/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/a01e48e5.md
