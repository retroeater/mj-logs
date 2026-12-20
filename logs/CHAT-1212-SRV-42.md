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

## 経過

### 0. 着手前の確認

- 「指示」欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットは無し。冒頭の雛形の行（Chat-Ref・マージ・作業ブランチ・片付け・貼る時機・共通手順）に欠けは無い（指示文では改行が詰まって1行に並んでいるが、行の名前はすべてある）
- #734 は open（着手中のコメント issuecomment-7653013351）。#759 は閉じたまま（触っていない）
- work/1212-srv はローカル・リモートとも無かったので `git checkout -b work/1212-srv origin/cloudflare` で作った。ログ先行の push は 79fb41bb62
- CHAT-1212-SRV-40 は着手前に止まった（ログもコミットも無い）

### 1. 対象の洗い出し（実物の grep）

`grep -rl 'autocomplete="off"'`（生成物の HTML）、`grep -l autocomplete scripts/*.py scripts/lib/*.py`、`grep -l autocomplete assets/*.js`。

LVP の一覧との食い違い（止まらず書く）:

- LVP の一覧に無く、実物にあるもの: houou/forecast/（`#houou_search`）・wayhome/・study/（`#info_filter`。LVP は生成スクリプト scripts/lib/wayhome.py としてだけ挙げていた）・calendar/（`#cal_players_q`。前提で「含めてよい」とされたもの）
- JS で欄を作るもの: assets/nav.js が全ページの共通ナビの「AI に質問」の欄に `autocomplete = 'off'` を付ける（top_ask.js が動かす）。assets/pro.js は比較ページの欄に aria-autocomplete だけ（autocomplete="off" は生成物の側）
- 生成スクリプトは LVP の一覧と同じ7本（generate_calendar_page.py・generate_houou_pages.py・generate_live_pages.py・generate_log_pages.py・generate_saikyo_pages.py・generate_title_pages.py・scripts/lib/wayhome.py）
- 手書きの HTML とサイトのトップ（index.html）には autocomplete="off" の欄は無い

### 2. 見立ての確かめ

前提の見立て（「URL にも状態にも残さないページは、欄も一覧も空に戻るので食い違わない」）は、実物と合わなかった。bfcache は DOM ごと残すので、打った語で一覧を絞る（カードを hidden にする・結果を描く）ページは、URL に語を書かなくても、戻ったときに絞った表示のまま残る。食い違わないのは、欄の値が表示を決めないページだけ（選んだ値を欄ではなくカードに出す saikyo/vs/・pro/compare/）。

### 3. Playwright での確かめ

- WebKit: この環境には Playwright の WebKit が入っていない（/opt/pw-browsers は chromium だけ。`playwright install` は使わない決まり）。WebKit では試せなかった
- 代わりに、Chromium（390×844・touch、作業ツリーを 127.0.0.1 で配る、外のホストは止める）で WebKit の bfcache の戻りをまねた。打つ（または ?name= で開く）→ 欄を空にする処理を先に予約（setTimeout 0）→ pageshow（persisted）を送る。WebKit の reset が pageshow の前に予約され後に走る順（LVP-117）に合わせた。input イベントは送らない。そのうえで、本文の文字列が、打つ前・打った後のどちらと同じかを比べた
- 対照の live/（LVP-118 で直した版）は欄が「勝又」に戻った。まねる方法で、直したページと直していないページを見分けられる

| ページ | 打った語（開き方） | 戻った後の欄 | 戻った後の表示 |
|---|---|---|---|
| live/（対照） | 勝又 | 勝又（戻る） | 絞った表示のまま（欄と合う） |
| pro/ | 勝又 | 空 | 絞った表示のまま（本文 16,094字 → 119字のまま） |
| title/ | 勝又 | 空 | 絞った表示のまま |
| log/ | 新宿 | 空 | 絞った表示のまま |
| wayhome/ | おがわ | 空 | 絞った表示のまま |
| exam/ | しらとり | 空 | 絞った表示のまま |
| mtsuku/ | うおたに | 空 | 絞った表示のまま |
| mtsuku/?name=うおたに | （URL で開く） | 空 | 絞った表示のまま |
| study/ | あくつ | 空 | 絞った表示のまま |
| calendar/ | 勝又 | 空 | 絞った表示（検索の行）のまま |
| houou/players/?name=（最新の鳳凰位） | （URL で開く） | 空 | 選手の成績のまま |
| ouka/players/?name=（最新の優勝者） | （URL で開く） | 空 | 選手の成績のまま |
| jwrc/players/?name=（同） | （URL で開く） | 空 | 選手の成績のまま |
| wrcr/players/?name=（同） | （URL で開く） | 空 | 選手の成績のまま |
| saikyo/players/?name=勝又健志 | （URL で開く） | 空 | 選手の成績のまま |
| saikyo/vs/?name=勝又健志 | （URL で開く） | 空（もとから空。選んだ選手はカードに出る） | 変わらない（食い違いなし） |
| houou/forecast/ | 勝又 | 空 | 表は欄の語で絞っていない（候補は欄を出ると閉じる） |

- ページのエラー: なし
- まねた確かめなので、iOS の実機での見え方は平野さんに見てもらう（`## 報告` の「判断が必要なこと」）

### 4. ページごとの表（全件）

「残し方」は、欄の値（または欄に出す名前）を残す場所。「戻ったときの読み直し」は、`pageshow` で欄を入れ直す処理の有無。

| ページ | JS（欄の扱い） | 残し方 | 戻ったときの読み直し | 食い違いの見込み | 受け持ちの系列 | 直し方の案 |
|---|---|---|---|---|---|---|
| pro/ | assets/pro.js（initTop: ?q= を replaceState で書き、読み込みのときだけ欄に入れて input を送る）と assets/league.js の createSearch（候補・✕） | URL（?q=）と表の行の hidden | pageshow はあるが★と最近見た選手だけ（欄は入れ直さない） | 起きる（表は絞ったまま、欄は空・✕ も残る） | PRO | live/ と同じ形: pageshow（persisted）で setTimeout(0) に回し、?q= を欄に入れ直して input を送る（league.js の ✕ も合う） |
| pro/compare/ | assets/pro.js（initCompare: ?a=&b= を書く。選んだ側はカード、選んでいない側だけ欄） | URL（?a=&b=） | なし | ほぼ起きない（選んだ選手は欄に出さない。選ぶ前に打った途中の語が消え、✕ だけ残ることがある） | PRO | 直さない（または戻ったときに ✕ を欄に合わせるだけ） |
| title/ | assets/title.js（?q=・?name= を読み込みのときだけ欄に入れる。打った語は URL に書かない） | 結果の DOM（打った語は URL に残さない） | pageshow はあるが★の絞り込みだけ | 起きる | TRP | 打った語を変数に持ち、pageshow で setTimeout(0) に回して欄へ戻す（または ?q= を replaceState で書く形に揃えて URL から戻す） |
| log/ | assets/log.js（state.query を ?q= 相当で replaceState、読み込みのときだけ欄に入れる） | URL と state | なし | 起きる | LGN | live/ と同じ形（URL から state と欄を入れ直して render） |
| wayhome/（帰り道） | video_wayhome.js（打つたびにカードを hidden。URL に書かない） | カードの hidden | なし | 起きる | WHS | pageshow で setTimeout(0) に回し、最後に絞った語を欄へ戻す（4つの一覧は同じ JS なので1か所で直る） |
| exam/（プロテスト） | video_wayhome.js | カードの hidden | なし | 起きる | WHS（動画の一覧） | 同上（1か所） |
| mtsuku/（Mつく） | video_wayhome.js（?name= を読み込みのときだけ欄に入れる） | カードの hidden（?name= で開いたときは URL も） | なし | 起きる | WHS（動画の一覧） | 同上（1か所） |
| study/（女流勉強会） | video_wayhome.js | カードの hidden | なし | 起きる | JBK（ページ）・WHS（共通の JS） | 同上（1か所） |
| calendar/ | assets/calendar.js（打つと選手の行を描く。URL に書かない） | 行の DOM | pageshow で refresh() するが、その時点では欄にまだ語が残っている（WebKit が空にするのは pageshow の後）ので何もしない | 起きる（行から別ページへ移ることは少なく、ナビで移って戻るとき） | LVP | pageshow の処理を setTimeout(0) に回し、語を欄へ戻す（または空になった欄に合わせて render） |
| houou/players/ | assets/league.js（initPlayers: ?name= を書き、選んだ選手の名前を欄に入れる） | URL（?name=）と結果の DOM | なし | 起きる（選手の成績のまま、欄は空・✕ は残る） | houou 系（league.js） | pageshow で setTimeout(0) に回し、表示中の選手の名前を欄へ戻す（search.show(shown)）。4大会は同じ JS なので1か所で直る |
| ouka/players/ | assets/league.js | 同上 | なし | 起きる | houou 系（league.js） | 同上（1か所） |
| jwrc/players/ | assets/league.js | 同上 | なし | 起きる | houou 系（league.js） | 同上（1か所） |
| wrcr/players/ | assets/league.js | 同上 | なし | 起きる | houou 系（league.js） | 同上（1か所） |
| saikyo/players/ | assets/saikyo.js（?name= を書き、選んだ選手の名前を欄に入れる） | URL（?name=）と結果の DOM | SRV-37 で足した pageshow は最近見た選手だけ（選手を出しておらず欄が空のとき）。欄は入れ直さない | 起きる | 最強戦（HTH・SKD・SKP）。SRV-37 で SRV が直した | 表示中の選手の名前を欄へ戻す処理を同じ pageshow に足し、全体を setTimeout(0) に回す（SRV-37 の pinned() の判定も WebKit が欄を空にした後に見るほうが正しい。欄に途中の語があったときに最近見た選手を出せない） |
| saikyo/vs/ | assets/saikyo.js（?name=A,B。選んだ側はカード） | URL | なし | ほぼ起きない（選んだ選手は欄に出さない） | 最強戦 | 直さない |
| houou/forecast/ | assets/league.js の createSearch（選ぶと mj:forecast-name を送るだけ）と houou_forecast.js | 欄の値は表示を決めない（選んだ選手は表と「期・リーグ」の一覧に出る） | なし | 小さい（選ぶ前に打った語が消えるだけ） | houou 系 | 直さない |
| 全ページの共通ナビ「AI に質問」 | assets/nav.js が欄を作り、top_ask.js が動かす | 答えの DOM | なし | 起きうる（答えを出したまま、質問の欄だけ空になる。答えのリンクから移って戻るとき）。このセッションからは Worker に問えないので試していない | AI 検索の系列（AIC） | 質問の文を変数に持ち、pageshow で setTimeout(0) に回して欄へ戻す |
| live/ | assets/live.js | URL | あり（LVP-118） | 直してある（対照） | LVP | 変えない |

- 打った語を URL に書くのは pro/・log/・live/ だけ（title/ と動画の一覧は読み込みのときだけ読む）。選手を選ぶ欄（houou 系・最強戦の個人成績）は、選んだ名前を ?name= に書いて欄にも出す
- 直し方は、どのページも「pageshow（persisted）で、WebKit が欄を空にした後（setTimeout 0）に、表示の元にしている値を欄へ戻す」で揃う。値の出どころだけが違う（URL・変数・表示中の選手）
- #752（候補の部品を1つにまとめる）との関係: houou 系・pro/・最強戦の欄は league.js の createSearch や同じ形の部品を使うので、まとめる部品に「戻ったときに欄を入れ直す」を持たせれば一度に直る。動画の一覧・title/・log/・calendar/ は候補の部品ではなく絞り込みの欄なので、#752 には入らない

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと:
  1. 直すページの範囲。前提の見立てと違い、URL に語を残さないページも、bfcache が DOM ごと残すので食い違う（`## 経過` の 2〜4）。
     - 案A（推奨）: 起きるページをすべて直す。pro/・title/・log/・動画の一覧4つ（video_wayhome.js の1か所）・calendar/・houou 系の個人成績4つ（league.js の1か所）・saikyo/players/・共通ナビの「AI に質問」。直さないのは pro/compare/・saikyo/vs/・houou/forecast/（欄の値が表示を決めない）
     - 案B: 行から別のページへ移るのがふつうのページだけ直す（pro/・title/・log/・動画の一覧・個人成績の5つ）。calendar/ と「AI に質問」は後に回す
     - 案C: 欄の autocomplete="off" を外す。WebKit は欄を空にしなくなる見込みだが、確かめていない。ブラウザの入力履歴の候補が自前の候補と重なって出るので推奨しない
  2. 直す系列。
     - 案A（推奨）: SRV が1本の指示でまとめて直す。直し方は全ページ同じ形（pageshow〈persisted〉で setTimeout 0 に回し、表示の元の値を欄へ戻す）で、受け持ちの JS は8つ（pro.js・title.js・log.js・video_wayhome.js・calendar.js・league.js・saikyo.js・top_ask.js〈か nav.js〉）。検査は、まねる方法（`## 経過` の 3）を node の検査にして各 JS に1本ずつ残す。各系列の受け持ちのファイルを変えるので、指示文で範囲を許す必要がある（CHAT-1211-SRV-37 と同じ扱い）
     - 案B: 受け持ちの系列へ伝言する（PRO: pro/、TRP: title/、LGN: log/、WHS: 動画の一覧、LVP: calendar/、houou 系: 個人成績、最強戦: saikyo/players/、AIC: 「AI に質問」）。系列ごとに揃わない直し方になりうる
     - 案C: 候補の部品を使う欄（houou 系・pro/・saikyo/players/）は #752 に寄せ、絞り込みの欄（title/・log/・動画の一覧・calendar/）は SRV が直す。#752 の進み具合に依る
  3. saikyo/players/ の SRV-37 の pageshow（最近見た選手の読み直し）は、WebKit が欄を空にする前に pinned()（選手を出しておらず欄が空）を見ている。欄に途中の語を打ったまま離れて戻ると、最近見た選手を出し直さない。直すなら、上の直しと一緒に setTimeout(0) へ回す
  4. iPhone で見てほしいページと操作（どれも「打つ → 行を開く → ブラウザの戻る」の後に、欄と一覧が合っているか）:
     - pro/: 欄に「かつまた」と打つ → 表の勝又健志の行を開く → 戻る
     - title/: 欄に選手の名前を打つ → 結果の選手を開く → 戻る
     - log/: 欄に「新宿」と打つ → 店のカードを開く → 戻る
     - wayhome/（帰り道）: 欄に「おがわ」と打つ → 動画のカードを開く → 戻る（exam/・mtsuku/・study/ も同じ JS）
     - houou/players/: 選手を選ぶ → 成績の中のリンク（個別ページなど）を開く → 戻る
     - saikyo/players/: 選手を選ぶ → 成績の中のリンクを開く → 戻る
     - calendar/: 欄に名前を打つ → ナビで別のページへ → 戻る
     - 共通ナビの「AI に質問」: 質問して答えのリンクを開く → 戻る
     - 対照: live/（直してある。欄が戻ること）

## 報告

- 状態: 完了
- ブランチ: work/1212-srv
- ログ: docs/logs/CHAT-1212-SRV-42.md
- 比較URL: なし（ログと決定だけ）
- 確認用URL: なし
- マージ: 済（ログと決定だけ。cloudflare への追いの push で入れる）
- issue: #734 にコメント（着手中 issuecomment-7653013351）
- 判断が必要なこと: なし
- 未確認の項目: iOS の WebKit での実際の見え方（この環境に Playwright の WebKit が無い。Chromium でまねて確かめた）。「AI に質問」は Worker に問えないので、まねる確かめもしていない
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
