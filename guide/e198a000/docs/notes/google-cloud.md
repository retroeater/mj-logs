# Google Cloud の設定（公開してよい設定だけ）

Google Cloud（Google Maps Platform を含む）の設定値をまとめる文書（2026-11-04 の決定、CHAT-1104-LGN-29・32）。Cloudflare の `docs/notes/cloudflare.md` と同じく、画面で設定を変えたら手で直す。

**載せるのは公開してよい設定だけ**: コードが呼ぶ API・割り当て・請求の形・無料の枠と単価・変えたときの手順。
サービスアカウント・API キー（名前・制限・共有先・Secret 名）、プロジェクトの ID・番号、スプレッドシートの ID は書かない（#601 の台帳。docs/notes は public の mj-logs に写るため）。

## 請求

- Google Maps Platform（Places API (New)）は従量課金で、月額のプランは使わない（2026-10-17 の決定）
- 費用の歯止めは割り当て（下の表）と、スクリプトの呼び出しの上限の定数（`scripts/convert_x_posts.py` の `PLACES_MAX_CALLS`・`CLOSED_MAX_CALLS`）

## コードが呼ぶ API

コードとワークフローから洗い出したもの（2026-12-18、CHAT-1218-GWS-01・02）。どれも今の実行で呼べているので有効になっている。画面の「有効な API」の一覧そのものは、セッションからは見られない。

| API | 呼ぶ所 |
|---|---|
| Google Sheets API (v4) | `scripts/lib/sheets.py`（読み取り）・`scripts/lib/sheets_write.py`（書き込み）・`scripts/check_sheets_reader.py`（読み取りの確かめ。lib/sheets.py を通さず直接呼ぶ）・質問欄の Worker の週次の書き出し（`workers/ask/src/weekly.mjs`） |
| Google Drive API (v3) | `scripts/fetch_x_posts.py`（編集できるかの確かめ）・`scripts/lib/ryoei_book.py` |
| Google Calendar API (v3) | `scripts/lib/gcal.py`（呼ぶのは `scripts/fetch_yotei.py`・`scripts/sync_live_calendar.py`・`scripts/sync_dojo_calendar.py`・`scripts/sync_books_calendar.py`・`scripts/mark_issue_events.py`・`scripts/generate_pro_pages.py`）・`scripts/sync_birthday_calendar.py`（gcal を使わない）。`generate_pro_pages.py` は、シートの読み取りに使う鍵で道場部ゲストの公開カレンダーを読む（`calendar_session`、calendar.readonly） |
| Search Console API (webmasters v3・URL 検査は searchconsole v1) | `scripts/fetch_gsc.py`・`scripts/inspect_gsc_urls.py`（URL 検査、`urlInspection.index.inspect`） |
| YouTube Data API (v3) | `scripts/fetch_youtube_channels.py`・`scripts/fetch_youtube_meta.py`・`scripts/fetch_live_channel_raw.py`・`scripts/research_candidates.py`（kind G のチャンネルの確かめ。URL は fetch_youtube_channels.py のもの） |
| Places API (New) | `scripts/convert_x_posts.py`（Text Search の place_id だけ〈項目 `places.id`〉、Place Details の `businessStatus` だけ〈mode closed、#664〉） |
| Maps Experience agent tools（`mapstools.googleapis.com`、Resolution API） | `scripts/convert_x_posts.py` の mode resolve（`resolveMapsUrls` だけ。手動実行で地図の URL を place_id にする、#723）。鍵は Places と同じ（2026-12-08 に平野さんが API を有効にし、鍵の API の制限に足した。2026-12-08 の呼び出しで、`www.google.com/maps/place/...` と `maps.app.goo.gl` の共有リンクの形が通るのを確かめた） |

## 割り当て（Places API (New)）

画面: https://console.cloud.google.com/apis/api/places.googleapis.com/quotas

| メソッド | 1日 | 1分 | 1分・ユーザーごと | 確かめた日 |
|---|---|---|---|---|
| GetPlaceRequest（Place Details） | 3,000（2026-11-04 に 125,000 から下げた。呼びすぎたときの費用の歯止め） | 600 | 無制限 | 2026-11-04（平野さんが画面で） |
| SearchTextRequest（Text Search） | 1,000（2026-10-19 の決定で変換のあいだ 3,000 に上げ、済んだら 1,000 に戻すとした値。戻し済み） | 600 | 無制限 | 2026-12-08（平野さんが画面で） |
| SearchNearbyRequest（Nearby Search） | 要確認（同上。2026-10-29 の決定で使わなくなった） | 要確認 | 要確認 | — |

- 1日の割り当ては太平洋時間の0時に0へ戻る（https://cloud.google.com/docs/quotas/overview 、2026-12-03 更新）
- Resolution API（mode resolve）の呼び出しは、上の SearchTextRequest の1日の行に数えられない（2026-12-08 に確かめた。区切りから平野さんが画面を見た 2026-12-08 9:19 JST ごろまでに、Text Search は run-daily の変換〈run 47897268749〉の 8回、Resolution は手動の mode resolve の 6要求〈resolveMapsUrls・resolveNames〉で、画面の1日の使用量は 8。CHAT-1208-MAP-07）。どの行に数えられるか（Maps Experience agent tools の別の行か）は未確認。1分の上限は 1プロジェクト 600 要求で、1要求に 20件まで入れても1回と数える
- 2026-11-04 に、閉業の判定（mode closed、CHAT-1104-LGN-28）の本番の2回で GetPlaceRequest の1日の 3,000 に 100% 達した（1分は 43%）。1回の判定は約 1,700回呼ぶので、失敗した実行を同じ日にやり直す前に、割り当てと指標の画面で使った回数を確かめる（docs/notes/log-page.md の閉業の項）
- ほかの API（Sheets・Search Console・YouTube Data）の割り当ての値は記録していない（Calendar・Drive は下の「割り当て（Calendar API・Drive API）」）。Sheets API の1分あたりの読み取りの上限の 429 は #662 で対策して閉じた（docs/notes/sheets-reader.md「段取りと今の状態」5.。再発したら新しい issue）

## 割り当て（Calendar API・Drive API）

Standard（無料の既定の階層）の REST の上限。2026-12-18 に Google の原文で確かめた（CHAT-1218-GWS-01）。出典: https://developers.google.com/workspace/calendar/api/guides/quotas ・ https://developers.google.com/workspace/drive/api/guides/quotas （どちらも最終更新 2026-12-12 UTC）・ https://developers.google.com/workspace/guides/quota-usage-tiers?hl=ja （2026-12-09 UTC）。

| API | 1分・1プロジェクト | 1分・1ユーザー・1プロジェクト | 1日 |
|---|---|---|---|
| Calendar API | 10,000 要求 | 600 要求 | 記載なし |
| Drive API | 1,000,000 クォータ単位 | 325,000 クォータ単位 | 1プロジェクトの下り 1 TiB（まだ適用されていない） |

- 2026-12-18 に平野さんが画面（https://console.cloud.google.com/workspace-api の「概要」「ダッシュボード」）で確かめた値（CHAT-1218-GWS-03。セッションからは見られない）:
  - 現在のティアは Standard。Sheets・Calendar・Drive の3つの API は同じ1つのプロジェクトに載り、プロジェクトは Workspace の組織（ryoei.net）の下にある
  - ダッシュボード（30日）: Calendar API・Drive API とも予測される影響は「低」（影響が大きい・中程度のエンドポイント 0、小さいもの 2）。プロジェクト・ユーザーの割り当て使用量 0%、プロジェクトのスロットリング 0。Drive の下り 3.01 MiB / 1 TiB（0%）
  - 概要の過去30日のリクエスト: Sheets API 77,353・Calendar API 1,373・Drive API 429（グラフの凡例で1日 Sheets 871・Calendar 15・Drive 4）。Sheets は 2026-12-06 ごろに1日 約9,000 のピーク（グラフの読み取りで、正確な値ではない）
- 1日の呼び出しの見込み（コードとワークフローから数えたもの。実測ではない、CHAT-1218-GWS-01）: Calendar はふだんの日で読み 15〜20回前後・書き 0〜数十回、Drive は 2〜数回。上の画面の1日あたりと同じ桁
- 内部使用の例外は申告せず、Scaled ティアにも登録しない（2026-12-18 の決定。理由は docs/decisions/automation.md「2026-12-18（CHAT-1218-GWS-03）」）
- Sheets API の REST は、階層（Standard・Scaled）の対象に挙がっていない（2026-12-18 の時点。REST の階層の対象は Gmail・Calendar・Drive だけ）
- 2027-02-01（Workspace AI ツール追加条項の発効）・2027-04-01（Standard の上限の適用と Scaled の課金）の変更と、その判断は #786

## 無料の枠と単価（Places）

Google の料金表（https://developers.google.com/maps/billing-and-pricing/pricing 、最終更新 2026-11-02 UTC）で 2026-11-04 に確かめた。単価は USD・1,000回あたり、無料の枠を超えて 100,000回までの段。

| 使い方 | 区分（SKU） | 月の無料の枠 | 単価 |
|---|---|---|---|
| Text Search で place_id だけを取る（mode all） | Text Search Essentials (IDs Only) | 無制限 | — |
| Place Details で `businessStatus` だけを取る（mode closed、毎月1日） | Place Details Pro | 5,000回 | $17.00 |
| Resolution API で地図の URL を place_id にする（mode resolve、手動） | Text Search Essentials (IDs Only)（費用はかからない） | 無制限 | — |

- Resolution API の課金が Text Search Essentials (IDs Only) で費用がかからないことは、Maps の AI の利用と課金のページ（https://developers.google.com/maps/ai/usage-and-billing 、最終更新 2026-11-11 UTC）で 2026-12-07 に確かめた（#723）
- `businessStatus` が Place Details Pro に入ることは、Places API (New) の Data fields のページ（https://developers.google.com/maps/documentation/places/web-service/data-fields ）で確かめた（2026-11-04）
- 区分は要求の項目（`X-Goog-FieldMask`）で決まる。項目を足すと上の区分に上がることがあるので、足す前にこの表と料金表を見る

## 設定を変えたとき

- Google Cloud の画面で割り当て・有効な API・請求を変えたら、この文書の値と確かめた日を直す（決定は docs/decisions/ にも足す）
- 認証情報（サービスアカウント・鍵・API キーの制限・共有先）を変えたときは #601 の台帳を直す（この文書には書かない）
- 料金表の単価・無料の枠は Google が変えることがある。区分や呼ぶ回数を変えるときは料金表を確かめ直し、上の表の日付を直す
