# CHAT-1216-RSC-75

- 着手日時: 2026-12-16
- 対象issue: #388（映画・書籍・番組の確かめ）
- ブランチ: work/1216-rsc-72-log（ログと決定。マージ済みだったので origin/cloudflare へ早送りして作り直した）、work/1216-rsc-72（調べのコード。RSC-72 の続き。マージしない）
- 着手時HEAD: b86ef657e2

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1216-RSC-72（判断待ち）の続き。残りの「不明」「要確認」を Opus 5.5 で深く確かめる（書籍8冊・映画6行・番組12行）と、番組71行の TMDb の ID を Web 検索で探す（一度きり、シートは読み書きしない、コードはマージしない）
Chat-Ref: CHAT-1216-RSC-75
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）。CHAT-1216-RSC-73・74 と並べて貼ってよい（ブランチを分けている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-rsc-72 と work/1216-rsc-72-log の push（-log はマージ済みなら作り直し） を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは未マージの work/1216-rsc-72 を続けて使う（RSC-72 で scripts/research_media.py・種別 W を push 済み。リモートに無ければ止まる）。ログと決定は work/1216-rsc-72-log を使う（マージ済みなら origin/cloudflare から作り直す）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1216-rsc-72-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1216-rsc-72 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1216-RSC-72（判断待ち）の続き。RSC-72 の試しの3行の結果はそのまま使い、残りを回す。RSC-72 の目的のまま:
書籍・映画・番組の確かめ（CHAT-1214-RSC-60・CHAT-1215-RSC-68・69）で「不明」「要確認」のまま残った行と、TMDb の ID が無い番組の行を、強いモデルと多めの検索でもう一度調べ、平野さんが手で確かめる行を減らす。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道。

### 決定（2026-12-16、平野さん）
- RSC-72 の判断待ちへの回答: 本人かを問う行（表A・表B・表C の「本人か」）は今の形（Opus 5.5・`max_uses` 4）で回す。TMDb の ID を探す行（表C の「TMDb」だけの行）は claude-sonnet-5-5・`max_uses` 2 に替えて回す。表C で「本人か・TMDb」の両方がある行は、Opus の1回で両方を聞く今の形のまま。止まる条件の1行あたりの上限（$0.4）は、Opus の行では外す（合計の上限 $20 は残す）
- 11月分の残り（約 $59）の使い道として、次を行う: 既存の延長 1（書籍の不明）・2（映画の要確認）・3（番組の不明）・4（番組の TMDb の ID）・5（#767 の仕分けの下書き）・8（名前かなの未照合の調べ直し）・9（別名〈改名・旧姓〉の候補）、新しいもの 7（昇降級予測の説明文の点検）・9（他団体のタイトルの獲得歴）。この指示は 1〜4。5 と新しい 7 は CHAT-1216-RSC-73、8・9 と新しい 9 は CHAT-1216-RSC-74
- 新しいものの 1（今日の一問の問題の下書き）と 4（YouTube チャンネルの一覧）はやめる（今日の一問は QIZ で「プログラムがデータから作る」と決まっており〈2026-12-15〉、YouTube は SNB で在籍プロの SNS ブックの空欄を調べ済み〈2026-12-08〉のため）
- 書籍の #26「烈火の麻雀」と #61「杉浦幸：Mai lani」（VHS）は外す推奨のため、この調べには入れない

### 前提（チャット側。平野さんの決定ではない）
- 入力は下の表A〜C（チャット側が RSC-60・RSC-54 の表と出演番組の TSV から写した）。シートは読まない（表Aの登録名だけは「書籍」シートを ISBN で読んでよい。書かない）
- 調べ方: RSC-72 で作った scripts/research_media.py（種別 W）を使う。モデル claude-opus-5-5・`max_uses` 4・ryoei.pro を `blocked_domains`・キー ANTHROPIC_API_KEY_ONEOFF。1行1回
  - 表A（書籍）: 本人の本か（はい・いいえ・不明）・正式な書名・発売日（日まで）・出版社・根拠・出典。古い本なので、国立国会図書館・CiNii・出版社の目録・古書店の書誌を探させる（丸善ジュンク堂のサイトはスクリプトで読まない決まり〈2026-12-13〉なので、`blocked_domains` に入れる）
  - 表B（映画）: 連盟プロ本人の出演か（はい・いいえ・不明）・根拠（生年・出身・経歴・麻雀の語の有無）・出典。表示の推奨（Y・N・要確認）をコードで決める（「はい」→ Y、「いいえ」→ N、「不明」→ 要確認）
  - 表C の「本人か」: 表B と同じ
  - 表C の「TMDb」: 番組の TMDb のページ（themoviedb.org の /tv/<ID> か /movie/<ID>）を Web 検索で探させ、ID・ページの題・確からしさ（題と放送年が合う／題だけ合う／見つからない）を返させる。TMDb の API は使わない決まり（CHAT-1211-RSC-43）のまま。TMDb のページを1件ずつ取るのは Claude の web_fetch だけにし、Code やワークフローが TMDb のサイトを直接読むことはしない
- 費用: RSC-72 の試しで Opus の1行は $0.41。本人かの行（約25行）で約 $10.6、TMDb だけの行（Sonnet・検索2回）で約 $4、合わせて約 $15 の見込み（チャット側の見積もり）。合計の上限は $20。1回の run の上限は `--max-cost` $5 まで
- ワークスペース ryoei-pro-oneoff の上限は $200（2026-12-15 に引き上げ）。組織の今月の残りは約 $73（2026-12-15 22:46 の画面。チャット側の見積もり（要確認））。RSC-73・74 と合わせて組織の上限を超えないよう、この指示の上限は $20 にした

## 手順
1. RSC-72 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1216-RSC-75` を足す（手順3のマージに含める）。TMDb だけの行のモデルと `max_uses` を入力で替えられるようにし（RSC-72 の試しの3行は回し直さない）、テストを通し、差分を新しい文脈のサブエージェントにレビューさせる。TMDb だけの行を3行で試し、1行あたりの実額をログに書く。Sonnet の1行が $0.15 を超えたら止まる
2. 残りを回し、このログの `## 経過` に次を書く:
   - run の番号・件数・実額・所要時間、合計の実額
   - 表A: `#｜ISBN13｜正式な書名｜本人の本か｜発売日（調べた値）｜発売日（シートの値）｜出版社｜根拠｜出典`
   - 表B: `#｜題｜登録名｜本人の出演｜推奨｜根拠｜出典`
   - 表C: `#｜番組名｜登録名｜本人の出演（調べた行だけ）｜推奨｜TMDb の ID（tv/movie を添える）｜TMDb のページの題｜確からしさ｜根拠｜出典`
   - 件数のまとめ（表ごと、答えごと）
3. work/1216-rsc-72-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節で書き（RSC-73・74 が先に節を作っていたら、そこに足す）、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1216-rsc-72 に残してマージしていない）を足す。#388 に件数をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 手順1の試しで止まるとき（Sonnet の1行の費用・答えの形が取れない）
- 合計の実額が $20 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
- Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
- シートに書く処理、TMDb の API を呼ぶ処理、丸善ジュンク堂・TMDb のサイトをコードやワークフローから直接読む処理が動いた
- 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。RSC-73・74 の work/1216-rsc-73・work/1216-rsc-74 が同じ関数を変えているときは、別の関数・別のファイルに分けて進め、止まらずにログに書く）
- work/1216-rsc-72-log の差分が、このログ・RSC-72 のログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
- docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1216-rsc-72-log だけ。work/1216-rsc-72 はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-RSC-75.md?v=<SHA> だけ）で書く

## 入力の表
### 表A 書籍（8冊。#は 書籍63冊の確かめ-2026-12-14.tsv の番号＝RSC-60 の表A の番号）
| # | ISBN13 | 書名（シートの値） | 発売日（シートの値） | 出版社（RSC-60 の値） |
|---|---|---|---|---|
| 1 | 9784828090351 | 若もの向きの麻雀入門書 | 1988-07 | ひばり書房 |
| 2 | 9784828090184 | 若もの向きの麻雀教室 | 1985-11 |  |
| 37 | 9784321253109 | 中級必勝麻雀 | 1976-12 | 金園社 |
| 45 | 9784828090283 | 若者のためのマ-ジャン教室 | 1987-03 |  |
| 46 | 9784828090061 | 若者のためのマージャン教室 | 1986-09 | ひばり書房 |
| 48 | 9784812482131 | 鉄火場のシン（博徒たちの宿命編） | 2013-05 |  |
| 49 | 9784812478943 | 鉄火場のシン（新宿高レート挑戦編） | 2013-03 | 竹書房 |
| 63 | 9784803339024 | 杉浦幸：ルックフォーミー | 1992-03 |  |

### 表B 映画（6行。#は CHAT-1213-RSC-54 の127行の番号）
| # | 題 | 登録名 | 公開日 | 前回の出典・メモ（短く） |
|---|---|---|---|---|
| 74 | PETBOX | 萩原聖人 |  | https://www.amazon.co.jp/PETBOX-DVD-%E7%B4%94%E5%90%8D%E3%82%8A%E3%81%95/dp/B00120VHN6 |
| 106 | 命 | 安藤翔 | 2002-09-14 | https://moviewalker.jp/person/166390/ |
| 115 | UMAMI | 瀧原光 | 2023-02-09 | https://nord-official.jp/biography |
| 120 | 武勇伝 | 中西栄二 | 2003-03-22 | https://moviewalker.jp/person/175301/ |
| 125 | 止まない晴れ | 吉田彩乃 | 2013-03-30 | https://moviewalker.jp/person/268119/ |
| 126 | ウィーアーリトルゾンビーズ | るうこ | 2019-06-14 | https://eiga.com/person/305865/movie/ |

### 表C 番組（#は CHAT-1215-RSC-68 の119行の番号）
| # | 番組名 | 登録名 | 局・配信 | 放送年 | 出典URL | 調べること |
|---|---|---|---|---|---|---|
| 1 | 突破ファイル | 東克明 | 日本テレビ(NTV) |  | https://twitter.com/kattunkacchan | 本人か・TMDb |
| 3 | エハラマサヒロのパチバラ7 | 安藤りな | エンタメ～テレ（スカパー！） | 2022 | https://mj-tv.jp/program_lists/11273 https://www.amazon.co.jp/%E3%82%A8%E3%83%8F%E3%83%A9%E3%83%9E%E3%82%B5%E3%83%92%E3%83%AD%E3%81%AE%E3%83%91%E3%83%81%E3%83%90%E3%83%A9%EF%BC%97/dp/B0BVJRXCJD | TMDb |
| 4 | Nスタやまがた（特集） | 石井良樹 | 山形放送(TUY) | 2022-12-23 | https://kinmaweb.jp/archives/183203 | TMDb |
| 8 | アイドリング!!! | 和泉由希子 | フジテレビ（721・739） | 2007-07-28 | https://ja.wikipedia.org/wiki/%E5%92%8C%E6%B3%89%E7%94%B1%E5%B8%8C%E5%AD%90 https://www.weblio.jp/content/%E5%92%8C%E6%B3%89%E7%94%B1%E5%B8%8C%E5%AD%90 | TMDb |
| 9 | 第31回高校生クイズ | 伊藤俊介 | 日本テレビ | 2011-09-09 | https://x.com/s_tachyon https://ja.wikipedia.org/wiki/%E5%85%A8%E5%9B%BD%E9%AB%98%E7%AD%89%E5%AD%A6%E6%A0%A1%E3%82%AF%E3%82%A4%E3%82%BA%E9%81%B8%E6%89%8B%E6%A8%A9 | 本人か・TMDb |
| 10 | 日ビ 全力取材!JRのウラ側【新幹線から指令室まで激レア(秘)映像大公開】 | 伊藤直輝 | テレビ東京 | 2024-08-04 | https://www.oricon.co.jp/prof/437689/tv/ https://www.oricon.co.jp/prof/437689/ | 本人か・TMDb |
| 11 | デイリーニュース（J:COM東葛・葛飾） | 梅中悠介 | J:COM東葛・葛飾 | 2013 | https://www.joystaff.jp/talent/195/ https://ja.wikipedia.org/wiki/%E6%A2%85%E4%B8%AD%E6%82%A0%E4%BB%8B | TMDb |
| 12 | TOKYOほっと情報 | 梅中悠介 | TX（テレビ埼玉・東京など） |  | https://www.joystaff.jp/talent/195/ | TMDb |
| 13 | NEWS930 | 梅中悠介 | TVS（テレビ埼玉） | 2010 | https://www.joystaff.jp/talent/195/ https://ja.wikipedia.org/wiki/%E3%83%8B%E3%83%A5%E3%83%BC%E3%82%B9930_(%E3%83%86%E3%83%AC%E3%83%93%E5%9F%BC%E7%8E%89) | TMDb |
| 14 | ミルリッチ | 梅中悠介 | TBS |  | https://www.joystaff.jp/talent/195/ https://talent.weeker.jp/talent/detail/114969 | TMDb |
| 15 | 宝くじドカーンと8000万円スペシャル～富山版～ | 梅中悠介 | BBT（ケーブルテレビ・富山） | 2017-10-12 | https://www.joystaff.jp/talent/195/ https://www.mogeshan.net/live-event/%E5%AE%9D%E3%81%8F%E3%81%98%E5%85%AC%E9%96%8B%E6%8A%BD%E3%81%9B%E3%82%93%E4%BC%9A%E8%A6%B3%E8%A6%A7%E8%80%85%E5%8B%9F%E9%9B%86%E4%B8%AD%EF%BC%81/ | TMDb |
| 16 | 見て！聞いて！得するテレビ「う・ら・ら」（C.C.9ケーブルテレビ・栃木版） | 襟川麻衣子 | C.C.9ケーブルテレビ |  | https://ja.wikipedia.org/wiki/%E8%A5%9F%E5%B7%9D%E9%BA%BB%E8%A1%A3%E5%AD%90 https://haikyo.co.jp/profile/print.php?ActorID=13013&ImageFile=1 | TMDb |
| 17 | 芸能人が本気で考えた!ドッキリGP | 襟川麻衣子 | 不明(出典では放送局未確認) | 2021-10-09 | https://haikyo.co.jp/profile/profile.php?ActorID=13013 https://pochitto-info.net/dokkirigp-bungee-narration/ | TMDb |
| 18 | もしかして、スト6やってます？ | 岡田紗佳 | ABEMA | 2024-12-25 | https://times.abema.tv/articles/-/10157179 https://news.biglobe.ne.jp/entertainment/1226/abt_241226_0987929073.html | TMDb |
| 20 | パチドルクエスト season2 / season3 | 沖ヒカル | スカパー!(V☆パラダイス) | 2017 | https://tvkingdom.jp/sp/schedule/400635202603220730.action https://tv.apple.com/jp/show/%E3%83%8F%E3%83%81%E3%83%88%E3%83%AB%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88/umc.cmc.6j6a8jzdqeg4k4f1segv9skc9 | TMDb |
| 22 | あずぱち!～吾妻橋ぱちプロダクション外伝～ | 沖ヒカル | スカパー!(V☆パラダイス) | 2023 | https://www.vpara.com/recommend/slide_240403/ https://www.vpara.com/original/azupati_gaidenn/ | TMDb |
| 23 | ドォーモ | 小車祥 | 地元テレビ（福岡のテレビ局・局名は未確認） | 不明 | https://note.com/minicar/n/ndaf377e52065 https://ma-jan.or.jp/jan-up/essay/49881.html | TMDb |
| 24 | ハモネプ | 加藤貴一 | フジテレビ(局名は出典に明記なし) | 2014 | https://x.com/katohito58 https://note.com/fun_fun252/n/ndcb82535310a | TMDb |
| 25 | じゃん旅 ～麻雀しながら旅しよう～ | 川上レイ | CS（スカパー!の番組表に掲載。放送局名は掲載ページに明記なし） | 2026 | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR699347536591 https://tvguide.myjcom.jp/program/899777/ | TMDb |
| 26 | SmaSTATION!!（「ベラベラステーション」コーナー） | ガース | テレビ朝日 | 2002 | https://ja.wikipedia.org/wiki/%E3%82%AC%E3%83%BC%E3%82%B9_(%E9%9B%80%E5%A3%AB) https://www.tv-asahi.co.jp/ss/45/gasu/top.html | 本人か・TMDb |
| 29 | ブラキタ | 木下遥 | 北海道放送 | 2023-09-30 | https://www.tvguide.or.jp/news/news-2457967/ https://ja.wikipedia.org/wiki/%E3%83%96%E3%83%A9%E3%82%AD%E3%82%BF | TMDb |
| 30 | ぷりっぷり | 木下遥 | 北海道テレビ放送 |  | https://ja.wikipedia.org/wiki/%E6%9C%A8%E4%B8%8B%E9%81%A5 https://ja.wikipedia.org/wiki/%E5%8C%97%E6%B5%B7%E9%81%93%E3%83%86%E3%83%AC%E3%83%93%E6%94%BE%E9%80%81 | 本人か・TMDb |
| 33 | ジャンオニ!!! | こうちゃん | フジテレビ | 2026-11-21 | https://shigeyuki.net/information/?p=5555 | 本人か |
| 34 | 爆報THEフライデー | 駒田真子 | 未確認(出典に放送局の記載なし) | 2020-01-17 | https://chops.chips.jp/komadanorihiro-mako-8148 | TMDb |
| 37 | 天 赤木しげる葬式編 | 近藤廉 |  | 2019-12-29 | https://mj-dragon.com/kigyo/kondoren.html https://ja.wikipedia.org/wiki/%E5%A4%A9_%E5%A4%A9%E5%92%8C%E9%80%9A%E3%82%8A%E3%81%AE%E5%BF%AB%E7%94%B7%E5%85%90 | TMDb |
| 38 | 甘王の共感スクール | 西城凛 | テレビ朝日 | 2013 | https://www.oricon.co.jp/prof/650202/ https://ja.wikipedia.org/wiki/%E8%A5%BF%E5%9F%8E%E5%87%9B | TMDb |
| 39 | 中居正広の金曜日のスマたちへ | 西城凛 | TBS |  | https://e-h-a.tv/model/saijorin/ https://ja.wikipedia.org/wiki/%E8%A5%BF%E5%9F%8E%E5%87%9B | 本人か |
| 40 | ジェネレーション天国 | 西城凛 | フジテレビ |  | https://ja.wikipedia.org/wiki/%E8%A5%BF%E5%9F%8E%E5%87%9B https://www.jannavi.net/announce_nico2.php | TMDb |
| 44 | 中学生日記 | 佐藤あいり | NHK |  | https://ja.wikipedia.org/wiki/%E4%BD%90%E8%97%A4%E3%81%82%E3%81%84%E3%82%8A_(%E9%9B%80%E5%A3%AB) https://www.wikiwand.com/ja/articles/%E4%BD%90%E8%97%A4%E3%81%82%E3%81%84%E3%82%8A_(%E9%9B%80%E5%A3%AB) | TMDb |
| 47 | お願い!ランキング 2部 | 篠原冴美 | テレビ朝日 | 2016-12-02 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E | TMDb |
| 48 | パチFUN! | 篠原冴美 | TOKYO MX・テレビ埼玉・チバテレ・サンテレビ・テレビ愛知 | 2017-02-24 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E | TMDb |
| 49 | 真夜中ゲームアイドル部 | 篠原冴美 | チバテレビ | 2018-01-27 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E | TMDb |
| 50 | 世界で一番怖い授業"閲覧注意" | 篠原冴美 | Amazonプライム・ビデオチャンネル | 2018 | https://www.amazon.co.jp/%E4%B8%96%E7%95%8C%E3%81%A7%E4%B8%80%E7%95%AA%E6%80%96%E3%81%84%E6%8E%88%E6%A5%AD%E2%80%9C%E9%96%B2%E8%A6%A7%E6%B3%A8%E6%84%8F%EF%BC%81%E2%80%9D%EF%BD%9E%E3%80%8C%E5%A6%96%E6%80%AA%E5%AD%A6%E3%80%8D-%E5%B1%B1%E5%8F%A3%E6%95%8F%E5%A4%AA%E9%83%8E%E3%80%81%E7%96%8B%E7%94%B0%E7%B4%97%E4%B9%9F%E3%80%81%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E/dp/B07CVPBTNN https://field-mafia.com/amazon-prime-video-channel-kyouhu/ | TMDb |
| 51 | 一夜づけ | 篠原冴美 | テレビ東京 | 2018-07-11 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E https://www.oricon.co.jp/prof/474721/tv/ | TMDb |
| 52 | BS12ポーカー オールイン | 篠原冴美 | BS12 | 2023-02 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E | TMDb |
| 54 | 中居くん決めて！ | 篠原冴美 | TBS | 2019-07-01 | https://coconutsjapan.com/entertainment/nakaikunkimete-itako/15415/ https://lovepeace-shuchan.com/shinohara-saemi-guradoru-5747 | TMDb |
| 57 | おねだりマスカットSP! | 篠原冴美 | TOKYO MX | 2011 | https://ja.wikipedia.org/wiki/%E7%AF%A0%E5%8E%9F%E5%86%B4%E7%BE%8E https://cloudcasting.jp/profile/NDY1ODI8f2f | TMDb |
| 59 | ABEMA 中継(ワールドシリーズ・オブ・ポーカー2026 生中継) | 白鳥翔 | ABEMA | 2026-07-06 | https://news.yahoo.co.jp/articles/12b245ebbaa7605b5692034eef032bee23465f45 https://x.com/tsuji_ayumu/status/2073911562688151603 | TMDb |
| 60 | パチスロ常勝理論！ | 白銀紗希 | MONDO TV | 2024 | https://www.discoveryjapan.jp/mondotv/3f45trsxx/ | TMDb |
| 62 | SmaStation | ジェン | 未確認 | 2004 | https://ja.wikipedia.org/wiki/%E3%82%B8%E3%82%A7%E3%83%B3_(%E3%83%97%E3%83%AD%E9%9B%80%E5%A3%AB) https://www.junglecity.com/people/hottalk/interview-jenn/ | 本人か・TMDb |
| 63 | アイチテル | ジェン | 未確認 | 2006 | https://ja.wikipedia.org/wiki/%E3%82%A2%E3%82%A4%E3%83%81%E3%83%86%E3%83%AB! https://ja.wikipedia.org/wiki/%E3%82%B8%E3%82%A7%E3%83%B3_(%E3%83%97%E3%83%AD%E9%9B%80%E5%A3%AB) | TMDb |
| 65 | パチスロ常勝理論 | 杉浦まゆ | MONDO21（MONDO TV） | 2022-06-26 | https://ja.wikipedia.org/wiki/%E6%9D%89%E6%B5%A6%E3%81%BE%E3%82%86 https://ekiden-jeans.com/2022/05/21/sugiura-mayu/ | TMDb |
| 67 | 将棋フォーカス「プロ棋士・プロ麻雀士 二刀流・鈴木大介九段」 | 鈴木大介 | NHK教育テレビ | 2024-12-22 | https://www.web.nhk/tv/an/shogi/pl/series-tep-JV8MQK55Q4/ep/KV6W1LLP99 | TMDb |
| 68 | 鈴木大介の将棋講座(第25、26回) | 鈴木大介 | スカパー!(CS・囲碁将棋系チャンネル) |  | https://www.skyperfectv.co.jp/program/search/cast/?actorId=TR391874075239 https://www.igoshogi.net/shogi/list.html | TMDb |
| 70 | 女神降臨（#78） | 高宮まり | MONDO TV（CS） | 2013-09-13 | https://news.livedoor.com/article/detail/8062120/ https://www.girlsnews.tv/model/101430 | TMDb |
| 71 | いねむり先生 | 滝沢和典 | テレビ朝日（ドラマスペシャル） | 2013-09-15 | https://ja.wikipedia.org/wiki/%E3%81%84%E3%81%AD%E3%82%80%E3%82%8A%E5%85%88%E7%94%9F https://www.bpcj.or.jp/program/detail/208784/ | TMDb |
| 72 | 天 赤木しげる葬式編 | 滝沢和典 | テレビ東京（BSテレ東で2020-01-02にも放送） | 2019-12-29 | https://ja.wikipedia.org/wiki/%E6%BB%9D%E6%B2%A2%E5%92%8C%E5%85%B8 https://thetv.jp/program/0000967328/ | TMDb |
| 74 | 美少女クエスト | 武田雛歩 | フジテレビ | 2018-06-07 | https://thetv.jp/person/2000033567/ https://www.weblio.jp/content/%E6%AD%A6%E7%94%B0%E9%9B%9B%E6%AD%A9 | TMDb |
| 76 | 芸能人が本気で考えた！ドッキリGP | 武田雛歩 | フジテレビ | 2020-02-29 | https://ja.wikipedia.org/wiki/%E3%81%9F%E3%81%91%E3%82%84%E3%81%BE3.5 https://www.weblio.jp/content/%E3%81%9F%E3%81%91%E3%82%84%E3%81%BE3.5 | TMDb |
| 77 | たけやま3.5 雛歩の紙散歩 | 武田雛歩 | 南海放送(地方局) | 2022 | https://www.youtube.com/watch?v=-Xxufjrh-78 https://ja.wikipedia.org/wiki/%E6%AD%A6%E7%94%B0%E9%9B%9B%E6%AD%A9 | TMDb |
| 79 | 東京去る人、来る人 | 田中健渡 | BSフジ | 2025-03-22 | https://x.com/kento_ryanso https://www.bsfuji.tv/tokyosaruhitokuruhito/pub/index.html | TMDb |
| 80 | 坂上忍の勝たせてあげたいTV | 伊達朱里紗 | 日本テレビ | 2023-07-16 | https://ja.wikipedia.org/wiki/%E4%BC%8A%E9%81%94%E6%9C%B1%E9%87%8C%E7%B4%97 https://www.weblio.jp/content/%E5%9D%82%E4%B8%8A%E5%BF%8D%E3%81%AE%E5%8B%9D%E3%81%9F%E3%81%9B%E3%81%A6%E3%81%82%E3%81%92%E3%81%9F%E3%81%84TV | TMDb |
| 84 | 麻雀プロ歌の祭典 Mリーガー軍vs歌うまプロ雀士軍 カラオケガチ対決! | 部谷幸則 | テレビ朝日 | 2023-07-31 | https://ja.wikipedia.org/wiki/%E3%83%91%E3%82%B8%E3%83%A3%E3%83%9E%E3%81%A8%E3%82%8A%E3%82%84 https://www.oricon.co.jp/news/2286060/full/ | 本人か・TMDb |
| 86 | THE夜もヒッパレ | 内藤正樹 | 日本テレビ |  | https://ja.wikipedia.org/wiki/%E5%B1%B1%E9%87%8E%E6%8B%93%E4%B9%9F https://x.com/masakinaiton | TMDb |
| 87 | ヤンチャ黙示録 | 内藤正樹 | テレビ東京 | 2005 | https://www.wikiwand.com/ja/articles/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS https://www.ma-jan.or.jp/activity/members.html | TMDb |
| 88 | 夢のトカチン王国 | 内藤正樹 | テレビ東京 |  | https://ja.wikipedia.org/wiki/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS https://x.com/masakinaiton | TMDb |
| 90 | 年中夢中コンビニ宴ス | 内藤正樹 | テレビ朝日 | 2000 | https://ja.wikipedia.org/wiki/%E3%83%96%E3%83%A9%E3%83%83%E3%82%AF%E3%83%91%E3%82%A4%E3%83%8A%E3%83%BCSOS https://kioku.tv/program/16755 | TMDb |
| 92 | NHK逆転人生 | 中嶋野乃 | NHK | 2020 | https://ja.wikipedia.org/wiki/%E4%B8%AD%E5%B6%8B%E9%87%8E%E4%B9%83 https://eggstar.info/talent/%E4%B8%AD%E5%B6%8B%E9%87%8E%E4%B9%83/ | TMDb |
| 94 | 東京アイドル戦線 | 中田花奈 | テレビ東京 | 2017-07-06 | https://ja.wikipedia.org/wiki/%E6%9D%B1%E4%BA%AC%E3%82%A2%E3%82%A4%E3%83%89%E3%83%AB%E6%88%A6%E7%B7%9A https://www.wikiwand.com/ja/%E4%B8%AD%E7%94%B0%E8%8A%B1%E5%A5%88 | TMDb |
| 95 | カンニング竹山のイチバン研究所 | 中田花奈 | TOKYO MX | 2021 | https://ja.wikipedia.org/wiki/%E3%82%AB%E3%83%B3%E3%83%8B%E3%83%B3%E3%82%B0%E7%AB%B9%E5%B1%B1%E3%81%AE%E3%82%A4%E3%83%81%E3%83%90%E3%83%B3%E7%A0%94%E7%A9%B6%E6%89%80 https://n46llc.com/s/m00/news/detail/10235?ima=0000&link=ROBO004 | TMDb |
| 96 | ぐるり東京 江戸散歩 | 中田花奈 | TOKYO MX | 2022-04-02 | https://popnroll.tv/articles/24524 https://nogi46p.com/article/67452 | TMDb |
| 98 | クイズ多い方が勝ち！ | 中田花奈 | 日本テレビ系 | 2024-04-26 | https://kananakada.jp/s/m17/news/list?ima=5401&page=5 https://www.tvlife.jp/variety/689599 | TMDb |
| 100 | グッドルッキンクラブ | 二階堂亜樹 | 日本テレビ系列 | 2007-02-17 | https://www.oricon.co.jp/prof/504082/tv/p/2/ https://ja.wikipedia.org/wiki/GOOD_LOOKIN%E2%80%B2CLUB | TMDb |
| 101 | タモリ倶楽部 二階堂姉妹に挑戦！われめDEスッポンポン | 二階堂瑠美 | テレビ朝日 | 2000-02-08 | https://ja.wikipedia.org/wiki/%E4%BA%8C%E9%9A%8E%E5%A0%82%E7%91%A0%E7%BE%8E | TMDb |
| 102 | SHOW激!今夜もドル箱【二階堂瑠美・二階堂亜樹】 | 二階堂瑠美 | テレビ東京 | 2024-10-01 | https://www.tv-tokyo.co.jp/broad_tvtokyo/program/detail/202410/17615_202410012500.html | TMDb |
| 105 | EXITのモータースポーツ応援宣言 | 林美沙希 | テレビ朝日 | 2023-09-07 | https://www.tv-ranking.com/detail/37585/ https://ja.wikipedia.org/wiki/%E6%9E%97%E7%BE%8E%E6%B2%99%E5%B8%8C | 本人か・TMDb |
| 106 | テレメンタリー2023 | 林美沙希 | テレビ朝日 | 2023-11-25 | https://thetv.jp/program/0001026731/plot/ https://www.tv-ranking.com/detail/37585/ | TMDb |
| 108 | 有働由美子の健康案内人! | 林美沙希 | テレビ朝日 | 2026-03-30 | https://www.wikiwand.com/ja/%E6%9E%97%E7%BE%8E%E6%B2%99%E5%B8%8C https://www.instagram.com/misaki0hayashi/ | TMDb |
| 109 | 大下容子ワイド！スクランブル | 林美沙希 | テレビ朝日 | 2026 | https://ja.wikipedia.org/wiki/%E6%9E%97%E7%BE%8E%E6%B2%99%E5%B8%8C https://bangumi.org/tv_events/seasons?season_id=211 | TMDb |
| 113 | ABEMA「熱闘！Mリーグ」(特集) | 藤崎智 | ABEMA | 2019 | https://mj-news.net/column/20210630161969 https://times.abema.tv/articles/-/7028051 | TMDb |
| 114 | パチスロ常勝理論！（プレイバック2024 パチスロ常勝理論！） | ポロリ | MONDO TV（スカパー!） | 2024 | https://www.discoveryjapan.jp/mondotv/3f45trsxx/ https://nana-press.com/post/1532810 | TMDb |
| 116 | 妻にはショナイで！「麻雀でキメたい！」編 | 宮内こずえ | CSチャンネル日テレプラス（日テレプラス ドラマ・アニメ・スポーツ） | 2016-02-26 | https://prtimes.jp/main/html/rd/p/000000082.000009198.html https://mj-news.net/news/2016012833055 | TMDb |
| 117 | NHKニュース おはよう日本 | 吉田幸雄 | NHK | 2025-11-21 | https://www.web.nhk/tv/an/ohayou/pl/series-tep-QLP4RZ8ZY3/ep/KZQ91Y1M5J https://www.web.nhk/tv/an/ohayou/pl/series-tep-QLP4RZ8ZY3/ep/JYQ91N1748 | 本人か |
| 118 | 秘密のケンミンSHOW極 | 吉田幸雄 | 日本テレビ | 2026-02-12 | https://www.oricon.co.jp/prof/713325/ https://ja.wikipedia.org/wiki/%E5%90%89%E7%94%B0%E5%B9%B8%E9%9B%84_(%E3%83%97%E3%83%AD%E9%9B%80%E5%A3%AB) | 本人か・TMDb |

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認（2026-12-16 16:20 JST ごろ）

- 同じ Chat-Ref のコミット: なし。0章: 「指示」欄の末尾は指示文の最後の行と一致
- 冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）: そろっている
- #388: open。ほかのセッションの着手中のコメント: なし（RSC-72 のものだけ）。着手中のコメントを残した
- work/1216-rsc-72: リモートにあり未マージ（1cc826e5e2）。work/1216-rsc-72-log はマージ済みだったので、origin/cloudflare へ早送りして作り直した（`checkout -B` は使わない）
- 未マージのブランチで `scripts/research_candidates.py` を変えているのは work/1115-rsc-autowrite と work/1215-rsc-en。RSC-72 と同じく scripts/research_media.py だけを変え、research_candidates.py は変えていない

### 手順1

- RSC-72 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1216-RSC-75」にした
- scripts/research_media.py（work/1216-rsc-72）: 表C で調べることが「TMDb」だけの行は入力 `--tmdb-model`（claude-sonnet-5-5 か claude-opus-5-5、既定 Sonnet）・`--tmdb-max-uses`（既定 2）で、ほかの行は claude-opus-5-5・4回に固定。ワークフローの W の分岐は入力 model・max_uses を TMDb だけの行に渡す（入力 model が既定の haiku だと止まる）。モデルごとの1行あたりの実額・1行の最大を出す
  - 入力の表C は74行で、TMDb だけの行は62（RSC-72 の試しの C3 を除くと61）、本人かを含む行は12（うち TMDb も 9）。指示の「番組71行の TMDb」は、TMDb を含む行の数（62 + 9）
- テスト: scripts/tests/test_research_media.py 19件、全体 `python3 -m unittest discover -s scripts/tests` OK、`node --test` 254件 pass。足した検査は直す前のコードで落ちることを確かめた
- レビュー1回目（新しい文脈のサブエージェント）: 行ごとのモデル・回数と費用の見込みは正しい。直したもの: 1行の中に時間の上限が無く（共通の claude_create は SDK の既定の待ち600秒・再試行2回）、30分で切られると表がすべて失われる → 自前の呼び出し（再試行なし）で要求ごとに残り時間を待ちの上限に渡し、残り60秒未満なら要求を出さずに表を出して止まる。時間切れの要求は1要求の最大の見込みを費用に数える。上限の境目と時間の検査を足した
- コミット（work/1216-rsc-72）: 89e7ab0527・64f832ad40

### 試し（TMDb だけの行、Sonnet・2回）

- run 49743959471（C4・C8・C11、コミット 89e7ab0527）: 3行・$0.2484・1行あたり $0.0828・1行の最大 $0.1414・所要 36秒。止まる基準（$0.15）を下回ったので続けた
- 答えの形: 表C の列（TMDb の ID・ページの題・確からしさ・根拠・出典）がそろって返った。3行とも「見つからない」（TMDb のページが検索に出なかった）

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj c607f2ae）: https://github.com/retroeater/mj-logs/tree/main/guide/c607f2ae

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/c607f2ae/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/00156293.md
