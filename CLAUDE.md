# 悠三堂 有機JAS記録アプリ（kiroku）

畑での作業・加工・格付を記録し、有機JASの認証と検査に使う記録を残すためのアプリ。
利用者は3人（礒﨑・ジェフ・ヴィンセント）。主にスマホから、圏外の茶畑でも使う。

- 本番: https://kiroku.isozaki-f67.workers.dev
- Cloudflare Worker 名: `kiroku` / D1: `yusando-jas`（id `7fa0a30a-d63d-47dd-8312-e633b69481b7`, APAC）
- リポジトリ: Yusandonatural/kiroku（main にpushすると Cloudflare が自動デプロイ）

## 構成

ビルド工程なし。`wrangler.toml` の assets 設定で `public/` をそのまま配信し、`/api/*` だけ Worker が処理する。

```
src/worker.js   API（認証・同期・iCal・バックアップ・手書き写真のAI読み取り）。依存ライブラリなし
public/index.html  アプリ本体。HTML/CSS/JS を1ファイルに同梱（約4,500行）
public/sw.js    Service Worker。リリース時に VERSION を上げる
schema.sql      D1 のテーブル定義（records / masters / settings / audit）
```

手書き写真の読み取り（`/api/ai-read`）は Claude API を `fetch` で直接呼ぶ（モデル `claude-opus-5-5`）。
Worker のシークレット `ANTHROPIC_API_KEY` が必要で、無いと `no_key` を返し、アプリは「AIの設定がまだです」と出す。
読み取った下書きは保存せず、栽培・加工の入力フォームに入れて人が確かめてから保存する（記録は後から直せないため）。

## データの考え方

記録は4種類。`records` テーブルに `kind` と JSON の `body` で入る。

| kind | 内容 | ロット番号 |
|---|---|---|
| log | 日々の作業（収穫量は圃場ごと） | H-/U-（未申請圃場はU） |
| proc | 加工（荒茶→仕上げ→選別→粉砕） | A- / S- / P- / M-（有機でないものは AU- のようにUが入る） |
| grade | 格付・小分け | G- |
| clean | 洗浄・切替（加工の認証に必要） | なし |
| ship | 出荷（納品書を出す元） | なし。納品書番号は YYYYMMDD(+連番) |

圃場・機械・工場・作業者は `masters` の `all` に1行のJSONで入る。
ロットは「1圃場=1ロット」で、収穫→荒茶→仕上げ→格付までロット番号でつながる。

## 気をつけること

- **MASTER_REV を安易に上げない。** 上げると `load()` が SEED から圃場・機械を入れ直すため、
  本番にある19筆（移行時にSQLで追加した分を含む）が7筆に戻り、それが同期で本番へ書き戻される。
  ラベルだけ更新したい場合は mastersDirty を立てる方法を使う。
- 日本語と英語を必ず併記する（`<span class="ja">`/`<span class="en">` のペア）。海外のスタッフが使う。
- 外部ライブラリを足さない。オフラインで動くことが要件。Excel書き出しも自前のZIP+XMLで作っている。
- 同期は updated_at の新しい方が勝つ（last-writer-wins）。サーバ側で古い更新は弾く。
- 記録は記録タブのカレンダーから開いて直せる・削除できる。直すと同じ id のまま上書きし、`edits` に直した人・時刻・直す前の内容を残す。
  削除は端末から消して `store.trash` 経由で `deleted=1` として同期する（サーバには本文ごと残る）。後の工程や格付に使われている加工ロットは削除できない。
- 認証はチーム共通の合言葉（PBKDF2）+ 名前。セッションはHMAC署名のcookieで180日。
- リリースのたびに `public/sw.js` の `VERSION` を上げる（上げないと古い画面が残る）。
- 出荷(`ship`)は「何から出したか」を `items[{src,id,sub,kg,lot,name,fieldId}]` で持つ。src は log(収穫の圃場ごと)・proc(加工ロット)・grade(格付ロット)。
  出せる量は元の数量から出荷済み(と加工ロットなら格付済み)を引いて出す。出荷済みのものは元の記録を削除できない。
  納品書は記録タブで出荷を開く→「納品書を出す」、または出荷タブの「直前の出荷の納品書」。生葉だけの出荷は収穫日・収穫量・圃場名・圃場住所の様式、
  それ以外は納品日・品名・数量・ロット番号の様式で出る。JASマークと社印の画像は台帳タブから入れ、IndexedDB(`noteMark`/`noteSeal`)に端末ごとに持つ。
- 出荷先は masters の `all` の `buyers` に入る(MASTER_REV とは無関係に増やせる)。
- 書き出しタブの「格付管理記録」は申請年度(10〜9月)で、格付実績・格付記録・出荷記録・シール受払の4シートのExcelを出す。
- 台帳タブは農産と加工に分かれる。`#view-master` のカードの `data-side` で振り分け、付いていないカード（作業者・カレンダー・同期）は両方に出る。

## 確認のしかた

ローカルに静的サーバを立てて Playwright で見るのが早い。`/api/*` はスタブで返す。

```
cd public && python3 -m http.server 8931
# 別シェルで Playwright から http://localhost:8931/index.html を開き、
# page.route('**/api/**', ...) で {setup:true, member:'...', ok:true, records:[], masters:{}} を返す
```

D1 の本番データは Cloudflare の MCP か `npx wrangler d1 execute yusando-jas --remote` で確認できる。

## いまの状況（2026-10）

- 加工（製茶）の有機JAS認証はこれから申請予定。「洗浄」タブと申請書の加工シートはそのために作ってある。
- 台帳タブの「加工の申請書」は、B様式(63シート)の Excel を IndexedDB の `templateB` に置き、`store.app.b` の台帳(製品・施設・機械・配合・工程)で書き換える。
  製品は B-J の並び順が番号で、その番号のシート(B-F-n / B-G-n / 【小】も同じ)に名称と番号を揃えて書く。工程の数を変えると B-G の矢印の図は合わないので注意が出る。
  製品の `procedure` は B-G より詳しい手順書で、申請書には書かず「製品ごとの手順書」として別の Excel に出す。Excel に無いので、再読み込みでは商品名で引き継ぐ。
  B-A・B-B・B-D・B-H と規程の本文は書き換えない。「トレース資料と記録」は格付ロットから原料までさかのぼった表と加工記録の一覧を別ファイルで出す。
- 台帳タブの「継続申請書の下書き」は、申請書A-Jと同じセル位置でExcelを書き出す。
- 「提出した申請書を土台にして書き出す」は、前回の申請書(HOAS様式23シート)を端末の IndexedDB に置き、
  記録と台帳で埋まる欄だけをセル単位で書き換えて返す（地図・図面・押印欄はそのまま。未変更の zip エントリは圧縮のままコピー）。
  シートは名前の先頭(A-申請/A-A/A-B/A-E/A-F/A-G/A-J)で見分け、A-J・A-E は列Aのラベルと通称名で行と圃場を探す。
  担当者・組織図・委託先・施設・圃場の周りは `store.app`（masters の `app`）に入る。
- record.yusando.com を当てたいが、yusando.com のDNSが Route 53 のため Worker のカスタムドメインが付けられない。
  使うなら yusando.com のDNSを Cloudflare に移す必要がある。
- 2025年度の申請書では小麦奥（BTF①-A）の収穫量が空欄だが、作業日誌には2025年5月に548kgの記録がある。要確認。
