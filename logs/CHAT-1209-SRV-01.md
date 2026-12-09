# CHAT-1209-SRV-01

- 着手日時: 2026-12-08
- 対象issue: #21, #296, #226
- ブランチ: work/1209-srv
- 着手時HEAD: cdf4ecd92f

## 指示

【Claude作成】Claude Code 向け指示：包括レビュー（2026-12-09）の平野さんの決定6件を記録し、#21 を閉じる Chat-Ref: CHAT-1209-SRV-01 マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい 貼る時機: いつでも 作業ブランチ: クラウドセッションで実行する。work/1209-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1209-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1209-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
2026-12-09 にチャット側が行ったサイト全体の包括レビューと issue の棚卸しで、平野さんが決めた6件を docs/decisions/ に記録し、決定1のとおり #21 を閉じ、#296・#226 にコメントで決定を残す。コード・生成物・ガイド4文書は変えない。
決定（2026-12-09、平野さん）

* 決定1: サイトの作り直しは、現行の Python 生成を続け、現行サイトを新サイトにする。#21（Astro への移行の検討）は閉じる
* 決定2: `style.css` のコメントは配信物から落とす。やり方は、再生成のときに `style.min.css` を書いてコミットし、ページはそちらを読む形（Workers Builds のビルドコマンドで落とす案・コメントを docs へ移す案は採らない）。未実装
* 決定3: 包括レビューの直しは、新しい系列1つ（SRV）で直列に進める（「このサイトについて」だけ別の系列で並行する案・既存の系列に割り振る案は採らない）。Bootstrap を外す段は、#101（サイトのトップの公開）より後に入れる
* 決定4: 「このサイトについて」のページを作る。誤りの連絡先は、平野さんの X への案内にする（Google フォームの案・作らない案は採らない）。未実装
* 決定5: アイコンの線の太さの標準は 2 にする（1.6・2.4 は採らない）。未実装
* 決定6: 英語のページ（#226）は今は始めない。全体の直しが済んだら、pro/ の個別ページだけで始める

前提（チャット側。平野さんの決定ではない）

* レビューの報告書と棚卸しの表は、チャットの添付（.md）で平野さんに渡した。リポジトリには無い。直しの中身は、段ごとの指示文に書く
* 決定3の「全体の直し」の順（チャット側の案）: 基準の計測（#262）、「このサイトについて」、〈#101 の公開の後に〉Bootstrap を外す・`style.min.css`、版の印と長いキャッシュ、JS の共通化（#415 を含む）、重い入口のページ（live/・pro/ のトップ）
* 決定5のほかのアイコンの標準（格子 24×24・線・`currentColor`、大きさは文中 20px／ボタンの中 22px／帯のナビ 24px）はチャット側の仮置きで、平野さんはまだ決めていない
* #21・#296・#226 は Open（2026-12-09 にチャット側が REST で確かめた）。#21 のラベルは「状況: 保留」「分野: 整理・保守」「対象: 全ページ」、#226 は「状況: 保留」「分野: SEO/AIO」「対象: pro」
* #21 の最新のコメント（2026-11-01）は、残る論点を「lib/page.py・table.js を引き継ぐかの明示の判断」としている。決定1は「現行の Python 生成を続ける」なので、この論点は決定1で片付く、というのがチャット側の読み（要確認）
* docs/decisions/site-review.md には「現行サイトで直すのは小さいものだけ」という趣旨の前の決定がある（2026-10-06 ごろの見出し。要確認）。決定1・決定3は、全体の直し（Bootstrap・キャッシュ・JS の共通化）を現行サイトで行うことを含むので、この前の決定を置き換える
* docs/handover.md「現行サイトに作り込みすぎない」の節と docs/new-site-design.md は決定1と食い違うが、この指示では直さない（ガイド文書の書き直しは別の指示で行う。handover.md は未マージの work/1205-top と重なる）
* 未マージの work/ ブランチで docs/decisions/site-review.md・docs/decisions/README.md を変えているものは無い（2026-12-09 にチャット側が REST の compare で確かめた。work/ は 47 本）

手順

1. #21・#296・#226 の本文とコメントを読み、Open であること、他セッションの着手中のコメントが無いことを確かめる。#296 の本文「新サイト送りにするとき・やめるとき」を読む。docs/decisions/site-review.md・features.md・design-renewal.md と、クローズ済みを含む issue の検索（「Astro」「新サイト」「移行」）で、決定1〜6と矛盾する後の決定が無いかを確かめる。3つの issue に着手中のコメントを書く。
2. docs/decisions/site-review.md に、見出し `## 2026-12-09（CHAT-1209-SRV-01）` で決定1〜6を足す（書き方は docs/decisions/README.md）。置き換える前の決定には、消さずに行末へ「→ 置き換え: 2026-12-09（CHAT-1209-SRV-01）」を付ける。決定4・決定5・決定6がほかの分野のファイル（seo-bing.md など）に当たると読めば、分野のファイルへ分けてよい（分けた先をログに書く）。
3. issue を次のとおり変える。
   * #21: 決定1をコメントに書き、「状況: 保留」のラベルを外して `gh issue close` で閉じる。閉じる時点で #21 に残る作業があれば、同じ主題の issue を検索したうえで別の issue に起票し、番号をコメントとログに書く（無ければ「残る作業なし」と書く）
   * #296: 決定1と決定3をコメントに書く。本文・状態・ラベル・sub-issue は変えない（書き直しは別の指示）。決定1と食い違う本文の箇所を、節の見出しでログの `## 経過` に列挙する
   * #226: 決定6をコメントに書く。本文・状態・ラベルは変えない
   * 決定1と食い違うガイド文書の記述（docs/handover.md・docs/new-site-design.md・CLAUDE.md・docs/notes/）を grep（「新サイト」「Astro」「#21」「作り込み」）で洗い出し、ファイルと節の見出しを `## 報告` の「判断が必要なこと」に全件で書く（直さない）

止まる条件

* #21・#296・#226 のどれかが Open でない、または他セッションの着手中のコメントがある
* 決定1〜6と矛盾する後の決定が見つかり、どちらが正か平野さんかチャット側の判断が要る（前の決定を置き換えるだけなら止まらず、手順2のとおり印を付ける）
* docs/decisions/ と docs/logs/ のほかのファイルを変える必要が出た（変えずに報告する）
* 未マージの work/ ブランチが docs/decisions/site-review.md の同じ節を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` で確かめる。docs/decisions/*.md・docs/logs/ の末尾の追記どうしの衝突は、両方を残して解いてよい。解いた後の該当箇所をログに引用する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（ドキュメントのみの変更は、完了したら行が無くてもマージしてよい）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1209-SRV-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj cdf4ecd9）: https://github.com/retroeater/mj-logs/tree/main/guide/cdf4ecd9

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/cdf4ecd9/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/cdf4ecd9.md
