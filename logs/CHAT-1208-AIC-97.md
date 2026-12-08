# CHAT-1208-AIC-97

- 着手日時: 2026-12-08
- 対象issue: なし
- ブランチ: work/1208-aic-seatrows
- 着手時HEAD: 92c0519c18

## 指示

【Claude作成】Claude Code 向け指示：「鳳凰」タブ（と女流桜花のタブ）に欠けている「鳳凰位」「桜花」として迎えた期の行を洗い出し、平野さんが貼る行の一覧を作る（調べだけ） Chat-Ref: CHAT-1208-AIC-97 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい〈調査だけの指示。変えてよいのは docs/logs と docs/decisions だけ〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1208-aic-seatrows を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1208-aic-seatrows の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1208-aic-seatrows を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない） 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
「鳳凰」タブの「鳳凰位」の行（鳳凰位として迎えた期。リーグ戦には出ていない）は、平野さんの見立てでは第22期以降しか入っていない。AI 検索の答え（CHAT-1208-AIC-94 の最初の文）や houou/ の個人成績が、それより前の迎えた期を欠いたまま出ている（例: 阿部孝則は第19・20・21期の鳳凰位だが、迎えた期の行は第22期だけ）。欠けている行をすべて洗い出し、平野さんがシートへ貼れる形の一覧を作る。シートには書かない。
決定（2026-12-08、平野さん）

* 「鳳凰」タブに欠けている、鳳凰位として迎えた期の行を、阿部孝則に限らずすべて補う（平野さんがシートに貼る）。何を補うかは「タイトル」（タイトル戦の記録）を参照して決める
* この指示では洗い出しと貼る行の一覧づくりだけを行い、シートには書かない

前提（チャット側。平野さんの決定ではない）

* 「鳳凰」タブの「鳳凰位」の行は、獲った期の次の期の行（例: 吉田直は第35期に獲り、第36期の行が「鳳凰位」）。鳳凰位を獲った期の正は `title/search.json`（`generate_title_pages.py` の生成物、元は「タイトル」のシート）（docs/notes/ask-worker.md「データ（data.json）」）
* 次の期にリーグ戦に出ている（その期に成績の行がある）人は、迎えた期の行が要らない見込み（鳳凰戦の初期の形など、迎えた期の扱いが今と違う期があるかもしれない。docs/notes/houou-top.md・docs/decisions/houou.md を読み、決まりが見つからない期は推測で埋めず「判断が必要なこと」に書く）
* 女流桜花（「桜花」の行、ouka/）にも同じ欠けがあるかを同じ形で見る（CHAT-1208-AIC-94 の対象に清水香織がいる）。WRC リーグ・WRC-R・最強戦には迎えた期の行が無い（docs/notes/ask-worker.md の表）ので対象外
* 引退・退会した人も対象に含める（タイトルの記録は公の事実なので、名前・期をログに書いてよい。在籍の有無など氏名と結びつく属性の一覧は書かない）
* シートは生成と同じ経路で読む（docs/notes/sheet-instructions.md、docs/notes/static-generation.md「シートの読み方」）

手順

1. 鳳凰位・女流桜花を獲った期の一覧（期・名前）を、生成と同じ経路で読む。「鳳凰」タブと女流桜花のタブの、「鳳凰位」「桜花」の行の一覧（期・名前）と、各期にリーグ戦の行がある人の一覧を読む。それぞれの行数をログに書く
2. 「獲った期の次の期」に、その人の「鳳凰位」「桜花」の行もリーグ戦の行も無いものを、欠けている行として洗い出す（次の期がまだ始まっていない・データの最後の期より後の期は除き、除いた理由を書く）。あわせて、「鳳凰位」「桜花」の行があるのに獲った期の記録と合わないもの（獲っていない人・期のずれ）も書く
3. 欠けている行を、平野さんがそのまま貼れる表にしてログの `## 経過` に書く: 列はシートの列の順（見出しの名前で書く。値の入らない列は空と書く）、行は期の古い順。今ある「鳳凰位」「桜花」の行（例: 阿部孝則の第22期）の値の形にそろえる。どのタブのどの位置に足すか（末尾でよいか、並びに決まりがあるか）と、貼った後の「鳳凰位」「桜花」の行の数を書く。貼った後に生成が止まる・houou/・ouka/ の表示が変わるところ（個人成績の期の行・順位変動など）を、生成のコードで見込んで書く。決まりが見つからない期・合わない行は「判断が必要なこと」に書く。上の「決定」を docs/decisions の分野のファイルに記録する

止まる条件

* シートを生成と同じ経路で読めない、または読み直すたびに行数が変わる（件数を書いて止まる）
* 前提の事実が実物と食い違い、どちらが正かで洗い出しの範囲が変わる（範囲が変わらないものは止まらず、ログに書いて進める）
* 差分が docs/logs と docs/decisions の外に出る
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1208-AIC-97.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 30b39054）: https://github.com/retroeater/mj-logs/tree/main/guide/30b39054

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/30b39054/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/fee69778.md
