# CHAT-1203-PRP-52

- 着手日時: 2026-12-03
- 対象issue: #641
- ブランチ: work/1203-prp
- 着手時HEAD: ddadbcc64

## 指示

【Claude作成】Claude Code 向け指示：pro/ の公開のブランチの中身と残りの作業を「第1弾／第2弾／公開の段／別のブランチ」に振り分ける案と、切り離せるかの調べ（調べだけ。変わるのはログだけ） Chat-Ref: CHAT-1203-PRP-52 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1203-prp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1203-prp を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1203-prp origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる。 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
pro/ の公開（#641）を2段に分けて進めるため、公開のブランチ work/1101-prp-pub の中身と残りの作業を振り分ける案を作り、平野さんが1件ずつ決める材料にする。コード・生成物・issue の本文は変えない（ログだけ）。公開のブランチには push しない。
決定（2026-12-03、平野さん。docs/decisions/pros.md の CHAT-1203-PRP-50 の節が正）

* 公開は2段に分ける。第1弾＝公開状態にせずに今すぐ入れられる変更、第2弾＝平野さんの手作業などが要る変更。第2弾が済んでから公開する。公開の後に P1（転送の Worker）→ 旧ページの退役（#645）→ 告知動画
* pro/ の公開に固有でないもの（#668・#330・#257/#139・「最近見た選手」のキーの統一と鳳凰戦の引っ越し・#696）は、cloudflare から分けた別のブランチで、公開を待たずに入れる
* #696 は CHAT-1203-LVP-75 と TTL の作業が本番に入ってから別のブランチで着手する
* 公開のマージの指示とは別に、差分全体のレビューだけの指示を先に出す

前提（チャット側。平野さんの決定ではない）

* 4つの区分の意味（チャット側の案。合わなければ区分を足す・分けて報告してよい）:
   * 第1弾: pro/ が noindex・未公開のまま cloudflare に入れて、利用者に何も見えない（または見えても困らない）変更
   * 第2弾: 平野さんの手作業（シートの直し・iPhone での確かめ・外部の設定など）か判断が済むまで入れられない変更
   * 公開の段: 入れると pro/ が公開になる・利用者に見える変更（noindex を外す・ナビ・サイトマップ・`llms.txt`・AI 検索のカードの行き先・旧ページからの転送・`playerUrl()` や title/ の優勝者の行き先の切り替えなど。要確認）
   * 別のブランチ: 上の決定の「公開に固有でないもの」
* 2026-12-03 14:00 時点のチャット側の見立て（要確認）: 公開のブランチは cloudflare より 247 コミット先・6 コミット後ろ、変更ファイルは 300 を超える。PRP-37〜39・41〜46・48・49 が載っている。差分全体のレビューが済んでいないコミットとして a84986e11・3de9e8846・2bae40d82・d166e869e・0b323c0a2 がある
* 残りの作業（まだ入っていないもの。決定の正は docs/decisions/pros.md の CHAT-1203-PRP-48〜50 の節。実物と食い違えばそちらに従い、食い違いをログに書く）:
   * 301 を `_redirects` に戻し、転送の Worker の分岐（abb0b3882）を外す
   * 役職を「役職」シートの値のまま出す
   * 「順位を見る」をランキングの表に載っている選手だけに／ISBN の13桁の検査／検索の照合の規則（`assets/league.js` と `assets/pro.js`）を1か所に
   * 年表を見本1の形に
   * #695 の pro/ 側（案 D。LVP-75 が cloudflare に入ってから）
   * 楽天の書籍データの週1回の取り直し（入っているか・どこまでかを確かめる）
* 振り分けは案で、決めるのは平野さん。コミットを動かす（cherry-pick・revert・ブランチを作る）のは次の指示で行う
* 選手の名前と役職を結び付けた一覧はログに書かない

手順

1. 振り分けの表を作る。`git log --oneline origin/cloudflare..origin/work/1101-prp-pub`（merge は除く）の全コミットと上の「残りの作業」を1行ずつ、区分（第1弾／第2弾／公開の段／別のブランチ）・理由・関係する issue・触るファイルの表にする（全件。略さない）。1つのコミットに区分の違う変更が混ざっていれば、そのことと分けられるか（ファイル単位か、ファイルの中で混ざるか）を書く。「別のブランチ」の行には、cloudflare から分けたブランチへ移す案（cherry-pick できるか・衝突の見込み・公開のブランチ側をどうするか）を書く。レビュー未済の5コミットがどの区分に入るかも書く。あわせて `git branch -r --no-merged origin/cloudflare` の各ブランチのうち、この表のファイルと重なるもの（LVP-75・TTL を含む）と、LVP-75・TTL が cloudflare に入ったかを書く
2. 「公開の段」と「第1弾」を分けられるかを調べる: (a) 公開の段のコミット・変更を取り除いた形で、残りを未公開のまま cloudflare に入れられるか（取り除く方法の案と、残る依存）(b) その形で入れたとき利用者に見えるものの一覧（ほかのページから pro/ へのリンク、ナビ、サイトマップ・`llms.txt`・`robots`、AI 検索の答えとカード、`search.json` など。見える・見えない・判断が要るの3つで）。生成コード・テンプレートを読んで、関数名と行番号を添える。プレビューの生成は動かさない
3. .ics の配信の上限: Cloudflare の公式の文書で、このサイトの配信の形（Workers の静的アセット。`docs/notes/cloudflare.md` で確かめる）で配信できるファイル数の上限を調べ、URL を書く。cloudflare と公開のブランチで、配信されるファイル数（`.assetsignore` などで除くものを除いた数、うち `.ics` の数）を数え、上限との差を書く。上限が契約のプランで違うなら、今のプランが分かる場所を書く（分からなければ「未確認」）

止まる条件

* docs/decisions/pros.md の CHAT-1203-PRP-50 の節が公開のブランチに無い、または上の「決定」と食い違う
* origin/work/1101-prp-pub がリモートに無い
* 対象の issue（#641）に他セッションの着手中コメントがある（そのときもログだけの調べは進め、報告に書く）
* ログのほかに変更が要ると分かった（変えずに報告する）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。表は `## 経過` に全件で書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1203-PRP-52.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 05331f7f）: https://github.com/retroeater/mj-logs/tree/main/guide/05331f7f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/05331f7f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/ddadbcc6.md
