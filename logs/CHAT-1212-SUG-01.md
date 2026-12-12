# CHAT-1212-SUG-01

- 着手日時: 2026-12-12
- 対象issue: #752
- ブランチ: work/1212-sug
- 着手時HEAD: dd31f34

## 指示

【Claude作成】Claude Code 向け指示：候補（サジェスト）の部品を1つにまとめる前に、今ある候補の部品を全部洗い出し、まとめ方の設計案と移す順を出す（調査だけ。#752） Chat-Ref: CHAT-1212-SUG-01 マージ: ドキュメントのみ（ログ）なので cloudflare へ入れてよい 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1212-sug の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1212-sug を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトの各ページに写して作られた候補（サジェスト）の部品を1つにまとめるため（#752）、今ある候補の部品を全部洗い出し、まとめ方の設計案・差の解き方・移す順を出す。この指示ではコードを変えない（変えるのはログと docs/decisions だけ）。
決定（平野さん。docs/decisions/site-review.md の「2026-12-11（CHAT-1211-SRV-33）」「2026-12-11（CHAT-1211-SRV-34）」の節）

* 候補の部品を1つにまとめる issue（#752）を起こし、受け持ちは系列 SUG とする（SRV-32 の防ぐ案 P5 を採る）
* 部品を写したために生まれた差（CHAT-1211-SRV-32 の (b) の13・29〜33。変換を取り消す Esc で欄が空になる・閉じる／鳳凰戦の選手の検索で旧名が引けない／「戻る」で最近見た選手の一覧が古いまま残る／Esc・1件のときの Enter・Tab の回り方の違い／消すボタンを押す間に欄を離れない手当の有無）は、系列ごとには直さず、まとめる中で消す
* ナビの AI 検索と houou 系（SRV-32 の (b)13・25・29・32）は、#752 の中で扱う
* Esc と ↑↓ の動きを揃えるかは、SRV-32 の判断9 と同じ件として #752 で扱う
* iPhone の実機の切り分け（SRV-32 の見立て (a)〈変換中に押すと確定の input で候補の行が作り直され、押したことが捨てられる〉）は外した。見立て (a) は #752 の確かめの観点にとどめる

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: 大きな変更なので、最初の指示は調べと設計案だけにし、移す作業は平野さんの答えの後に分けて出す
* 洗い出しの元は CHAT-1211-SRV-32 のログの `## 経過`「③」の表と `## 報告` の (b) の表（24〜33）。ただしその後に次がマージされ、候補の部品が変わっている（要確認。手順1で実物と突き合わせる）:
   * SRV-36（候補の見た目。`.mj-houou-suggest`・`.mj-log-suggest`・選んだ行の地・`.mj-saikyo-n-suggest`）
   * SRV-41（SRV-37 の検索の中身。saikyo/vs の読み、saikyo.js の最近見た選手の読み直し、動画の一覧の照合）
   * LVP-108〜LVP-119（live/ のタイトル戦の候補・候補の件数・↑↓・pageshow など。#751・#755・#759）
   * PRP の pro/ の直し（docs/decisions/pros.md の 2026-12-11〜12 の節。検索の重さの本当の原因〈ページ全体の描き直し・league.js の候補の描き直し・索引の読み込み〉は #752 の進み具合を見てから扱う、と決めてある）
* SRV-32 の表の行番号の多くはサブエージェントの読みで、確かめられていない（SRV-32 の `## 報告`「未確認の項目」）。この指示の表は実物で確かめた行番号で書く
* 候補の動きに関わる既決（チャット側が見つけたもの。ほかにもありうる）。まとめると、ページによってはこれと違う動きになるので、設計案では食い違いを明示する:
   * docs/decisions/live.md（LVP-84）: 候補を選ばずに Enter を押したときは全文検索のまま（候補が1件でも Enter だけでは選ばない）
   * docs/decisions/live.md（LVP-108〜110）: タイトル戦の候補を人名の候補より上に出す。候補の右端の件数は、絞り込みを掛けた後の数にする
   * docs/decisions/saikyo.md（HTH-08 の仮置きの確定）: saikyo/vs の「変更」は Esc・欄の外へ移る・外を押すの3つで元に戻る。検索欄の Tab・Enter・Shift+Tab の操作は残す
   * docs/decisions/pros.md: 入力欄を押したときに最近見た選手・お気に入りを候補の先頭に出す動きは残す（pro/compare）
   * docs/decisions/houou.md: 検索の候補の左端に X の画像を出す。WRC・WRC-R の候補の右端の文言
* 未マージの作業ブランチのうち、候補の部品と同じファイルに触れていそうなもの（チャット側が mj-logs から見たもの。要確認）: work/1212-tsf（CHAT-1212-TSF-04、title/ の検索の読み・ローマ字と結果の件数の上限。title.js・search_match.js・saikyo.js に触れる）。この指示はコードを変えないので止まらないが、設計案の「移す順」には入れる
* 確かめの観点は docs/instruction-template.md の入力の部品の行（ひらがな・変換中・指〈touch〉・絞り込みとの組み合わせ・遅い端末〈CPU を落とした計測〉。iPhone の実機は平野さんに見てもらうページと操作を書く）

手順

1. 着手前の確かめ（どれも食い違えば止まる、ではなく、食い違いをログに書いて進める。止まるのは「止まる条件」に当たったときだけ）:
   * #752 の本文・コメント・状態を読む（Open で、他のセッションの着手中のコメントが無いこと）。#752 に着手中のコメントを書く（本文・状態・ラベルは変えない）
   * 同じ論点の issue を、クローズ済みとコメントを含めて検索する（検索語の例: 候補・サジェスト・suggest・combobox・listbox・最近見た選手・Esc）。見つかった issue を番号と題で表にする
   * `git branch -r --no-merged origin/cloudflare` の各ブランチについて、cloudflare との差に手順2 で見つけた候補の部品のファイル（JS・CSS・生成スクリプト・テスト）が入っているかを表にする（ブランチ・ファイル・最後のコミットの Chat-Ref）
   * docs/decisions/ 全体を、候補・サジェスト・Esc・Enter・↑↓・最近見た選手・お気に入り の語で検索し、候補の動きを決めた行を、ファイルと節の見出しで表にする（上の「前提」の既決の一覧と突き合わせ、増えたもの・違うものを書く）
2. 今の候補の部品の棚卸し（読むだけ。読むだけのサブエージェントに分けてよいが、表の各行のファイル:行は自分で開いて確かめ、確かめていない行には印を付ける）:
   * `git grep` で、候補の部品を全部見つける（例: `role="listbox"`・`role="option"`・`aria-activedescendant`・`aria-autocomplete`・`suggest` の付くクラスや関数）。SRV-32 の10か所（live.js・league.js〈pro/ のトップ・houou 系 players/〉・pro/compare・saikyo.js〈saikyo/players・saikyo/vs〉・title.js〈最近見た選手〉・top_ask.js〈ナビの AI 検索〉・nav.js・log.js・calendar.js）のほかにあれば足す
   * 部品ごとに次を1つの表にする（列は増やしてよい）: ページ／ファイル:行／候補の要素（li・a・button）／データと索引の出どころ／照合（正規化・かなの読み・ローマ字・旧名）／出す条件（フォーカス）／閉じ方／input ごとに作り直すか／変換中の扱い（isComposing・keyCode 229）／↑↓・Enter・1件のときの Enter・Esc（変換を取り消す Esc を含む）・Tab／選んだときの動き（移る・絞る・欄に入れる）／最近見た選手・お気に入り／pageshow の読み直し／消すボタンの手当／aria／CSS のクラス／テストの有無／受け持ちの系列（最後に変えた Chat-Ref）
   * SRV-32 の (b) の13・24〜33 の各行が今も残っているか（直った・残る・形が変わった）を、行の番号ごとに書く
   * 打つたびの重さの今の値を、SRV-32 の `## 経過`「②」と同じ測り方（本番、ヘッドレス Chromium、390×844・hasTouch、CPU 6倍遅く、1文字ずつ 400ms おき、50ms 超のフレーム）で、候補のあるページごとに測る（打つ文字は SRV-32 と同じ「佐」「2」と、ひらがな1語）。まとめた後に同じ測り方で比べる基準にする
3. 設計案をログの `## 報告`「判断が必要なこと」に書く（コードは書かない）:
   * 共通の部品の形: 置き場所とファイル名の案、ページごとに差すもの（データ・照合・選んだときの動き・行の描き方・最近見た選手）と、部品の中に固定するもの（キー操作・閉じ方・変換中の扱い・aria・pageshow・消すボタンの手当）。WAI-ARIA の combobox の形に寄せるかどうかも書く。部品の作りが見立て (a)（変換中に押すと行が作り直される）をどう避けるかも書く
   * 差の解き方: 手順2 の表で部品ごとに違う動き（Esc・1件のときの Enter・Tab・閉じ方・出す条件・最近見た選手の扱い など）を1件ずつ並べ、揃える先の案（案A／案B…）と推奨・理由を書く。既決（手順1 の表）と食い違う案には、置き換える既決のファイルと節を添える
   * 移す順と指示の分け方: 1本の指示は3項目程度まで。各ページの受け持ちの系列と、手順1 の未マージのブランチとの重なりを見て、先に移すページの順と理由を書く。各段のマージ前の確かめ（instruction-template の入力の部品の観点、手順2 の重さの測り方での前後の比較、テストの置き場所）と、平野さんに iPhone で見てもらうページと操作を書く
   * 部品を写さないための検査（例: 候補の部品の作りがほかのファイルに再び書かれたら落ちるテスト）の要否の案

止まる条件

* #752 が閉じている、または他のセッションの着手中のコメントがある
* 同じ論点の open issue があり、#752 と受け持ちが重なる（番号と題を報告に書いて止まる）
* ログと docs/decisions のほかのファイルを変える必要が出た（変えずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（表は全件で書き、略さない）
* #752 に、ログへのリンクと判断待ちのコメントを書く（本文・状態・ラベルは変えない）
* マージは冒頭の「マージ:」の行のとおり（ログと docs/decisions だけを cloudflare へ入れる）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SUG-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子の確認: `CHAT-[0-9]{4}-SUG-` のコミット・`docs/logs/CHAT-*-SUG-*.md` の追加は全ブランチで0件。同じ Chat-Ref のコミットも0件
- work/1212-sug はローカル・リモートとも無し。`git checkout -b work/1212-sug origin/cloudflare` で用意（origin/cloudflare = dd31f34）
- #752: state=open、コメント0件
- 0. 指示欄の末尾は「不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。」で、指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）

## 報告

- 状態: 対応中
- ブランチ: work/1212-sug
- ログ: https://github.com/retroeater/mj/blob/work/1212-sug/docs/logs/CHAT-1212-SUG-01.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1212-sug
- 確認用URL: なし
- マージ:
- issue: #752
- 判断が必要なこと:
- 未確認の項目:
- エラー:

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
