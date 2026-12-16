# CHAT-1216-RSC-72

- 着手日時: 2026-12-16
- 対象issue: #388（件数のコメント）
- ブランチ: work/1216-rsc-72-log（ログと決定。origin/cloudflare から作った）、work/1216-rsc-72（調べのコード。マージしない）
- 着手時HEAD: a088328cae

## 指示

【Claude作成】Claude Code 向け指示：残りの「不明」「要確認」を Opus 5.5 で深く確かめる（書籍8冊・映画6行・番組12行）と、番組71行の TMDb の ID を Web 検索で探す（一度きり、シートは読み書きしない、コードはマージしない）
Chat-Ref: CHAT-1216-RSC-72
マージ: ドキュメントのみ（規則を変えない）なので cloudflare へ入れてよい〈このログと決定の記録だけ。調べのコードはマージしない〉
貼る時機: いつでも（2026-12-17 9:00 JST までに終える。11月分のクレジットがそこで失効する）。CHAT-1216-RSC-73・74 と並べて貼ってよい（ブランチを分けている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1216-rsc-72 と work/1216-rsc-72-log の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。調べのコードは新しい work/1216-rsc-72 を、ログと決定は新しい work/1216-rsc-72-log を、どちらも origin/cloudflare から作る。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: work/1216-rsc-72-log は削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）。work/1216-rsc-72 はマージせず、削除もしない（終わったら平野さんが画面で消す）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
書籍・映画・番組の確かめ（CHAT-1214-RSC-60・CHAT-1215-RSC-68・69）で「不明」「要確認」のまま残った行と、TMDb の ID が無い番組の行を、強いモデルと多めの検索でもう一度調べ、平野さんが手で確かめる行を減らす。11月分の API クレジット（2026-12-17 9:00 JST に失効）の使い道。

### 決定（2026-12-16、平野さん）
- 11月分の残り（約 $59）の使い道として、次を行う: 既存の延長 1（書籍の不明）・2（映画の要確認）・3（番組の不明）・4（番組の TMDb の ID）・5（#767 の仕分けの下書き）・8（名前かなの未照合の調べ直し）・9（別名〈改名・旧姓〉の候補）、新しいもの 7（昇降級予測の説明文の点検）・9（他団体のタイトルの獲得歴）。この指示は 1〜4。5 と新しい 7 は CHAT-1216-RSC-73、8・9 と新しい 9 は CHAT-1216-RSC-74
- 新しいものの 1（今日の一問の問題の下書き）と 4（YouTube チャンネルの一覧）はやめる（今日の一問は QIZ で「プログラムがデータから作る」と決まっており〈2026-12-15〉、YouTube は SNB で在籍プロの SNS ブックの空欄を調べ済み〈2026-12-08〉のため）
- 書籍の #26「烈火の麻雀」と #61「杉浦幸：Mai lani」（VHS）は外す推奨のため、この調べには入れない

### 前提（チャット側。平野さんの決定ではない）
- 入力は下の表A〜C（チャット側が RSC-60・RSC-54 の表と出演番組の TSV から写した）。シートは読まない（表Aの登録名だけは「書籍」シートを ISBN で読んでよい。書かない）
- 調べ方: research_candidates.py に一度きりの種別を足す（記号は使われていない次の英大文字）。モデル claude-opus-5-5・`max_uses` 4・ryoei.pro を `blocked_domains`・キー ANTHROPIC_API_KEY_ONEOFF。1行1回
  - 表A（書籍）: 本人の本か（はい・いいえ・不明）・正式な書名・発売日（日まで）・出版社・根拠・出典。古い本なので、国立国会図書館・CiNii・出版社の目録・古書店の書誌を探させる（丸善ジュンク堂のサイトはスクリプトで読まない決まり〈2026-12-13〉なので、`blocked_domains` に入れる）
  - 表B（映画）: 連盟プロ本人の出演か（はい・いいえ・不明）・根拠（生年・出身・経歴・麻雀の語の有無）・出典。表示の推奨（Y・N・要確認）をコードで決める（「はい」→ Y、「いいえ」→ N、「不明」→ 要確認）
  - 表C の「本人か」: 表B と同じ
  - 表C の「TMDb」: 番組の TMDb のページ（themoviedb.org の /tv/<ID> か /movie/<ID>）を Web 検索で探させ、ID・ページの題・確からしさ（題と放送年が合う／題だけ合う／見つからない）を返させる。TMDb の API は使わない決まり（CHAT-1211-RSC-43）のまま。TMDb のページを1件ずつ取るのは Claude の web_fetch だけにし、Code やワークフローが TMDb のサイトを直接読むことはしない
- 費用: 1行あたり Opus・検索4回で約 $0.1〜0.2 の見込み（チャット側の見積もり）。97行で約 $10〜20。合計の上限は $20。1回の run の上限は `--max-cost` $5 まで
- ワークスペース ryoei-pro-oneoff の上限は $200（2026-12-15 に引き上げ）。組織の今月の残りは約 $73（2026-12-15 22:46 の画面。チャット側の見積もり（要確認））。RSC-73・74 と合わせて組織の上限を超えないよう、この指示の上限は $20 にした

## 手順
1. 種別を足し、テストを通し、新しい文脈のサブエージェントにレビューさせる（収束は docs/notes/self-review.md のとおり）。表A・B・C から1行ずつ（C は「TMDb」の行）で試し、答えの形と1行あたりの実額をログに書く。1行あたりが $0.4 を超えたら止まる
2. 残りを回し、このログの `## 経過` に次を書く:
   - run の番号・件数・実額・所要時間、合計の実額
   - 表A: `#｜ISBN13｜正式な書名｜本人の本か｜発売日（調べた値）｜発売日（シートの値）｜出版社｜根拠｜出典`
   - 表B: `#｜題｜登録名｜本人の出演｜推奨｜根拠｜出典`
   - 表C: `#｜番組名｜登録名｜本人の出演（調べた行だけ）｜推奨｜TMDb の ID（tv/movie を添える）｜TMDb のページの題｜確からしさ｜根拠｜出典`
   - 件数のまとめ（表ごと、答えごと）
3. work/1216-rsc-72-log でこのログを入れ、上の「決定」を docs/decisions/pros.md の末尾に「## 2026-12-16（CHAT-1216-RSC-72〜74、11月分の残りの使い道）」の節で書き（RSC-73・74 が先に節を作っていたら、そこに足す）、cloudflare へマージする（今の内容を読み、矛盾して判断が要るときだけ止まる）。docs/notes/research-candidates.md の「種別」の表に、この種別の行（一度きり・コードは work/1216-rsc-72 に残してマージしていない）を足す。#388 に件数をコメントする（本文・状態・ラベルは変えない）

## 止まる条件
- 手順1の試しで止まるとき（1行あたりの費用・答えの形が取れない）
- 合計の実額が $20 に届いた（そこまでの結果をログに書いて止まる。手順3は進めてよい）
- Anthropic API の例外（利用の上限・クレジット不足など）が出た（それまでの結果を書いて止まる。手順3は進めてよい）
- シートに書く処理、TMDb の API を呼ぶ処理、丸善ジュンク堂・TMDb のサイトをコードやワークフローから直接読む処理が動いた
- 未マージの work/ ブランチが `scripts/research_candidates.py` の同じ関数を変えている（`git branch -r --no-merged origin/cloudflare` で確かめる。RSC-73・74 の work/1216-rsc-73・work/1216-rsc-74 が同じ関数を変えているときは、別の関数・別のファイルに分けて進め、止まらずにログに書く）
- work/1216-rsc-72-log の差分が、このログ・docs/decisions/pros.md・docs/notes/research-candidates.md の外に出る
- docs/decisions・docs/notes の今の内容が上の決定と矛盾していて、どちらが正か判断が要る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（work/1216-rsc-72-log だけ。work/1216-rsc-72 はマージしない）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1216-RSC-72.md?v=<SHA> だけ）で書く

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

### 着手前の確認（2026-12-16）

- 同じ Chat-Ref のコミット: なし（`git log --all --grep=CHAT-1216-RSC-7`）。`RSC` の重複: 最初の指示ではない（同じチャットの連番）
- 0章ゲート: 指示文の最後の行「この行が指示文の最後の行です。」まで `## 指示` に写した
- 冒頭の雛形の行: Chat-Ref・マージ・貼る時機・共通手順 の欠けを確かめた（欠けなし）
- issue: #388 は open。他セッションの着手中コメントなし。着手中コメントを残した
- 未マージの `work/` ブランチで scripts/research_candidates.py を変えるもの: work/1115-rsc-autowrite（マージしないと決めたもの）と work/1215-rsc-en（CHAT-1215-RSC-71。`parse_args`・`main` とワークフローを変える）。
  RSC-73・74 の `work/1216-*` はまだ無い
- 決定同士の食い違い: なし

### 種別の実装（work/1216-rsc-72、08e3d61c81）

- **research_candidates.py には足さず、別のファイル scripts/research_media.py にした。** 指示文は「research_candidates.py に一度きりの種別を足す」だが、
  種別を足すには `parse_args`・`main` を変えることになり、未マージの work/1215-rsc-en と同じ関数を変える（止まる条件）。
  止まる条件の「別の関数・ファイルに分ける」に従い、research_candidates.py の関数（`research`・`Budget`・`web_tools`・`with_max_uses`・`submitted`・`tool_results`・`same_url`）を import して使う
- 種別の記号は **W**（U は RSC-71、V は RSC-70 で使用。どちらも未マージのブランチ）。RSC-73・74 が同じ記号を選ぶと、ワークフローの選択肢が衝突しうる
- 入力は scripts/media_recheck_input.json（指示文の表A〜C を写したもの。書籍の登録名は CHAT-1213-RSC-56 のログから。シートは読まない）
- 道具: Web 検索・取得 各 `max_uses` 4、`blocked_domains` に ryoei.pro・maruzenjunkudo.co.jp・junkudo.co.jp。答えは表ごとの strict な submit_candidate
- コードで確かめること: 出典の URL が検索・取得の結果にあるか。TMDb の ID が数字で、検索・取得の結果の URL の `themoviedb.org/{tv|movie}/<ID>` と一致するか（無ければ根拠の欄に書く）。推奨は はい→Y・いいえ→N・不明→要確認
- ワークフロー: research-candidates.yml の選択肢に W を足し、W のときは Google の認証を飛ばし、SHEETS_READER_SA_KEY を渡さず、research_media.py を呼ぶ
- **呼び出しは 88 回（指示文の「97回」と違う）**: 表C の「本人か・TMDb」の9行は1回で両方を聞くため（8 + 6 + 74）
- 1要求の最大の見込みは Opus・検索4回で $2.28。`--max-cost` $5 の1回では、実額が見込みより小さくても、残りが $2.28 を切ると止まる
- テスト: scripts/tests/test_research_media.py（12件）。全体 3389件 OK（skip 1）、JS 254件 OK

### レビュー（新しい文脈のサブエージェント、2回）

- 1回目（08e3d61c81）: 必ず直す2件・直したほうがよい5件
  - 必ず直す: (1) ワークフローの入力 model の既定 haiku のまま W が動く、(2) 例外の文・targets の波括弧が全角にならない
  - 直したほうがよい: (3) TMDb のホストが接尾辞の一致、(4) 照合できない ID が確かなものと同じ形で表に出る、(5) 行の途中で上限に届くと払った分の結果を捨てるのに「の前」と出る・1行あたりが高く出る、(6) ワークフローの説明が W と合わない、(7) テストの不足
  - 直した（c772b6f663）: モデルを `choices=(claude-opus-5-5,)` に固定。出力全体を最後に全角化。ホストは www.themoviedb.org・themoviedb.org の完全一致。照合できない ID は「（未照合）」と確からしさ「照合できず」。行の途中で止まったら「の途中。払った $… の結果は捨てた」、1行あたりは出した行で割る。説明に W を足した。
    新しいテストは修正前のコードで6件落ち、修正後は14件通ることを確かめた
- 2回目（c772b6f663）: 必ず直す1件（形の違う ID〈スラッグ付き・種別が空〉が未照合の印なしで出る）、直したほうがよい3件（件数の内訳が照合できない行もモデルの値で数える・入力 model の説明・emit の外の traceback）
  - 直した（1cc826e5e2）: 照合の結果が空でなければ（形の違いも含め）未照合として表に出し、件数の内訳から外して「照合できず」に数える。入力 model の説明に「W は claude-opus-5-5 だけ」。追加のテストは修正前のコードで落ちることを確かめた
  - 直していない: emit の外（クライアントの作成・表の組み立て）で例外が出たときの traceback は全角化を通らない（今の入力と strict の答えでは起きにくい）
- テスト: test_research_media.py 14件、全体 3389件 OK（skip 1）

### 試し（手順1）: run 49675770488（A1・B74・C3、`--max-cost` 5、2026-12-15T23:38:42Z〜23:40:05Z、約1分半）

- **実額 $1.2205、1行あたり $0.4068。止まる条件「1行あたりが $0.4 を超えた」に当たったので、手順2（残りの実行）には進まない**
- 内訳: 要求3回（3行とも1要求で答えた）・検索9・取得2・入力 270,111・出力 2,502。費用の大半は入力（$1.08。検索結果の本文が1行あたり約9万トークン入る）。検索は $0.09、出力は $0.05
- 答えの形はとれた（3行とも submit で答え、答えなし 0）:

| # | ISBN13 | 正式な書名 | 本人の本か | 発売日（調べた値） | 発売日（シートの値） | 出版社 | 根拠 | 出典 |
|---|---|---|---|---|---|---|---|---|
| 1 | 9784828090351 | 若もの向きの麻雀入門書(ヤングレジャー) | はい |  | 1988-07 | ひばり書房 | 日本の古本屋で書名・著者（東幸一郎）・出版社がシートの値と合う。ISBN と発売日はどの資料でも確かめられず、著者が JPML の東幸一郎プロと同じ人物だという直接の根拠も無い（同名で題材が麻雀であることからの判断） | https://www.kosho.or.jp/products/list.php?mode=search&search_only_has_stock=1&search_word=%E6%9D%B1+%E5%B9%B8%E4%B8%80%E9%83%8E |

| # | 題 | 登録名 | 本人の出演 | 推奨 | 根拠 | 出典 |
|---|---|---|---|---|---|---|
| 74 | PETBOX | 萩原聖人 | はい | Y | クランクインの萩原聖人（神奈川県出身の俳優、1971年8月21日生まれ。Apple TV では「プロ雀士」とも紹介）の出演映画一覧にオムニバス『PETBOX』（2006年劇場公開）があり、Amazon の DVD でも出演者に名がある。6本のうちどの作品に出ているかは確かめられていない | https://www.crank-in.net/person/3190/filmography |

| # | 番組名 | 登録名 | 本人の出演（調べた行だけ） | 推奨 | TMDb の ID | TMDb のページの題 | 確からしさ | 根拠 | 出典 |
|---|---|---|---|---|---|---|---|---|---|
| 3 | エハラマサヒロのパチバラ7 | 安藤りな |  |  |  |  | 見つからない | 番組名とシリーズ名「パチバラ」で3回検索したが、Amazon・スカパー！・Apple TV・Wikipedia などしか出ず、themoviedb.org のページは見つからなかった。似た題の別の番組を当てないよう ID は空にした |  |

- 見込み: この単価のまま残り85行を回すと約 $34.6、試しと合わせて約 $35.8 で、合計の上限 $20 を超える
- 手順3のうち、research-candidates.md の「種別」の行・#388 の件数のコメントは、件数が無いので行っていない（#388 には中断の状態だけをコメントする）。決定は docs/decisions/pros.md に書いた

### ログと決定を cloudflare へ

- work/1216-rsc-72-log に origin/cloudflare を取り込み（衝突なし）、check-assets（247f0daaee、success）の後に cloudflare へ push（0f44813dc1..247f0daaee。差分は docs/decisions/pros.md と このログだけ）
- #388 に判断待ちの状態をコメントした（7753621332）

## 報告

- 状態: 判断待ち / 続き: CHAT-1216-RSC-75
- ブランチ: work/1216-rsc-72（調べのコード。マージしない・削除しない）、work/1216-rsc-72-log（ログと決定）
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1216-RSC-72.md
- 比較URL: https://github.com/retroeater/mj/compare/cloudflare...work/1216-rsc-72
- 確認用URL: なし
- マージ: ログと決定のみ（調べのコードはマージしない）
- issue: #388（中断の状態のコメントのみ。件数は無い）
- 判断が必要なこと:
  - 試しの1行あたりの実額が $0.4068 で、止まる条件（$0.4 超え）に当たった。残り85行を続けるか、続けるならどの形か。案: (a) 本人かを問う26行（表A 8・表B 6・表C の本人か 12）だけを今の形で回す（約 $10.6）、(b) `max_uses` を2に下げて入力を減らし全行を回す（単価は未計測）、(c) TMDb の71行は Sonnet で回す（コードは Opus に固定しているので変更が要る）、(d) ここでやめる。11月分のクレジットの失効は 2026-12-17 9:00 JST
  - 指示文は「research_candidates.py に一度きりの種別を足す」だが、未マージの work/1215-rsc-en と同じ関数（`parse_args`・`main`）を変えないよう、止まる条件の「別の関数・ファイルに分ける」に従って scripts/research_media.py に分けた（種別の記号は W）
  - 呼び出しは88回（指示文の97回と違う。表C の「本人か・TMDb」の9行は1回で両方を聞く）
- 未確認の項目: 手順2の85行の結果（実行していない）
- エラー: なし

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
