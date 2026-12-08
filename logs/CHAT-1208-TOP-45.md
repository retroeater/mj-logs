# CHAT-1208-TOP-45

- 着手日時: 2026-12-08
- 対象issue: #101
- ブランチ: work/1208-top
- 着手時HEAD: 0423a36575

## 指示

【Claude作成】Claude Code 向け指示：トップの道場部ゲストの行・楽天のクレジットの位置・今日は何の日？の元を直す（#101） Chat-Ref: CHAT-1208-TOP-45 マージ: 判断待ちで止まる（チャット側がプレビューを見てから、平野さんにマージを分けて聞く） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-top の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-top を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない。TOP-44 でマージ済みの見込みなので origin/cloudflare から作り直す） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
未公開のサイトのトップ top/（TOP-41〜44 で作り直し、cloudflare 8783e90090）を、平野さんが本番で見たうえでの要望に合わせて直す。
決定（2026-12-08、平野さん。TOP 系列のチャットで）

* 「本日の道場ゲスト」の見出しを「道場部ゲスト」に変える
* 今日の人の上に「今日・12月8日（火）」の形の小見出しを足す（明日の人の上の「明日 · 12月9日（水）」と同じ形）
* 名前の下の「本部道場」は出さない。代わりに「東京本部 · 28期 · 8/29生 · 東京都出身」の形（所属の正式な書き方・期・誕生日の月日・出身地）にする。区切りはほかの行と同じ「 · 」
* 書籍の面の下の「Supported by Rakuten Developers」は、ページの一番下に移してよいか（平野さんの問い。チャット側の答えは下の前提）
* 今日は何の日？から番組の公開日を外す（タイトル戦の決勝の日と書籍の発売日だけにする）

前提（チャット側。平野さんの決定ではない。実物で確かめてから進める）

* 小見出しの「今日」と「明日」の書き方（「今日・」か「今日 · 」か）は、今ある明日の小見出しの形にそろえてよい
* 所属の正式な書き方（「東京」→「東京本部」）は pro/ の表（`scripts/generate_pro_pages.py` の所属の表、「書籍」と同じブック）、誕生日・出身地（都道府県まで）は pro/ の個別ページと同じ元を使う見込み。PRP 系列の担当のファイルは読む・関数や定数を使うだけにする。値の無い項目は飛ばす（区切りを重ねない）
* 楽天のクレジット: チャット側が楽天ウェブサービスの規約（https://webservice.rakuten.co.jp/guide/rule、第13条）を読んだ。クレジットの表示は会社が別に定める方法による、とあり、このページには表示の位置の指定が無い。詳細はそこからリンクされたクレジットの表示の案内のページにある見込み（チャット側は読んでいない）。Code はその案内のページを読み、ページの一番下（フッターの上など、ページの中で見える位置）でよいと読めればトップのクレジットを一番下に移す。データの近くに置くことを求めている・読めないときは移さず、読んだ文をログに引いて報告する。pro/ のクレジットの位置は変えない（PRP 系列の担当）
* 今日は何の日？から番組を外すと、使える日が減る。外した後の、使える日の数（2025年以前の異なる月日）をログに書く（TOP-41 では3つの元で225日）
* 選手名の一覧はログに書かず、件数だけにする（CLAUDE.md「作業ログ」）
* 新しいトップの公開のブランチ work/1205-top との衝突は、この指示では扱わない

手順

1. 上の前提を実物で確かめ、`## 経過` に書く（各項目の元、楽天の案内のページの該当の文、未マージの work/ ブランチで `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/tests/test_top_page.py` を変えているものの一覧）。#101 に着手中コメント
2. 直し、検査を足す・直す（見出し・今日の小見出し・道場部ゲストの行の文・値が欠けたときの区切り・今日は何の日？に番組が出ないこと）。修正前のコードでは新しい検査が落ちることを先に確かめる。上の決定を `docs/decisions/top.md` に足し、docs/notes/top-page.md を直す
3. 自己レビュー（docs/notes/self-review.md）・`regenerate-page.yml` の作業ブランチでの手動実行（dry_run・all・compare_ref＝origin/cloudflare。差の出た生成物の一覧。見込みは top/ 配下だけ。楽天の書影の取り直しによる差は分けて書く）・画面の確かめ（`/top/` を 390px と 1280px、明暗で）。ブランチ名の別名 URL でプレビューできる状態にし、cloudflare との差分の一覧をログに書いて止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる
止まる条件

* 所属の正式な書き方・誕生日・出身地を得るのに、PRP 系列の担当のファイル（`assets/pro.js`・`scripts/generate_pro_pages.py`・pro/ 配下）を読む・関数や定数を使う以外に変える必要が出た
* 今日は何の日？に使える日が、番組を外した後に1年の半分（183日）に満たない（数を書いて止まる。面の扱いに平野さんの判断が要る）
* 未マージの work/ ブランチ（work/1205-top を除く）が `generate_top_page.py`・`assets/top.js`・`assets/top.css` の同じ面の箇所を変えている、または取り込みで衝突する（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 新しい外部ドメイン・新しい依存が要る
* #101 に他セッションの着手中コメントがある

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-TOP-45.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認・ブランチ

- 「指示」欄の末尾は指示文の最後の行（「この行が指示文の最後の行です。」）と一致。同じ Chat-Ref のコミット: なし
- 雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: 欠けなし
- work/1208-top は TOP-44 でマージ済み（`git merge-base --is-ancestor origin/work/1208-top origin/cloudflare` が真）。ローカルの work/1208-top も origin/cloudflare の祖先なので、docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり `git merge --ff-only origin/cloudflare` で進めた（b0a5fd9bf2..0423a36575）
- #101: ほかのセッションの着手中なし（直近は TOP-44 の自分のコメント）。着手中のコメントを置いた

### 前提の確かめ（手順1）

- 未マージの work/ ブランチで `scripts/generate_top_page.py`・`assets/top.js`・`assets/top.css`・`scripts/tests/test_top_page.py` を変えているもの: work/1205-top（`generate_top_page.py`・`test_top_page.py`。除外）だけ。ほか（1103-ryo5・1115-rsc-autowrite・1130-prp-pre・1204-prp-nenpyo・1208-aic-404・1208-exv・1208-lvp・1208-prp-note）は4ファイルとも変えていない
- 道場部ゲストの行の元:
  - 今の2段目は `DOJO_PLACE`（「本部道場」）と `pro/search.json` の所属（短い書き方）・入会期（`dojo_rows()`）
  - 所属の正式な書き方・期・誕生日・出身地は、pro/ の生成が書く `workers/ask/data-profile.json` の `profiles` にある。在籍者 1,098名。値は個別ページの名前の面のチップと同じ関数（`office_label()`・`joined_label`・`birthday_parts()`・`hometown_label()`）で作られ、`ask_profiles()` の docstring にもそう書いてある。所属は正式な書き方（例「東京本部」）。誕生日は「8月27日」の形なので「8/27生」に直す要がある。値のある人数は誕生日 1,071・出身地 693
  - トップの生成がこのファイルを読むだけで足り、PRP 系列の担当のファイルを変える必要は無い見込み（止まる条件に当たらない）
- 今日の小見出し: 今の明日の小見出しは「明日 · 12月9日（水）」（`dojo_panel()`、区切りは「 · 」）。生成は焼く範囲の日ごとに「明日 · …」の小見出しを焼き、`assets/top.js` の `setupDays()` が今日の日の小見出しを隠す。今日の小見出しを出すには、生成と `setupDays()` の両方を変える
- 今日は何の日？に使える日（2025年以前の異なる月日）。今の生成物から数えた: タイトル戦の決勝の日は title/search.json と title/ の期ページ（`title_events()`）、書籍の発売日は top/index.html の書籍の面（在籍者の本 108冊、日付つき 108）

| 元 | 件数 | 2025年以前の異なる月日 |
|---|---|---|
| タイトル戦の決勝 | 244 | 140 |
| 書籍の発売日 | 108 | 77 |
| 合わせて（番組を外した後） | — | **180日** |

  TOP-41 は番組（帰り道・Mつく・プロテスト）を入れて 225日。**番組を外すと 180日で、1年の半分（183日）に満たない**。止まる条件に当たるので、直し（手順2）には入らずに止まる
- 楽天のクレジットの案内: 規約のページ（webservice.rakuten.co.jp）は、コンテナからはネットワークの規則で拒否され（agent proxy の HTTP 403）、取得の道具（WebFetch）でも名前を引けなかった（ENOTFOUND）。第13条と案内のページは読めていない。前提のとおり、読めないときは移さない
- コード・生成物は変えていない（ログと決定だけ）

## 報告

- 状態: 中断
- ブランチ: work/1208-top
- ログ: https://github.com/retroeater/mj/blob/work/1208-top/docs/logs/CHAT-1208-TOP-45.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1208-top
- 確認用URL: なし
- マージ: 未（ログと決定だけなので、最後のログと決定を cloudflare へ入れる）
- issue: #101
- 判断が必要なこと:
  - 今日は何の日？から番組を外すと、使える日は 180日（タイトル戦の決勝 140日・書籍 77日、重なりを除く）で、1年の半分（183日）に満たない。番組を外したうえで出来事の無い日は面を隠す（年の約半分は面が出ない）か、番組を残すか、ほかの元を足すか
  - 道場部ゲストの見出し・今日の小見出し・2段目（`workers/ask/data-profile.json` の所属〈正式な書き方〉・期・誕生日・出身地を使う見込み）は、上の判断と一緒に続きの指示で直す
  - 楽天のクレジットの位置: 規約のページが読めなかったので移していない。読むには、環境のネットワーク設定（Network access の Allowed domains）に webservice.rakuten.co.jp を足すか、チャット側で案内のページを読んで該当の文を指示文に引く
- 未確認の項目:
  - 楽天ウェブサービスの規約の第13条と、クレジットの表示の案内のページ（ネットワークの規則で届かない）
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a244d01f）: https://github.com/retroeater/mj-logs/tree/main/guide/a244d01f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a244d01f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
