# Claude for Chrome で mj を読むとき（チャット側、PC）

チャット側の主な読み方は、mj を読み取りでつないだ `git clone` と REST（`docs/notes/chat-side-operations.md`「読み方」）。この文書は、PC で Claude for Chrome を使い
private の `retroeater/mj` をブラウザで読むときの補助の手順。**Chrome を使う前にこの文書を読む。**
事例と確かめた日付は `docs/notes/handover-archive-2026.md`「docs/notes/chat-side-operations.md から」。

## 使い方

- **Chrome は平野さんが用意した「Claude」プロファイル（接続名「Claude in Chrome」）で使う。** 平野さん自身のプロファイルは使わない
- **1つの確認につき、ブラウザの操作は1回（タイムアウト4分）まで。** タイムアウトしたら同じ操作をやり直さず、
  `docs/notes/chat-side-operations.md`「読み方」に切り替える（待つより速い）。
  **後で別の確認をするときは、また1回試してよい。** 一度のタイムアウトを理由に、その会話でブラウザを使うのをやめない
  この規則は GitHub の mj を読むときのもの。**Cloudflare ダッシュボードの API の読み（`docs/notes/cloudflare.md`「Chrome からダッシュボードの API を読む」）には適用しない**（2026-10-12 に十数回の操作で問題なかった）
- 応答しなくなる事象は一時的なもので、恒久的な故障として扱わない（navigate は通るが get_page_text / screenshot / find だけが
  4分でタイムアウトする形がある。Claude Desktop の再起動では直らないことがある）
- **タブを閉じる操作はタイムアウトしやすい。** 閉じられずに残ったタブは、平野さんが閉じてよい
- **タブのグループは、会話のターンをまたぐと無効になることがある。** URL を指定して開き直すほうが確実
- **本番（ryoei.pro）のページを Chrome のタブから一括で取得しない**（`fetch` のループ・タブを次々に開くこと。確かめは数件まで）。#124 のレート制限（同じ IP から HTML を1分30回）に当たり、平野さんの回線にチャレンジ・429 が返るため
- **拡張機能のネットワークの読み取りの状態コードは、ブラウザが止めた通信（CSP など）でも HTTP の応答のように見えることがある**（2026-11-01、CSP に止められたビーコンの送信が 503 と出た）。通信の失敗を報告する前に、同じタブの JavaScript で `securitypolicyviolation` を拾いながら同じ先へ送り直し、CSP の違反か実際の応答かを分ける
- **Cloudflare のダッシュボードの画面が「Still loading…」のまま・404・「An updated version of this page is available」になったら、「読めない」と報告する前に、(1) 10〜20秒待って読み直す (2) サイドバーのリンクから開き直す (3) URL を開き直す、を1回ずつ試す**（2026-12-01 の月次チェックで、AI Crawl Control・Synthetic monitoring・Analytics・Observability の Usage がこれで読めた。URL を推測で組み立てず、サイドバーのリンクの href を読む）
- **Bing Webmaster Tools は、Microsoft にサインイン済みでも Webmaster Tools の右上の「Sign in」からアカウントを選ぶまで開けない。** アカウントの候補が複数出たら選ばず、どれで入るかを平野さんに聞く（2026-12-01。ryoei.pro は ryoei.net の Microsoft アカウントで開けた）。Recommendations の URL は `/webmasters/seoreports`（`/webmasters/recommendations` は「No pages found」）

## GitHub のファイルを読むとき（確認済みの挙動）

- **raw 表示か、blob 表示（Markdown を描画した表示。`?plain=1` を付けない）を開き、get_page_text で本文全体を取る。**
  40KB 台のファイルも1回で取れている
  - raw 表示: `https://github.com/retroeater/mj/raw/<ブランチまたはSHA>/<パス>` を開くと、トークン付きの raw.githubusercontent.com に移動する
  - **`?plain=1` 付きの blob 表示では、get_page_text はファイルのメタ情報しか返さない。**
    Markdown 以外のファイル（`.py` など）は、`?plain=1` を付けない blob 表示でもメタ情報（行数・サイズ）しか返らない
- **github.com を開いた状態の JavaScript から、raw を fetch できる。** 本文をチャットに返さず、統計や一部分だけを返せる。
  `/retroeater/mj/raw/<ブランチ>/<パス>` を fetch すれば、ページの表示を待たずに中身を取れる（work/ ブランチのログも読める）
- **javascript_tool の戻り値は長いと切り詰められる。** 上限は一定でなく、約1,000字で `[TRUNCATED]` になったことがある
- **`?` `&` `=` を含む出力はブロックされる。** 返す前に別の文字へ置き換える
- **重い処理は打ち切られる。複数ファイルを回す処理は書かず、1回の操作では1ファイルだけを扱う。**
  複数ファイルを連続で fetch した直後に、次の操作が4分のタイムアウトになった例が複数ある（因果は未確認）
- ブランチの検索は `https://github.com/retroeater/mj/branches/all?query=<語>`
- **Issues の検索結果の一覧は get_page_text では取れない。** JavaScript で `[role=listitem]` の中のリンクを拾う
- **ブランチ名で開いた内容は最新とは限らない。** 「未反映」と判断する前に、コミットSHA指定で開くか Claude Code 側に確認してもらう
  （ブランチ名で開いて、push 済みの変更を「未反映」と誤報した例が2回ある）
- **変更の前後を読み比べるときは、コミットの差分（`https://github.com/retroeater/mj/commit/<SHA>.diff`）を開いて get_page_text で読む。**
  比較ページ（`/compare`）は差分が読み込まれず、コミットの一覧しか取れない
- ブランチ名で mj を開くときは、ログの `## 報告` の「ログ:」の URL を使う（推測して組み立てない）

## 公式サイトなどのページの画像を読むとき

- **ページの画像（表・組み合わせ表）は WebFetch では読めない。画像に答えがありそうなら「未確認」で止めず、Chrome で画像の URL を開いて読む**

## 上の方法で読めないとき

- `?plain=1` 付きの blob 表示を開き、JavaScript で `#read-only-cursor-text-area` の `value` を読む。
  戻り値が切り詰められるため区切って返す。作業ログは末尾の `## 報告` 節から読むと速い
- **作業ログも、まず `?plain=1` を付けない表示 + get_page_text を試す。** どちらの読み方もタイムアウトした例と、
  もう片方で読めた例の両方がある。**どちらかが駄目ならもう片方を試す**
