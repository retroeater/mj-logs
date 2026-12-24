# CHAT-1224-MBF-07

- 着手日時: 2026-12-24
- 対象issue: なし
- ブランチ: work/1224-mbf-sim
- 着手時HEAD: fd809f9b1e

## 指示

【Claude作成】Claude Code 向け指示：GitHub Actions の Mac で iPhone のシミュレータの Safari を動かし、「戻る」の確かめを代われるかを一度だけ試す

Chat-Ref: CHAT-1224-MBF-07

マージ: 条件つき承認

貼る時機: いつでも（CHAT-1224-MBF-06 のマージを待たない。この試しは MBF-06 のマージの条件にしない）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-mbf-sim を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-mbf-sim の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-mbf-sim を使う（未マージの work/1224-mbf と分けるため）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
平野さんに iPhone で頼んでいる確かめを、Actions の Mac で動く iPhone のシミュレータの Safari がどれだけ代われるかを知る。題材は CHAT-1224-MBF-06 で頼んでいる2つの操作。

### 決定（2026-12-24、平野さん。AUT のチャットでの決定を、伝言で受け取ったもの）
- 段3（Actions の macOS で Safari）を、一度だけ試す。続けるかは、結果を見てから平野さんが決める
- docs/decisions/operations.md の CHAT-1222-SRV-86 の節の「段2・段3は案として保留。段2・3の調べも今はしない」のうち、段3の部分だけを置き換える。段2は保留のまま
- 費用の見込みとして $1〜3 を示されたうえでの決定

### 前提（チャット側。平野さんの決定ではない）
- 費用の上限（チャット側の案）: Mac の分は、失敗・取り消しを含む全部の実行の合計で40分まで（約 $2.5）。1つのジョブは `timeout-minutes: 15`。単価は Mac の標準のランナーが1分 $0.062（GitHub の公式の料金表。ジョブごとに1分単位で切り上げ）
- 12月の Actions の予算は $70 で、届くと毎朝の運行を含む Actions が月末まで止まる（docs/decisions/automation.md の CHAT-1211-WKP-47 の節）。12/23 までの請求は約 $42 の見込み、このままのペースで月末に約 $62（どちらも AUT のチャットの試算）
- 本番のブランチにワークフローを足さない。作業ブランチにだけ置き、`on: push` をそのブランチとそのファイルのパスに絞れば、マージせずに動かせる見込み（要確認）。ログだけの push では動かない形にする
- Apple の `safaridriver` は、`platformName: iOS` と `safari:useSimulator: true` でシミュレータの Safari を操作できる（https://webkit.org/blog/9395/webdriver-is-coming-to-safari-in-ios-13/ ）。Actions の Mac で動くかは未確認。シミュレータで最初の接続に失敗する報告が過去にある（https://bugs.webkit.org/show_bug.cgi?id=205532 ）
- `macos-26` のイメージの iOS のシミュレータは、有無を最初に `xcrun simctl list` で確かめる（要確認）
- 比べる版: 直す前は 98e67409d4（work/1224-mbf を切った所）、直した後は e17c384a04。Mac の中でその2つのコミットの静的ファイルを配信して開く（プレビューの URL を使わない）

試す操作（正は docs/logs/CHAT-1224-MBF-06.md の `## 報告`。work/1224-mbf にある）。どちらもトップから、≡ のメニューのリンクで移って始める:

| ページ | 操作 | 直す前 | 正しいとき |
|---|---|---|---|
| 放送対局 `/live/` | 検索欄の右のアイコン → 「年」→「2025年」→ 戻る | ページごと戻る | シートだけが閉じ、2025年の一覧が残る |
| 順位変動 `/houou/race/`（鳳凰戦のトップから移る） | 題名 → 「C」→ 戻る | ページごと戻る | シートだけが閉じ、C1 の順位表が残る |

## 手順
1. つながるかだけを見る: シミュレータの起動 → `safaridriver` のセッション → 1ページ開いて画面を撮る、まで。使うのは Mac に入っている Xcode・`safaridriver` と、Python の標準ライブラリだけ。動かなければ、作り込まずに原因を書いて手順3へ進む
2. 動けば、2つの操作を直す前と後の版で流す。「戻る」は、WebDriver の戻る・Safari の ‹ ボタン・左端からのスワイプの3通りを試し、できたものとできなかったものを分ける。直す前の版で不具合が再現しない起こし方は、確かめに使えないものとして書く
3. ワークフローと試しのスクリプトを作業ブランチから消し、上の決定を docs/decisions/operations.md に書く（SRV-86 の節の該当の行に、置き換えの印を付ける）。ログと決定だけをマージする

## 止まる条件
- Mac の合計が40分に届いた、または次の1回で超える見込み（途中でも試しを終え、そこまでの結果で手順3へ進む）
- 作業ブランチの push でワークフローが起動しない、またはワークフローのファイルの push が権限で拒否された（cloudflare には入れず、報告して止まる）
- パッケージ・外部の action（既に使っているもののほか）・Secret が要る（足さずに、そこまでの結果で手順3へ進む）
- 手順3の後の差分が docs/logs と docs/decisions の外に出る
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。次を「経過」に入れる
  - 2つの操作 × 直す前・後 × 「戻る」の起こし方の結果の表
  - かかった分と費用（run ごと）、1回の所要時間、不安定だった点
  - docs/logs と docs/decisions から拾える、平野さんに頼んでいた実機の確かめのうち、これで代われるものと代われないもの（MBF-06 のほかに。直近2週間の範囲でよい）
  - 続ける・やめるの推奨と理由、続けるときの1回あたりの費用。判断は平野さんなので、「未確認の項目」に書いて止まらずに完了する
- 画面の画像はコミットしない。Actions の artifact に保存期間1日で置き、Code が見て、見えた形を文で書く
- 平野さんの実機の結果がログか docs/decisions に既にあれば、シミュレータの結果と見比べる。無ければ待たない
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-MBF-07.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4961e20a）: https://github.com/retroeater/mj-logs/tree/main/guide/4961e20a

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4961e20a/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/9874d967.md
