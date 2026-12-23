# CHAT-1223-EKS-19

- 着手日時: 2026-12-23
- 対象issue: なし
- ブランチ: work/1223-eks
- 着手時HEAD: e6c5b078a5

## 指示

【Claude作成】Claude Code 向け指示：Safari に当たる WebKit で全種類のページを撮り、Chromium と違う崩れを洗い出して一覧にする（調べだけ。直さない）
Chat-Ref: CHAT-1223-EKS-19
マージ: 条件つき承認
貼る時機: いつでも（CHAT-1223-EKS-18 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。新しい work/1223-eks を使う（work/1221-eks はマージ済みで、続けて使わない）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
Safari に当たる WebKit（WebKitGTK）で、サイトの全種類のページを撮り、Chromium では出ず WebKit だけで出る崩れを洗い出して一覧にする。調べだけで、コード・生成物・配信設定は変えない。直すものは、一覧を平野さんが見てから別の指示で決める。
決定（2026-12-23、平野さん）

* 朝のチャット（OHA）の「全ページに及ぶ直し」の案20個のうち、案6（WebKit で全種類のページを撮り、崩れをまとめて見つけて直す）を進める（番号で選んだだけで、範囲・順番・直すものは決まっていない）

前提（チャット側。平野さんの決定ではない）

* きっかけ: #785 で、Chromium では 0 件の崩れ（見出しの丸い写真が次の行に回る）が、WebKit では 360px で 13 ページに出た（CHAT-1223-EKS-16。直しは CHAT-1223-EKS-18 でマージ済み、#785 は closed）
* チャット側の判断: 最初の1本は調べだけにする。見つけたものを直さず、issue も起こさない（起票するものは、一覧を平野さんが見てから決める）
* チャット側の判断: 見るのは「WebKit だけで起きるもの」に絞る。押せる大きさ・読み上げ・コントラストなど、どのブラウザでも同じに出るものは対象外（系列 UIX・ALY がアクセシビリティの機械点検と直しを受け持っている）。WebKit と Chromium の両方で出る崩れを見つけたら、直さず、数えず、「ついでに見つけたもの」として別の表に書く
* チャット側の判断: 合否の数値の条件は書かない。同じページ・同じ幅・同じ配色を両方のブラウザで測り、違いを並べる
* 範囲（チャット側の案。実物に合わせて Code が足し引きしてよい。足し引きは理由と一緒に報告に書く）:
   * ページ: docs/notes/static-generation.md「ページの一覧」の表の全部の行（型）から、行ごとに代表1枚と、名前・題・表の中身がいちばん長いページ1枚（探せる型だけ）。代表は docs/notes/perf-baseline.md「測り方」の「代表のページ」があればそれを使う。操作で出る面（絞り込みのシート・検索の候補・≡ のメニュー・AI に質問・並べ替え・タブの切り替え・行を開いた状態）は、その面を持つ型ごとに1つ、開いた状態も撮る。未公開のページ（noindex・メニュー未掲載）も型に数える
   * 幅: 360・390・430px。配色: 明るい・暗い。文字は 100%（200% は対象外。系列 ALY が見ている）
   * 見るもの: (1) 横のはみ出し（ページ全体の横スクロール、親からはみ出す要素）、(2) 折り返しの違い（同じ要素の行数・高さが WebKit と Chromium で違う）、(3) 重なり（文字・写真・ボタンどうし）、(4) 位置・大きさの違い（同じ要素の矩形が 4px 以上違う。字の幅の差で説明できるものは「字体の差」に分ける）、(5) WebKit だけ出ない・効かないもの（SVG・`position: sticky`・`backdrop-filter`・`scrollbar-gutter`・`text-wrap`・`:has()`・検索欄の ✕ など、目で見て分かるもの）
* 道具: WebKitGTK の入れ方と撮り方は docs/notes/cloud-sessions.md「WebKit（Safari 相当）で撮る」と `.claude/rules/webkit.md`。EKS-16〜18 で、同じ測り方を WebKitGTK と Chromium の両方に当てている（docs/logs/CHAT-1223-EKS-16.md・CHAT-1223-EKS-17.md の `## 経過`）。リポジトリに新しい依存は足さない
* 撮る相手は、作業ブランチを手元のサーバで配ったもの（`origin/cloudflare` と同じ中身）。本番へは巡回しない（本番でしか確かめられないものがあれば、UA に `mj-internal` を入れて、その分だけ）。外の画像（pbs.twimg.com・YouTube のサムネイル）は、読める場合と読めない場合で崩れ方が変わる部品に限って両方を見る
* GitHub Actions は使わない（再生成・ワークフローの手動実行をしない。12月の使用量が多いため。朝のチャットからの伝言）
* WebKitGTK は実機の Safari と字体（実機はヒラギノ）と版が違う。WebKitGTK で出た違いは「実機でも出るか」が未確認のまま残るので、実機で確かめる候補を報告に挙げる
* チャット側が実物で見たこと（`origin/cloudflare`、2026-12-23 15時台）: 「ページの一覧」の表は約30行。リポジトリの issue を「WebKit」で検索すると、全ページを WebKit で調べる issue は無い（#775・#785・#706・#759 は個別の不具合で closed）。docs/logs/ で WebKitGTK に触れるログは 20本余りあるが、どれも個別の直しの確かめで、全種類のページを通して調べたものは無い（要確認: 着手のときに、同じ目的の未マージの work/ ブランチと issue を確かめる）

手順

1. 対象を決める。 「ページの一覧」の表の行ごとに、撮るページ（代表・最長・開いた状態）を決め、表にしてログに書く（型・ページのパス・選んだ理由）。数が多すぎるとき（目安として 120 枚を超える）は、同じ生成スクリプト・同じ部品で組まれている型をまとめてよい（まとめた型と理由を書く）。
2. 両方のブラウザで測って撮る。 決めたページを、WebKitGTK と Chromium で、幅3つ×配色2つで開き、上の「見るもの」を機械で測る（要素の矩形・行数・はみ出しを同じ probe で取り、差を出す）。差が出た所と、差が無くても目で見て崩れている所は、両方のブラウザの画像を並べて残す。
3. 一覧にする。 見つけたものを1件ずつ、型・ページ・幅・配色・何が違うか・どの部品（CSS の規則・生成の関数）が原因と見られるか・影響するページ数の見込み・重さ（読めない・押せない／見た目が崩れる／気づきにくい）・実機で確かめるページ、の表にする。「字体の差だけ」「WebKitGTK だけで実機では出ない見込み（理由つき）」は別の表に分ける。同じ原因のものは1件にまとめる。画像は docs/logs/CHAT-1223-EKS-19/ に置く（多いときは、重い順に 30枚まで。残りは数だけ書く）。

止まる条件

* 同じ Chat-Ref のコミットがある、同じ目的（WebKit で全種類のページを調べる）の issue か未マージの work/ ブランチがある
* 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。表の行数・ログの本数の違いは止まらない）
* WebKitGTK が入らない・撮れない（Chromium だけで進めず、できた所までを書いて止まる）
* コード・生成物・配信設定・ガイド文書を変えないと進められない（変えるのは docs/logs/ のログと画像、docs/decisions/ の決定の記録だけ。測るためのスクリプトは scratchpad に置き、リポジトリに入れない。後の指示で使うなら docs/notes/cloud-sessions.md「作業ファイルの置き場所」のとおり）
* 読めない・押せない重さの崩れが、公開済みのページで見つかった（止まらずに最後まで調べ、報告の先頭に書く。直さない）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。撮ったページの数（型ごと）、見つけたものの表（重い順）、分けた表2つ（字体の差・実機では出ない見込み）、ついでに見つけたものの表、まとめた型・撮らなかった型と理由、実機で確かめる候補（ページのパスと見る点。URL は書かない）、画像のパスを書く
* マージは冒頭の「マージ:」の行のとおり（差は docs/logs/ と docs/decisions/ だけの見込み）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-19.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認
- 指示欄の末尾は、指示文の最後の行と一致
- 同じ Chat-Ref のコミットなし。`work/1223-eks` はローカルにもリモートにも無く、`origin/cloudflare`（e6c5b078a5）から作った
- 同じ目的の issue なし（REST の検索「WebKit」「Safari」。#706・#759・#775・#785 は個別の不具合で closed）。未マージの work/ ブランチ 11 本に、WebKit・Safari に触れるコミットなし

### 対象（158 の状態。型 42・ページ 111）
- 目安の 120 を超えるが、1条件が1〜2分で流れるので、まとめずに全部を測った
- 足したもの: 下へ送った状態（sticky の確かめ）、最強戦の選手の面、選手比較で2人を選んだ状態。引いたもの: `houou/leagues/`・`ouka/leagues/`（別のページへ移すだけ）、`saikyo_mens.html` などの廃止済みのページ

| 型 | 状態の数 | ページのパス（選んだ理由・開いた状態） |
|---|---|---|
| 静的 | 7 | `no-such-page`（代表）、`start/`（代表・2枚目のステップ・3枚目のステップ・4枚目のステップ・5枚目のステップ・推しを選ぶ欄に打つ） |
| このサイトについて | 1 | `about/`（代表） |
| カレンダー | 3 | `calendar/`（代表・行を開いたシート・選手の候補） |
| トップ | 4 | `/（トップ）`（代表・お気に入りあり・使い方を開く・もっと見る） |
| 共通ナビ | 3 | `about/`（≡ のメニュー・AI に質問・AI に質問の候補） |
| ログ | 3 | `log/`（代表・候補・利用条件を開く） |
| 良栄 | 2 | `r/`（代表・入った後） |
| 辞書 | 1 | `resource_dictionary.html`（代表） |
| 型D | 1 | `resource_efficiency.html`（代表） |
| 型A多列 | 3 | `rh_results.html`（代表）、`rh_results_detail.html`（代表・表を縦横に送る(sticky)） |
| 帰り道一覧 | 3 | `wayhome/`（代表・下へ送る(sticky の帯)・絞り込み） |
| 帰り道各話 | 2 | `wayhome/76OsWTSSnso.html`（代表）、`wayhome/kf3RaFtz8o8.html`（題が最長） |
| Mつく一覧 | 2 | `mtsuku/`（代表・下へ送る(sticky の帯)） |
| Mつく各話 | 2 | `mtsuku/_4goLG5hfCI.html`（代表）、`mtsuku/NJpTd5674gM.html`（題が最長） |
| 女流勉強会一覧 | 2 | `study/`（代表・下へ送る(sticky の帯)） |
| 女流勉強会各話 | 2 | `study/izEdhkeR_pY.html`（代表）、`study/WwQaITGAbaI.html`（題が最長） |
| プロテスト一覧 | 2 | `exam/`（代表・下へ送る(sticky の帯)） |
| プロテスト各話 | 2 | `exam/lGPjKHDAlzw.html`（代表）、`exam/bHrWitW4nCo.html`（題が最長） |
| 最強戦トップ | 1 | `saikyo/`（代表） |
| 最強戦年度 | 2 | `saikyo/2025/`（代表）、`saikyo/2026/`（題・中身が最大） |
| 最強戦対局 | 2 | `saikyo/2025/20250816.html`（代表）、`saikyo/2024/20241214.html`（卓が多い） |
| 最強戦卓 | 2 | `saikyo/2020/20200906-s1-b.html`（題が最長）、`saikyo/2024/20241214-s1-d.html`（中身が最大） |
| 最強戦対戦 | 3 | `saikyo/vs/`（代表・候補）、`saikyo/vs/?name=鈴木大介,近藤誠一`（2人を選んだ状態） |
| 最強戦年度別ほか | 7 | `saikyo/years/`（代表）、`saikyo/players/`（代表）、`saikyo/ranking/pass-rate/`（代表）、`saikyo/ranking/final/`（題が最長）、`saikyo/players/?name=鈴木大介`（選手を選んだ面）、`saikyo/players/?name=鈴木大介&view=division`（選手を選んだ面 division）、`saikyo/players/?name=鈴木大介&view=vs`（選手を選んだ面 vs） |
| タイトル戦 | 6 | `title/`（代表・候補・結果・絞り込みのシート）、`title/?q=佐々木寿人`（検索の結果・結果の行を開く）、`title/?year=2024`（年の切り替え） |
| タイトル戦大会 | 2 | `title/houou/`（代表）、`title/joryu-nihon-series/`（題が最長） |
| タイトル戦期 | 3 | `title/houou/42.html`（代表）、`title/joryu-nihon-series/2026.html`（題が最長）、`title/judan/39.html`（中身が最大） |
| 鳳凰戦 | 16 | `houou/`（代表）、`houou/players/`（代表・候補）、`houou/race/`（代表・期・リーグのシート）、`houou/ranking/total/`（代表）、`houou/ranking/round-plus-streak/`（題が最長）、`houou/players/?name=佐々木寿人`（選手の面 期別・期のカードを開く）、`houou/players/?name=佐々木寿人&view=total`（選手の面 total）、`houou/players/?name=佐々木寿人&view=league`（選手の面 league）、`houou/players/?name=佐々木寿人&view=division`（選手の面 division）、`houou/players/?name=江崎しんのすけ`（名前が最長）、`houou/forecast/`（代表・シート）、`houou/race/?term=42&league=A1`（通期のリーグ） |
| 女流桜花 | 12 | `ouka/`（代表）、`ouka/players/`（代表）、`ouka/race/`（代表・期・リーグのシート）、`ouka/ranking/total/`（代表）、`ouka/ranking/round-plus-streak/`（題が最長）、`ouka/players/?name=仲田加南`（選手の面 期別・期のカードを開く）、`ouka/players/?name=仲田加南&view=total`（選手の面 total）、`ouka/players/?name=仲田加南&view=league`（選手の面 league）、`ouka/players/?name=仲田加南&view=division`（選手の面 division）、`ouka/players/?name=安田麻里菜`（名前が最長） |
| WRC | 11 | `jwrc/`（代表）、`jwrc/players/`（代表）、`jwrc/race/`（代表・期・リーグのシート）、`jwrc/ranking/total/`（代表）、`jwrc/ranking/round-plus-streak/`（題が最長）、`jwrc/players/?name=石立岳大`（選手の面 期別・期のカードを開く）、`jwrc/players/?name=石立岳大&view=total`（選手の面 total）、`jwrc/players/?name=石立岳大&view=division`（選手の面 division）、`jwrc/players/?name=末続ヒロトシ`（名前が最長） |
| WRC-R | 11 | `wrcr/`（代表）、`wrcr/players/`（代表）、`wrcr/race/`（代表・期・リーグのシート）、`wrcr/ranking/total/`（代表）、`wrcr/ranking/round-plus-streak/`（題が最長）、`wrcr/players/?name=早川健太`（選手の面 期別・期のカードを開く）、`wrcr/players/?name=早川健太&view=total`（選手の面 total）、`wrcr/players/?name=早川健太&view=division`（選手の面 division）、`wrcr/players/?name=長谷川夏音`（名前が最長） |
| JPMLリーグ | 1 | `jpml/`（代表） |
| 連盟プロ | 6 | `pro/`（代表・下へ送る(見出しの sticky)・並べ替え・候補・絞り込みのシート・お気に入りあり） |
| 連盟プロ個別 | 6 | `pro/hisato.sasaki.22/`（代表・カレンダーに追加のシート）、`pro/satoshi.oda.21/`（中央の大きさ・★ を付けた直後）、`pro/a-ji.skull-reaper.27/`（名前が最長）、`pro/daisuke.suzuki.39/`（中身が最大） |
| 選手比較 | 2 | `pro/compare/`（代表）、`pro/compare/?a=hisato.sasaki.22&b=a-ji.skull-reaper.27`（2人を選んだ状態(長い名前)） |
| X のランキング | 3 | `pro/sns/`（代表）、`pro/sns/joined/`（中身が最大）、`pro/sns/office/`（所属別） |
| 推しの1年 | 2 | `pro/kaori.shimizu.13/2026/`（代表）、`pro/chomenosuke.uto.42/2026/`（名前が最長） |
| 放送対局 | 6 | `live/`（代表・候補・絞り込みのシート・下へ送る）、`live/?q=鳳凰戦`（検索の結果）、`live/?player=佐々木寿人`（人で絞る） |
| 放送対局 戦 | 2 | `live/houou/`（代表）、`live/joryu-nihon-series/`（題が最長） |
| 放送対局 期 | 2 | `live/houou/42.html`（代表）、`live/gpmax/13.html`（中身が最大） |
| 放送対局 回 | 2 | `live/joryu-nihon-series/2024/q.html`（中身が最大）、`live/gpmax/13/pq-b-f.html`（題が最長） |
| 今日の一問 | 3 | `quiz/`（代表・候補）、`quiz/2026-12-20/`（日ごとのページ） |

### 測り方
- WebKitGTK 2.52.6と Playwright の Chromium。どちらも高さ 844px、幅 360・390・430、明るい・暗い
- 手元のサーバ（scratchpad）が作業ツリーを配る。外の画像は1度だけ取って手元から返す。画像が全部読めない版も用意した
- probe は両方で同じ: 見えている要素ごとに、矩形・行数・字の幅・中身のはみ出し。DOM の位置で突き合わせ、子の違いで説明できる違いは親から外す
- Chromium は `isMobile`（重なるスクロールバー）で測る。付けないと `scrollbar-gutter` の分の 15px が動画系のページで空き、両方の差に見える（最初に踏んだ）
- 字の差の切り分け: 素のままでは、WebKitGTK が英数字に Inter を、Chromium が別の書体を選び、英数字の幅が約1割違う。さらに WebKitGTK は 11〜16px の字の幅を整数に丸める（13px の数字が 8.43 → 8px）。
  サーバが両方に同じ書体ファイル（英数字は Inter、日本語は IPA ゴシック）を配り、WebKitGTK の `gtk-xft-hinting` を 0 にすると、字の幅が小数第1位まで一致する。この条件で残る違いだけを「WebKit の違い」とし、素の条件だけで出る違いを「字体の差」とする

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 25f9fa35）: https://github.com/retroeater/mj-logs/tree/main/guide/25f9fa35

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/25f9fa35/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9e7e33f8.md
