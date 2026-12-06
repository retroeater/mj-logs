# CHAT-1206-MCE-01

- 着手日時: 2026-12-06
- 対象issue: #619
- ブランチ: work/1206-mce
- 着手時HEAD: e0183010e

## 指示

【Claude作成】Claude Code 向け指示：CI の pip が CVE-2026-133949（同梱の certifi に危殆化した eMudhra の証明書）に当たるかを run のログで確かめ、#619 にコメントする Chat-Ref: CHAT-1206-MCE-01 マージ: ドキュメントのみ（ログ）なので完了報告のうえ cloudflare へ入れてよい〈調査だけの指示〉 貼る時機: いつでも 共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-mce の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。 作業ブランチ: クラウドセッションで実行する。work/1206-mce を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-mce origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる 作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
朝の報告（2026-12-06）の脅威情報で、CVE-2026-133949（pip 26.2.2 より前に同梱の certifi が、危殆化した eMudhra の中間証明書を含む。CRITICAL。2026-11-20 公開）が ryoei.pro の CI に当たるかが要確認になった。CI の実際の pip・certifi の版を run のログと設定ファイルで確かめ、事実を #619 に残す。コードも文書も変えない。
決定（2026-12-06、平野さん）

* この確かめを指示文にして Code に run のログで版を確かめさせ、セキュリティの系列の issue に書かせる

前提（チャット側。平野さんの決定ではない）

* 一次情報: https://mail.python.org/archives/list/security-announce@python.org/thread/4234WU4ONSVWPT3BIGG6TOJO2UFE26Y6/ （影響は pip 26.2.2 より前。対処は pip を 26.2.2 以上へ上げる、または Python 自体を拒否リストを持つ版へ上げる〈CVE-2026-115557〉、または安全な pip をハッシュ固定。単体の certifi の修正版と悪用の有無は未確認）。関連: https://github.com/advisories/ghsa-6q48-6c7w-9gw2 （要確認）
* CI の Python は `.github/actions/setup-python/action.yml`（actions/setup-python v7.1.0、版は `.github/.python-version`）で入り、同じ部品の段で `pip install $PACKAGES` する。check-assets.yml も setup-python を直に使う（origin/cloudflare で確かめた。ほかに pip を使う場所があるかは要確認）
* 渡し先: #619「#598 の残り（CI の依存の版・mj-ask の 404/405 の nosniff・質問欄の写真の scheme）」（open。題が「CI の依存の版」を含む）。セキュリティの系列（SEC・PCR）の持ち物。題・中身が合わなければ新規起票に切り替える
* 単体の certifi（requests が使うもの）は pip install のたびに PyPI の最新が入る見込み（要確認。版の固定があればその版）

手順

1. #619 の本文と直近7日のコメントを読む。同じ趣旨（CVE-2026-133949 / eMudhra / certifi）のコメントがあれば足さずに止まる。#619 の題・中身が CI の依存の版と合わなければ、同じ主題の issue をクローズ済みも含めて検索し、無ければ新規起票に切り替える（ラベルは付けない）。#619 に他セッションの着手中コメントがあっても、コメントの追記だけなので止まらず進めてよい（ログに書く）
2. 確かめる（読むだけ。ワークフローを起動しない）:
   * `.github/` と `scripts/` で pip・setup-python・requirements・certifi・ハッシュ固定（`--require-hashes`）を使う箇所の一覧（ファイルと行）
   * cloudflare の直近の成功した run のうち、setup-python の部品を使うジョブ（run-daily・regenerate-page・check-assets から1つずつ。無ければある分）のジョブのログ（`gh api repos/retroeater/mj/actions/jobs/<job_id>/logs`）から、Python の版、pip の版（setup-python の出力・pip install の行）、入った certifi の版（`Successfully installed`・`Requirement already satisfied` の行）。run の ID とジョブ名を表にする
   * ログで pip の版が出ないときは、setup-python v7.1.0 が入れる Python の版に同梱の pip の版を、一次情報（actions/python-versions のマニフェスト等）で確かめ、確かめられなければ「未確認」と書く
3. #619 にコメントする。文面は「【朝の報告からのフォロー（CHAT-1206-MCE-01、2026-12-06）】」＋事実（CVE と一次情報の URL、手順2の表〈run の ID・ジョブ名・Python・pip・certifi の版〉、pip を使う箇所の一覧、26.2.2 より前に当たるかの判定）＋頼むこと（当たるなら SEC の系列で直し方〈pip を上げる段を足す・Python を上げる・ハッシュ固定〉を平野さんに諮る）＋「返事はこの issue に。朝のチャットは追わない」。issue の本文・状態・ラベルは変えない

止まる条件

* 手順1の同じ趣旨のコメントがある
* 前提（setup-python の部品の場所と pip install の段）が origin/cloudflare の実物と食い違い、どこで pip を使うか決められない
* 変更が docs/logs と docs/decisions/ の外に出る

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順2の表は全件で書く（「略」にしない）
* マージは冒頭の「マージ:」の行のとおり（変更の範囲は docs/logs と docs/decisions/ のみ）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-MCE-01.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- Chat-Ref の重複: origin の全ブランチのコミットと docs/logs に `CHAT-....-MCE` なし。`MCE` は最初の指示で重複なし
- 作業ブランチ: リモート・ローカルとも `work/1206-mce` なし → `git checkout -b work/1206-mce origin/cloudflare`
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも揃っている
- #619: open（分野: セキュリティ）
- 0章ゲート: 実装を含まない調査だけの指示のため対象外

## 報告

- 状態:
- ブランチ:
- ログ:
- 比較URL:
- 確認用URL:
- マージ:
- issue:
- 判断が必要なこと:
- 未確認の項目:
- エラー:

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj a356accb）: https://github.com/retroeater/mj-logs/tree/main/guide/a356accb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/a356accb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e0183010.md
