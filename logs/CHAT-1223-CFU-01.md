# CHAT-1223-CFU-01

- 着手日時: 2026-12-23
- 対象issue: #105（コメントだけ）
- ブランチ: work/1223-cfu
- 着手時HEAD: ca35d9ff371b2a225d9ff9e2bb029f3ce6079f29

## 指示

【Claude作成】Claude Code 向け指示：本番と D1 の復旧の手順書を作り、Cloudflare 活用の改善案の採否を記録する

Chat-Ref: CHAT-1223-CFU-01

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-cfu を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-cfu の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-cfu を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
本番のページが崩れたとき・D1 のデータを壊したときに、平野さんと Code が迷わず戻せる手順書を1つ作る。あわせて、Cloudflare の機能を活用した改善案20個への採否を記録する。

### 決定（2026-12-23、平野さん）
- 採用: 案1（Synthetic monitoring の対象のうち、廃止済みの `jpml_pros.html`・`houou_results.html` を `/pro/`・`/log/` に替える）、案2（本番の workers.dev の URL を止める）、案3（AI クローラーへの 403 の件 #554 を、再確認のうえ閉じる）、案4（復旧の手順書）、案5（表示速度の実測値を API で毎月記録、#262）、案6（設定の月次照合の自動化、#555）、案7（サイト停止の見張り）、案8（Markdown for Agents を `/title/` だけで試す）、案9（CSS・JS に版の印を付けて長くキャッシュ）、案11（先読みの規則を `Speculation-Rules` ヘッダで配る、#105）
- 前倒しで採用: 案19（末尾「/」なしの URL の転送の行をまとめて減らす）。2026-12-03 の「`_redirects` が 1,800行を超えたら Worker へ移す」を待たない
- 検討（採否は未定）: 案12（リポジトリを R2 に週1回保存）、案13（今日の一問のみんなの正解率）、案14（データの誤り報告フォーム、#240）、案15（よく見られている選手の週次表示）、案16（AI 検索の同じ質問の答えの使い回し）、案17（★を別の端末へ引き継ぐコード）、案18（不要な巡回を WAF で止める）
- 保留: 案20（問い合わせ用のアドレスを Email Routing で作る、#17）
- 案10（写真の配信元への先行接続を `_headers` の `Link` で出す）は説明を求めた段階で、採否は未回答

### 前提（チャット側。平野さんの決定ではない）
- 受け持ち: 案2 は SIM、案3 は SEO、案5・11 は PFM（#798）、案6 は AUT、案9 は SRV が既に持っている。この指示では手を付けない。案1・8 は平野さんのダッシュボードの操作が先、案7・19 は方式を伺ってから別の指示にする。この指示では実装しない
- 手順書は規則ではなく、起きたときに見る手順。ガイド文の規則は変えない・足さない
- 置き場所の案: `docs/notes/recovery.md`（新規）。`docs/handover.md` 6章の表に1行足す（`test_handover_notes_table.py` が確かめる）。既存の「マージを戻すとき」（docs/notes/branch-operations.md）は写さず参照する
- `docs/notes` に recovery・rollback・復旧の名前の文書は無い（2026-12-23、clone のファイル名で確かめた）
- 公式の記述（2026-12-23 にチャット側が WebFetch の要約で読んだ。原文の引用ではない）:
  - Worker の戻し（https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/ ）: Workers & Pages → Worker を選ぶ → Deployments → 戻したい版の右の3点 → Rollback。直近100版まで。30日より古い版は消えることがある。つないだリソース（D1 など）の中身は戻らない。版の間で D1 などのリソースを消した・変えたときは戻せないことがある
  - D1 の Time Travel（https://developers.cloudflare.com/d1/reference/time-travel/ ）: Workers Paid は30日前までの任意の分に戻せる。上書きで戻す破壊的な操作。戻す前の状態の bookmark が返り、それで元に戻せる。ページにあるのは `wrangler` と `cf` の CLI の手順で、ダッシュボードの手順は無い
  - REST にも restore がある（`POST /accounts/{account_id}/d1/database/{database_id}/time_travel/restore`。https://developers.cloudflare.com/api/d1/time-travel/methods/restore/ 。検索結果で見ただけで、要る権限と引数は（要確認））
- 平野さんの PC は Windows 11 で、Python はあるが Node.js は使っていない。`wrangler` を前提にした手順だけでは平野さんが実行できない
- ダッシュボードで戻しても、次に `cloudflare` へ push が入ると Workers Builds が最新のコミットを配り直す（毎朝の再生成のコミットを含む）。戻しは応急で、続けて git 側の戻しが要る

## 手順
1. `docs/notes/recovery.md` を作る。平野さんが読んで動ける短さにし、症状ごとに「誰が・どこで・何を押すか・直ったことの確かめ方」を書く。扱うのは次の4つ
   - サイトのページが崩れた・開けない（Worker `mj`）: ダッシュボードの Rollback（応急）→ git の戻し（参照）の順。上の「配り直し」の注意と、毎朝の運行の時刻（`workers/scheduler/schedule.json`）を書く。Rollback が要らず git の戻しだけでよい場合の見分けも書く
   - `mj-ask`・`mj-hit`・`mj-pros-redirect`・`mj-scheduler` が壊れた: 何が止まるかと戻し方
   - D1（`mj-ask`・`mj-hit`）のデータを消した・壊した: Time Travel で戻す。平野さんの PC で実行できる形（REST なら要るトークンの権限と、使い終わったら消すこと）を公式の文書で確かめて書く。確かめられない所は「未確認」と書く
   - Cloudflare の側の障害・Spend limits で止まった: 見分け方（公式の状態のページ）と、待つしかないこと。Spend limits は docs/notes/cloudflare.md「Workers の Spend limits」を参照する
2. `docs/handover.md` 6章の表に1行足し、docs/notes/cloudflare.md の「本番反映（デプロイ）の仕組み」から手順書への参照を1行足す
3. #105 に1件コメントする: 案11 の採用（先読みの規則を HTML に書かず `Speculation-Rules` ヘッダと別ファイルの JSON で配る案。インラインの `<script type="speculationrules">` と違い HTML の作り直しが要らない見込み。CSP との関係は（要確認））。実装は PFM（#798）が受け持つ。#105 の本文・状態・ラベルは変えない

実際の Rollback・D1 の restore・`wrangler` の実行はしない。

## 止まる条件
- 復旧の手順を書いた文書や、同じ目的の open issue・未マージの work/ ブランチが見つかった
- 差分が docs/notes/recovery.md・docs/handover.md（6章の1行と「最終更新」）・docs/notes/cloudflare.md（参照の1行）・docs/decisions・docs/logs の外に出る
- 未マージの work/ ブランチが docs/handover.md 6章の同じ行・docs/notes/cloudflare.md の同じ段落を変えている（同じファイルの別の箇所なら止まらず、ログに書く）
- ガイド文の上限（check-assets.yml が測る大きさ）を超える
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- 決定を docs/decisions/cloudflare.md に足す（採用・前倒し・検討・保留・未回答を分けて書く）
- 手順書のうち、公式の文書で確かめられず「未確認」と書いた所を、「## 報告」の「未確認の項目」に並べる
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-CFU-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ca35d9ff）: https://github.com/retroeater/mj-logs/tree/main/guide/ca35d9ff

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ca35d9ff/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ca35d9ff.md
