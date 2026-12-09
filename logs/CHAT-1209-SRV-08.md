# CHAT-1209-SRV-08

- 着手日時: 2026-12-09
- 対象issue: #527・#252・#250・#248・#247・#241・#253・#236・#646・#274・#588・#284・#276・#251・#283・#270・#430・#528・#601・#734
- ブランチ: work/1209-srv
- 着手時HEAD: bec3ff7

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1209-SRV-07 の案への回答のとおり、issue を閉じる・書き直す・起票する（issue の操作と記録だけ） Chat-Ref: CHAT-1209-SRV-08 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: CHAT-1209-SRV-07 のマージの後（cloudflare に bc1f5d2be9 が入っていること） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。`git merge-base --is-ancestor bc1f5d2be9 origin/cloudflare` が偽なら、何もせず止まる。

目的
CHAT-1209-SRV-07（閉じる候補 19 件の調べ。判断待ち）の案に平野さんが答えた。そのとおりに issue を閉じる・書き直す・起票する。コード・生成物・ガイド文書は変えない。この指示は CHAT-1209-SRV-07 の続きで、これで SRV-07 の判断待ちは残らない。
決定（2026-12-09、平野さん）

* 閉じる 12 件は、SRV-07 の案のとおり閉じる
   * completed: #527・#252・#250・#248・#247・#241・#253・#236・#646
   * not planned: #274・#588・#284
   * ブラウザでの見え方が未確認だった #250・#236 は、チャット側が本番を Chrome で確かめてから閉じる（確かめた結果は「前提」）
* #276（選手の比較）: 閉じる。本文にあった「2人のリーグ推移の折れ線」と「最高リーグ」だけの新しい issue を、保留で起票する
* #251（トップへ戻る）: 題と本文を今の論点に書き直し、全体の直し（#734）の子にして、「重い入口」の段で要否を決める
* #283（非表示の h1 と title）: 「title・og:title の段の規則と h1 との対応を決めてそろえる」に書き直し、#734 の子にして、「説明文」の段と一緒に扱う
* #654: SRV は触らない。AIC のチャットに回した（伝言済み）
* #641: SRV は触らない。PRP のチャットに回した（伝言済み）
* #270: 閉じて #528 に寄せる
* #430: 残す
* 範囲外で見つかった2点（`#searchBoxes` 向けの動かないコード、0件の文言のゆれ「は」「が」）は issue を作らず、全体の直しの段に入れる。前者は「JS の共通化」の段、後者は「説明文」の段

前提（チャット側。平野さんの決定ではない）

* チャット側が本番を Chrome で確かめた結果（2026-12-09 14:05 JST ごろ、狭い幅・暗い配色）
   * #250: /pro/ でメニューを開くと、「連盟プロ」の行だけ `aria-current="true"` が付き、太字（font-weight 700）で色が変わっている
   * #236: 選手の個別ページを1つ開いてから /pro/ に戻ると、「最近見た選手」にその選手が並び、`mj:recent-players:pro` に入っている
* 閉じるときのコメントは、SRV-07 が各 issue のコメントに書いた文面の案を使ってよい（#250・#236 には上の確かめを足す）。閉じる issue は「状況:」のラベルを外す。#250 の「ドロップダウンの子の階層では印が出ない」（`assets/nav.js` の `簡略化:`）は、閉じるコメントに残っている点として書くだけにする
* #276 の閉じ方は completed。新しい issue の案（題と本文は実物に合わせて変えてよい）
   * 題: 「選手の比較ページに、2人のリーグ推移の折れ線と最高リーグを足す」
   * 本文: #276 から切り出した残り。比較ページ `pro/compare/`（noindex）は今の形で使えている。既にあるデータだけで作れる見込み（要確認。新しい入力が要ると分かったら、作る前に平野さんに伺う。docs/handover.md 4章）。Google Charts と外部ドメインは増やさない。今すぐ作る理由は無く、全体の直しの後に寄与と手間で決める
   * ラベル: 「状況: 保留」と、#276 と同じ分野・対象（要確認）
   * 同じ主題の issue が既にあれば（クローズ済みを含めて検索する）、起票せずに報告する
* #251 の書き直しの案: 題「長い一覧で先頭・検索へ戻る手段が要るかを決める（/pro/ のトップ）」。本文は SRV-07 の調べ（/pro/ のトップは既定で全員・表の行 1,099、帯も検索の段も固定されない。`rh_results_detail` は 322 行だが r/ と一緒に保留中なので対象にしない）と、選択肢（何も足さない／検索の段を固定する／先頭へ戻る部品）を並べる。元の本文の実装の細目は古いので、「元の本文は編集の履歴にある」と書いて置き換える
* #283 の書き直しの案: 題「title・og:title の段の規則と h1 との対応を決めてそろえる」。本文は SRV-07 の調べ（段が系統ごとに2〜4段、/pro/ は title「連盟プロ一覧」・h1「連盟プロ」、非表示の h1 が 18 ページ）と、決めること（大分類に「日本プロ麻雀連盟」を入れる段、2〜4段の使い分け、18 ページの h1 を画面に出すか）。規則の中身は、説明文の段で前後の例を並べて平野さんに伺う
* #270 の閉じ方は completed（新しい形のページの色は1か所にまとまった。残りの「旧い系統の直書きの色と角丸」は #528 で扱う）。#528 に「#270 の残りはここで扱う」とコメントする。#528 の本文は変えない
* #430: 本文は変えず、コメントで「月の利用上限 $2 は今は $5」（docs/notes/github-actions.md）を正す。#601 に「`ANTHROPIC_API_KEY` を棚卸しの対象に含めるかが、決定の文面（Google の鍵だけ）と曖昧。次の棚卸しで決める」と1行コメントする。#601 の本文・状態は変えない
* #734 の本文の直し（段の並びは変えない）
   * 「JS の共通化」の段に: `navbar.js`・`style.css`・`table.js` に残る `#searchBoxes` 向けの動かないコードを消す
   * 「重い入口」の段に: #251
   * 「説明文」の段に: #283、0件の文言のゆれ（「選手はいません」「選手がいません」）をそろえる
   * 子として #251・#283 を登録する（REST。docs/notes/cloud-sessions.md「GitHub の操作（gh は REST だけ）」）
* `docs/review-followup-instructions.md` は変えない（SRV-07 の調べで、今も使う手順は無く、規則として参照する場所も無いと分かった。冒頭に完了済みと明記されている）
* CHAT-1209-SRV-07 のログ（docs/logs/CHAT-1209-SRV-07.md）の `## 報告` の状態の末尾に `/ 続き: CHAT-1209-SRV-08` を足す

手順

1. 対象の issue（#527・#252・#250・#248・#247・#241・#253・#236・#646・#274・#588・#284・#276・#251・#283・#270・#430・#528・#601・#734）の state・ラベル・着手中コメントを REST で確かめ、食い違えば止まる。新しい issue と同じ主題の issue を検索する。SRV-07 のログの状態に続きを足す。
2. 「決定」と「前提」のとおりに操作する: 閉じる 14 件（12 件と #276・#270）はコメント → 「状況:」のラベルを外す → 閉じる。#251・#283 は題と本文を書き直し、#734 の子に登録する。新しい issue を1件起票する。#430・#528・#601 にコメントする。#734 の本文を直す。各コメントの末尾に `Chat-Ref:` の行を書く。
3. docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-08）` の節で「決定」を記録する。`## 経過` に、全件の表（番号・行ったこと・コメントの URL・閉じたときの state_reason）と、起票した issue の番号・題・URL を書く。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない。cloudflare に bc1f5d2be9 が入っていない
* 対象の issue の state が食い違う（既に閉じている issue は操作せず、表に「閉じ済み」と書いて進める。#734・#528・#601 が閉じていたら止まる）
* 対象の issue に、SRV-07 より後の他セッションの着手中コメントがある（その issue だけ外して進め、外したものを報告に書く）
* #654・#641 には触らない（コメントも足さない）
* 同じ主題の issue が既にある（起票せず、番号と状態を報告に書く。ほかは進めてよい）
* sub-issue の登録が REST でできない（登録せずに報告に書く。ほかは進めてよい）
* 変更が issue と docs/decisions/・docs/logs/ の外に及ぶ必要が出た（コード・生成物・ガイド文書は、この指示では変えない）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は全件を書く（略さない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-08.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミットなし。`## 指示` 欄の末尾は指示文の最後の行と一致。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし。`git fetch --prune` と `--unshallow` の後、`git merge-base --is-ancestor bc1f5d2be9 origin/cloudflare` は真。`origin/work/1209-srv`（e98f942618）は cloudflare にマージ済みでローカルに無いので、`git checkout -b work/1209-srv origin/cloudflare`（bec3ff7）で用意した
- 手順1（REST、2026-12-09）: 対象 20 件はどれも open。どの issue にも「状況:」のラベルは無かった（外すラベルなし）。最新のコメントは、#528・#601（2026-11 のコメント）と #734（コメントなし）を除き、どれも SRV-07 の「着手中→済み」（2026-12-09T04:48）で、SRV-07 より後の他セッションの着手中コメントは無い
- 新しい issue と同じ主題の検索（REST の search/issues、クローズ済みを含む。語は「比較 折れ線」「比較 最高リーグ」「compare リーグ推移」「最高リーグ」「リーグ推移」）: 当たったのは #276 自身と、主題の違う issue（#518・#219・#127 など）だけ。比較ページの残りの2点だけを扱う issue は無い。docs/notes/pro-pages.md「比較ページ」で、折れ線と最高リーグが入っていない（最高リーグは個別ページにも無い）ことを確かめた
- CHAT-1209-SRV-07 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1209-SRV-08` を足した
- 起票: #736「選手の比較ページに、2人のリーグ推移の折れ線と最高リーグを足す」 https://github.com/retroeater/mj/issues/736 （ラベル: 状況: 保留・分野: UI/UX・対象: pro。#276 と同じ分野・対象）
- 閉じる 14 件: SRV-07 のコメントの文面の案に、先頭の1行（決定の出どころ）と、#250・#236 にはチャット側の Chrome での確かめ、#250 には `簡略化:` の残る点、#248・#247 には #734 の段への行き先、#276 には #736、#270 には #528 を足した。コメント → 「状況:」のラベルを外す（該当なし）→ PATCH で閉じる、の順。閉じる直前に state を取り直した（どれも open）
- 済（コメント・閉じる）: #528・#430・#601（コメント）、#527・#252・#250・#248・#247・#241・#253・#236・#646・#274・#588・#284・#276・#270（閉じた）
- #251・#283・#734: 書き換える直前に `updated_at` を取り直し、手順1の取得時と同じことを確かめてから PATCH した。#251・#283 は題と本文を置き換え（本文の末尾に Chat-Ref と署名を入れた）、#734 は段の3行（5・6・8）に足しただけで並びは変えていない。子の登録は REST の `POST /issues/734/sub_issues`（`sub_issue_id` は issue の id）で通り、#734 の子は #262・#271・#415・#227・#220・#417・#529・#642・#251・#283 になった。3件には何を変えたかのコメントを残した
- #654・#641 は読んでもいない（state の確かめだけ。コメントも足していない）

| 番号 | 行ったこと | コメントの URL | 閉じたときの state_reason |
|---|---|---|---|
| #527 | コメント → 閉じた（「状況:」のラベルなし） | https://github.com/retroeater/mj/issues/527#issuecomment-7541203187 | completed |
| #252 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/252#issuecomment-7541203972 | completed |
| #250 | コメント（Chrome での確かめと、子の階層の `簡略化:` を残る点として）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/250#issuecomment-7541204711 | completed |
| #248 | コメント（`#searchBoxes` の片付けは #734 の段）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/248#issuecomment-7541205546 | completed |
| #247 | コメント（0件の文言のゆれは #734 の段）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/247#issuecomment-7541206292 | completed |
| #241 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/241#issuecomment-7541207051 | completed |
| #253 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/253#issuecomment-7541207767 | completed |
| #236 | コメント（Chrome での確かめ）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/236#issuecomment-7541208530 | completed |
| #646 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/646#issuecomment-7541209204 | completed |
| #274 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/274#issuecomment-7541209860 | not_planned |
| #588 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/588#issuecomment-7541210536 | not_planned |
| #284 | コメント → 閉じた（同上） | https://github.com/retroeater/mj/issues/284#issuecomment-7541211214 | not_planned |
| #276 | コメント（残りは #736 に切り出した）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/276#issuecomment-7541211904 | completed |
| #270 | コメント（残りは #528）→ 閉じた（同上） | https://github.com/retroeater/mj/issues/270#issuecomment-7541212593 | completed |
| #251 | 題「長い一覧で先頭・検索へ戻る手段が要るかを決める（/pro/ のトップ）」と本文を書き直し、#734 の子に登録、コメント | https://github.com/retroeater/mj/issues/251#issuecomment-7541228482 | （open のまま） |
| #283 | 題「title・og:title の段の規則と h1 との対応を決めてそろえる」と本文を書き直し、#734 の子に登録、コメント | https://github.com/retroeater/mj/issues/283#issuecomment-7541228658 | （open のまま） |
| #430 | コメント（月の利用上限 $2 は今は $5、残す）。本文は変えていない | https://github.com/retroeater/mj/issues/430#issuecomment-7541202619 | （open のまま） |
| #528 | コメント（#270 の残りはここで扱う）。本文は変えていない | https://github.com/retroeater/mj/issues/528#issuecomment-7541202368 | （open のまま） |
| #601 | 1行コメント（`ANTHROPIC_API_KEY` を対象に含めるかは次の棚卸しで決める）。本文・状態は変えていない | https://github.com/retroeater/mj/issues/601#issuecomment-7541202894 | （open のまま） |
| #734 | 本文の段 5・6・8 に足した、#251・#283 を子に登録、コメント | https://github.com/retroeater/mj/issues/734#issuecomment-7541228841 | （open のまま） |
| #654 | 触っていない（AIC に回した） | なし | （open のまま） |
| #641 | 触っていない（PRP に回した） | なし | （open のまま） |

- 起票した issue: #736「選手の比較ページに、2人のリーグ推移の折れ線と最高リーグを足す」 https://github.com/retroeater/mj/issues/736
- 操作の後に REST で全件の state・state_reason・「状況:」のラベルを取り直し、上の表と一致することを確かめた（#736 だけ「状況: 保留」）
- docs/decisions/site-review.md に `## 2026-12-09（CHAT-1209-SRV-08）` の節を足した。`docs/review-followup-instructions.md` は変えていない
- コード・生成物・ガイド文書は変えていないので、サブエージェントのレビュー（コード・生成物・ワークフロー・配信設定を変えた指示が対象）は行っていない
- マージ: 手元で `python3 -m unittest discover -s scripts/tests` が通る（2899 件 OK。差は docs/decisions・docs/logs だけで check-assets は走らない）ことを確かめ、再 fetch して `git merge-base --is-ancestor origin/cloudflare HEAD` が真、差が docs/decisions/site-review.md と docs/logs の2ファイルだけであることを確かめて `git push origin work/1209-srv:cloudflare`（bec3ff7efc..7d2acdaff5）

## 報告

- 状態: 完了
- ブランチ: work/1209-srv
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1209-SRV-08.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1209-srv
- 確認用URL: なし（issue の操作と docs のみ）
- マージ: 済（7d2acdaff5、work/1209-srv → cloudflare の早送り。docs/decisions と docs/logs のみ）
- issue: 閉じた 14 件（completed: #527・#252・#250・#248・#247・#241・#253・#236・#646・#276・#270。not planned: #274・#588・#284）、書き直して #734 の子にした #251・#283、起票 #736、コメント #430・#528・#601・#734、本文を直した #734
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 963633b8）: https://github.com/retroeater/mj-logs/tree/main/guide/963633b8

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/963633b8/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/d1387058.md
