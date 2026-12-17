# CHAT-1218-EKS-03

- 着手日時: 2026-12-18
- 対象issue: #734（コメント）、起票・コメントは手順2で決める
- ブランチ: work/1218-eks
- 着手時HEAD: f6ef715

## 指示

【Claude作成】Claude Code 向け指示：EKS-01・02 の点検の結果を、観点6行（design.md・new-page-checklist.md）と issue（起票5件・#734 へのコメント）に残す
Chat-Ref: CHAT-1218-EKS-03
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1218-eks を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1217-EKS-01・02（emilkowalski/skills の観点での点検）の結果を、消えるログから残る場所へ移す。新しいページで同じ型のずれを防ぐ観点を docs に足し、今あるずれは issue にする。**変えるのは docs（docs/notes/design.md・docs/new-page-checklist.md・docs/decisions/・docs/logs/）と issue だけ。コード・生成物・テスト・ワークフローは変えない。**

### 決定（2026-12-18、平野さん）
- 名前の最悪値は値として持たない。「連盟プロ」と「連盟プロ以外」で別々に管理もしない。規則を design.md に1行足す（EKS-02 の報告の「判断が必要なこと」に対する回答。名前の長さで崩れた部品が 0 件だったため）
- 直す候補は、通常の文字の大きさで起きる5件を issue にし、D6 の材料（`hover: hover` の外の `:hover`・`:active` の見た目が無い部品）は #734 にコメントで足す。文字 200% や 360px・200% のときだけの崩れと、小さいもの（検索欄の ✕ の幅・quiz/ の枠 2px など）は issue にしない
- emilkowalski/skills の採り方は、観点だけを自分たちの言葉で design.md と new-page-checklist.md に足す。skill・plugin としては入れず、docs/notes/skills.md に節も置かない。静的なテスト（`hover: hover` の外の `:hover`・`:active` の無い部品・300ms を超える動きなど）は今は足さず、D6 を実装する指示のときに足す
- この指示のマージを認めた（変わるのは docs と issue だけ。追記先の今の内容と食い違うときはマージせずに止まる）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 候補・結果・JSON の後に描く面が本文の流れに遅れて入り、下が数百 px 動く | ガイド文（design.md）＋ issue | 合否に「利用者が頼んだ動きか」の判断が要り、ms が揺れるので、テストにすると赤のままか見逃すかになる（EKS-01 の報告）。今あるずれは issue で直す |
| 絞り込みのシートの上端が面を替えるたびに動く | ガイド文（design.md）＋ issue | 同上 |
| 検索欄が ✕ の出入りで幅を変える | ガイド文（design.md） | 小さいので issue にしない（平野さんの決定）。新しい部品で防ぐ |
| 選んだ状態で枠の太さが変わり下が動く | ガイド文（design.md） | 同上 |
| 表の列の幅が中身で決まり、絞り込みで横に動く | ガイド文（design.md）＋ issue | 静的には決めにくい（列ごとの意図が要る）。今あるずれは issue で直す |
| 連盟プロ以外の長い名前は「両方」の部品にだけ出て、折り返しで受けている | ガイド文（design.md） | 名前の長さで崩れた部品が 0 件で、値を持つ仕組み・テストに見合わない（平野さんの決定） |
| `hover: hover` の外の `:hover`・`:active` の無い部品・300ms を超える動き | 計算的センサー（テスト。ただし今は足さない） | 静的に数えられるが、今は当たる件数が多く赤のままになる。D6 の実装の指示で足す（平野さんの決定）。#734 に材料として残す |

- チャット側の案（文面は追記先の書き方に合わせて変えてよい）: design.md に足す観点は次の6つ。置き場所は「3. 文字・寸法」の「部品の状態ごとの高さ」の行の近くか「4. 部品」の、表の形に合う方。出典の列には、この指示の決定（docs/decisions の節）を指す
  1. 候補・結果・JSON の後に描く面は、高さを先に取るか、本文の上に重ねて出す（遅れて入って下を押し下げない）
  2. 絞り込みのシートは、面を替えても上端が動かない高さにする
  3. 検索欄の ✕ の場所は最初から取る（出入りで欄の幅を変えない）
  4. 選んだ状態・hover・focus で枠の太さを変えない（色か、外側の線で示す）
  5. 絞り込み・並べ替えで中身が替わる表は、列の幅を中身で決めない
  6. 連盟プロ以外も出す部品は、名前を折り返せる形にする（連盟プロだけの部品は連盟プロの名前で確かめれば足りる。最悪値は値として持たない）
- チャット側の案: new-page-checklist.md「作る段の確かめ」には、既にある「1行に収める部品は…」の行の近くに、design.md の上の観点を指す1行だけを足す（同じ内容を2箇所に書かない）
- チャット側が実物（cloudflare の f6ef715、2026-12-18）で見たこと:
  - design.md の見出しは「1. トーンと方針」〜「7. チャット側の決め方」。「3. 文字・寸法」に「部品の状態ごとの高さ」の行がある
  - docs/decisions/live.md に「番組の入口で、375px の端末を 200% にズームしたときに動画のカードが横にはみ出す件は直さない（200% にするのは稀）」、docs/decisions/houou.md に「200% はまれなので、難しければそのままでよい」がある
  - #734・#529・#593・#262・#411 は open。#411 の題は「写真の読み込み失敗の取りこぼし（スクリプトの実行前に失敗した画像が代替アバターに差し替わらない）を他のページでも直す」。#529 の題に「画像失敗」「読み込み中」がある（本文は読んでいない。要確認）
- EKS-01・02 のログ（docs/logs/CHAT-1217-EKS-01.md・CHAT-1217-EKS-02.md）は `origin/cloudflare` にある見込み（要確認）。数・場所・一覧は、この指示文からではなくそのログから引用する

## 手順
1. **docs に観点を足す。** docs/notes/design.md と docs/new-page-checklist.md の今の内容を読み、上の6つの観点を design.md に、design.md を指す1行を new-page-checklist.md に足す。同じ趣旨の記述が既にあれば、足さずに既存の記述を置き換え・拡張する（処理を報告に書く）。規則と理由の一句だけを書き、事例・計測値は書かない。この指示の「決定」節を docs/decisions の分野のファイル（docs/decisions/README.md の決まりで選ぶ。site-review.md か design-renewal.md の見込み）に足す。
2. **issue にする。** 次の5件について、同じ目的の issue をクローズ済みも含めて検索し、**同じ目的の open の issue があれば起票せずにその issue へコメントで足し、無ければ起票する**（どちらにしたかを報告に書く。起票するときのラベルは同じ分野の既存の issue に合わせる）。本文・コメントには、ずれの中身・起きるページの型と幅・量（px・layout-shift の値）・直し方の案を、EKS-01 のログの `## 報告` の「直す候補」と `## 経過` の表1、EKS-02 のログの `## 報告` の「直す候補」から引用して書く（要約を作り直さない。人の名前は書かない）。計測は手元のサーバと Chromium で、実機は未確認であることも書く。
   - (a) 検索の候補・結果が遅れて本文の流れに差し込まれ、下が押し下がる（EKS-01 の直す候補 1。#529 の「読み込み中」と重なるかを本文で確かめる）
   - (b) 読み込みのずれ（houou/forecast/・トップ・houou/race/。EKS-01 の直す候補 2。#593・#262 とは対象のページが違う見込み。トップの元は未特定と書く）
   - (c) 絞り込みのシートの上端が面を替えるたびに動く（EKS-01 の直す候補 3）
   - (d) pro/ の表の列の幅が絞り込み・検索で横に動く（EKS-01 の直す候補 4）
   - (e) 番組の見出しで X の写真が読めないとき、丸い写真が名前から離れる（EKS-02 の直す候補 1。#411・#529 と同じ目的かを本文で確かめる）
3. **#734 にコメントを1件足し、前のログを直す。** #734 に、D6（docs/decisions/site-review.md の 2026-12-09 の D6、未実装）の材料として、EKS-01 のログの表3 の f（`@media (hover: hover)` の外の `:hover`）と i（`:active` の見た目が無い押せる部品）の件数と名前の一覧を引用し、「静的なテストは D6 を実装する指示のときに足す（2026-12-18、平野さんの決定）」と、表3 の c・d・e と「D5 に照らした候補」の件数、手順2の issue の番号を書く。本文・状態・ラベルは変えない。あわせて、CHAT-1217-EKS-02 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1218-EKS-03` を足す（`## 指示` 欄は変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、EKS-01・02 のログが `origin/cloudflare` にも作業ブランチにも無い
- 追記先（design.md・new-page-checklist.md・docs/decisions）の今の内容が、上の6つの観点か「決定」と矛盾していて、どちらが正か平野さんかチャット側の判断が要る（同じ趣旨の記述があるだけなら止めず、置き換え・拡張する）
- #734・#529・#411 に他のセッションの着手中のコメントがあり、この指示のコメントと同じ箇所を扱っている
- docs と issue のほかを変える必要が出た（変えずに「判断が必要なこと」に書く）
- 未マージの work/ ブランチが design.md の「3. 文字・寸法」「4. 部品」か new-page-checklist.md の「作る段の確かめ」の同じ行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- check-assets.yml の文書の上限・警告域に当たった（上限を上げずに止まる）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（足した行の文面、起票・コメントした issue の番号と題の一覧を略さず書く）
- マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1218-EKS-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bb0764e5）: https://github.com/retroeater/mj-logs/tree/main/guide/bb0764e5

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/bb0764e5/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/f6ef715e.md
