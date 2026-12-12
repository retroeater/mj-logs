# CHAT-1212-SRV-42

- 着手日時: 2026-12-12
- 対象issue: #734（#759 の件の洗い出し）
- ブランチ: work/1212-srv
- 着手時HEAD: origin/cloudflare から作成

## 指示

【Claude作成】Claude Code 向け指示：iPhone で「戻る」と検索欄だけが空になる件（autocomplete="off" と bfcache）を、live/ 以外で洗い出す（調査だけ。変わるのはログだけ。CHAT-1212-SRV-40 の出し直し） Chat-Ref: CHAT-1212-SRV-42 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 作業ブランチ: クラウドセッションで実行する。work/1212-srv を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」） 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1212-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
LVP が live/ で見つけた不具合（iPhone で検索欄に打って行を開き、ブラウザで戻ると、一覧は絞ったままなのに検索欄だけが空に見える、#759）と同じことが、ほかのページでも起きるかを洗い出す。直すかどうか・どう直すかを平野さんに伺う材料にする。ファイル（ログと docs/decisions のほか）は変えない。
決定（2026-12-12、平野さん）

* live/ 以外の同じ作りの欄の洗い出しと直しは SRV に渡す（LVP からの伝言による）
* live/ は CHAT-1212-LVP-118 でマージする版が正。live/ は変えない

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: CHAT-1212-SRV-40 は、着手中のコメントを書く先にした #759 が閉じていたため、着手前に止まった（チャット側の確かめ漏れ）。コメントを書く先を、サイト全体の直しの親 #734 に替えて出し直す。#759 は開き直さない。SRV-40 のログは無い（着手前に止まった）
* 原因（LVP の確かめ。mj-logs の logs/CHAT-1212-LVP-117.md）: iOS の WebKit は、bfcache から戻すとき `autocomplete="off"` の入力欄を空に戻す（input イベントは起きない）。ページの JS が読み込みのときにだけ URL の値を欄に入れていると、欄と一覧が食い違う。live/ は pageshow（`e.persisted`）で URL の値を欄と状態に入れ直し、WebKit の reset が pageshow の後に走るので setTimeout(0) で次のタスクに回して直した
* 洗い出しの対象（LVP が 2026-12-12 に cloudflare で grep した結果。実物で確かめ直す）:
   * 生成物: exam/・log/・ouka/players/・wrcr/players/・jwrc/players/・pro/・pro/compare/・title/・mtsuku/・saikyo/players/・saikyo/vs/・houou/players/・live/（live/ は除く）
   * 生成スクリプト: generate_calendar_page.py・generate_houou_pages.py・generate_saikyo_pages.py・generate_log_pages.py・generate_title_pages.py・generate_live_pages.py・scripts/lib/wayhome.py（帰り道・プロテスト・Mつく・女流勉強会）
   * calendar/ の選手の検索欄（LVP の受け持ち）も含めてよい
* 食い違いが起きるのは、欄の値を URL（q など）や状態に残し、戻ったときに一覧が絞られたまま戻るページだけ、という見込み（LVP の見立て。要確認）。URL にも状態にも残さないページは、欄も一覧も空に戻るので食い違わない
* 確かめ方: まず JS を読み、欄の値を URL・状態に残しているか、読み込みのときだけ欄に入れているかを表にする。Playwright の WebKit で、打つ → 行を開く → 戻る、を試せるか確かめる（bfcache が効かなければ、効かなかったことを書く）。iPhone の実機の確かめは平野さんに頼むので、見てほしいページと操作を書く
* 候補の部品を1つにまとめる #752（系列 SUG）とは別の件（候補ではなく検索欄の値の扱い）。ただし直し方が同じ部品に入るなら、#752 に寄せる案も出してよい
* CHAT-1211-SRV-37 で saikyo/players の最近見た選手に pageshow の読み直しを足した（CHAT-1212-SRV-41 で 2026-12-12 にマージ済み）。同じページの検索欄の扱いと重ならないかも見る

手順

1. work/1212-srv を用意する。対象のファイルを実物で grep し直し、LVP の一覧と食い違えばログに書く（止まらない）。#734 に着手中のコメントを書く（本文・状態・ラベルは変えない）。
2. ページごとに、欄の値の残し方（URL・状態・なし）、戻ったときの読み直しの有無、食い違いが起きる見込み、受け持ちの系列、直し方の案（live/ と同じ形でよいか）を表にする。Playwright の WebKit で試せたものは結果を書く。
3. `## 報告` の「判断が必要なこと」に、直すページの範囲と直す系列（SRV がまとめて直す・受け持ちの系列へ伝言する・#752 に寄せる）を、選択肢と推奨を添えて書く。iPhone で見てほしいページと操作も書く。ログを CLAUDE.md「ブランチ運用」の手順で cloudflare へ入れる。

止まる条件

* 「指示」欄の末尾がこの指示文の末尾と一致しない
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに報告する）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（ページごとの表は全件で書き、「略」にしない）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-42.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dd31f346）: https://github.com/retroeater/mj-logs/tree/main/guide/dd31f346

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/dd31f346/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/dd31f346.md
