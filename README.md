# lala-food-feed

從拉拉熊（[@zeke_6973](https://www.threads.com/@zeke_6973)）的 Threads 貼文、留言與收藏清單自動整理的店家資料。

- 說明頁：https://poterpan.github.io/lala-food-feed/
- 最後更新：2026-12-09 06:06（台灣時間）；更新頻率：每天 03:30、12:30、18:30、22:30（台灣時間）

## v1：標準格式（推薦）

| 網址 | 內容 |
|---|---|
| [`v1/venues.json`](https://poterpan.github.io/lala-food-feed/v1/venues.json) | 所有店家：Threads 上有證據的，加上拉拉熊收藏清單裡的。每家都標明依據（吃過、推薦、收藏） |
| [`v1/recommendations.json`](https://poterpan.github.io/lala-food-feed/v1/recommendations.json) | 社群推薦：網友推薦給拉拉熊、他還沒吃過的店，依推薦人數與他的反應（想去、記下來）排序 |
| [`v1/brands.json`](https://poterpan.github.io/lala-food-feed/v1/brands.json) | 連鎖品牌層級的推薦（拉拉熊推了某品牌但沒說哪間分店），附必點、原話、已知分店 |
| [`v1/evidence.json`](https://poterpan.github.io/lala-food-feed/v1/evidence.json) | 每一條證據：哪家店或品牌、拉拉熊或網友、立場、拉拉熊原話（逐字）、原文連結、日期 |
| [`v1/posts.json`](https://poterpan.github.io/lala-food-feed/v1/posts.json) | 拉拉熊提到店家的每篇貼文與回覆，以及各自連到哪些店（venue_ids；正式介紹的店在 about_venue_ids）；回覆別人留言的，reply_to 帶那則留言（帳號、內文、連結） |
| [`v1/meta.json`](https://poterpan.github.io/lala-food-feed/v1/meta.json) | 產生時間、各項數量、因條件不足沒收錄的店與原因 |
| [`v1/schema/`](https://poterpan.github.io/lala-food-feed/v1/schema/) | 以上檔案的 JSON Schema |

## lala/：lala-food 相容格式（由 v1 產生）

| 網址 | 內容 |
|---|---|
| [`lala/data.js`](https://poterpan.github.io/lala-food-feed/lala/data.js) | 只用 v1 產生的完整版：已去過＝拉拉熊吃過，愛心＝他的收藏清單 |
| [`lala/posts.js`](https://poterpan.github.io/lala-food-feed/lala/posts.js) | 只用 v1 產生：每家店（CID）對應的拉拉熊貼文與回覆（他自己提到這家店的發言） |
| [`lala/extra.json`](https://poterpan.github.io/lala-food-feed/lala/extra.json) | 格式同 lala-food 的 extra.json；是完整清單，不是差異，update.mjs 合併時會跳過已有的店 |
| [`lala/notes.json`](https://poterpan.github.io/lala-food-feed/lala/notes.json) | 必點品項與拉拉熊原話心得，格式同其 notes.json |
| [`lala/posts.json`](https://poterpan.github.io/lala-food-feed/lala/posts.json) | lala-food 清單上的店對應的拉拉熊貼文與回覆（純 JSON，依 URL 去重合併） |
| [`lala/merged/data.js`](https://poterpan.github.io/lala-food-feed/lala/merged/data.js) | lala-food 目前的 data.js 套用上面 extra 後的結果（保留其手動修改） |
| [`lala/merged/posts.js`](https://poterpan.github.io/lala-food-feed/lala/merged/posts.js) | lala-food 目前的 posts.js 併入新找到的貼文 |

## `v1/venues.json` 主要欄位

| 欄位 | 說明 |
|---|---|
| `id` | 店家 ID：Google 地點 CID（與 lala-food 同一套）；中國大陸的店用高德，為 amap:<高德 POI ID> |
| `cid` | Google 地點 CID；中國大陸（高德）的店為 null，lala/ 相容檔案不收這些店 |
| `place_id` | Google Places place_id；只來自收藏清單的店、高德的店為 null |
| `amap_id` | 高德 POI ID（中國大陸的店），其餘為 null |
| `maps_url` | 開啟地圖的連結：Google 地圖，或中國大陸的店用高德的網頁版店家頁（頁面上有開 App 的按鈕） |
| `name / address / city / lat / lng / category` | 店名、地址、縣市（台灣以外是城市或國家，如廈門、澳門、日本；都比不到才是「其他」）、座標、分類 |
| `brand` | 所屬連鎖品牌（不是連鎖則為 null） |
| `author.visited` | 拉拉熊說過或照片顯示他吃過 |
| `author.recommends` | 拉拉熊本人的推薦多於負評為 true，相反為 false，沒表態為 null |
| `author.planned` | 拉拉熊說想去、記下來、還沒去（沒吃過時才為 true）；他對網友推薦回「我要吃」「記下」只算想去，不算推薦 |
| `author.saved / saved_at / saved_note` | 是否在拉拉熊分享的任一 Google 地圖清單、加入時間（Unix 秒）、他在清單上的備註 |
| `author.lists` | 在哪幾份清單：id、title、meaning（saved＝收藏；recommended＝他說平常會去吃，算吃過且推薦） |
| `basis` | 依據：threads（Threads 上有提到）、saved_list（在收藏清單） |
| `tier` | 分級：author_visited 拉拉熊吃過 › author_endorsed 拉拉熊推薦 › community_recommended 網友推薦（推薦多於差評）› author_saved 只在他的清單 › mentioned 只被提到 |
| `community` | 網友推薦：推薦次數、推薦人數（不同網友，不公開帳號）、拉拉熊的反應（visited/planned/not_yet/unknown）、是否他自己發問、網友推薦的品項、差評次數（negative）。拉拉熊沒提過、只有網友差評的店不收錄 |
| `names_in_threads` | Threads 上出現過的寫法與次數 |
| `stance` | 誰說了什麼：author:* 是拉拉熊，other_user:* 是網友 |
| `items / quotes` | 必點品項、拉拉熊原話（逐字、已對照原文，附連結） |
| `branches / branch_count` | 品牌（沒指定分店的連鎖）：branch_count 是找到的分店數（null：大型連鎖、海外，或沒有算）；5 家以內時 branches 列出每家分店與座標，地圖可以每家都標；超過 5 家 branches 為空，只在品牌清單顯示 |
| `dishes` | 菜品與評價：recommend 推薦、negative 踩雷、mixed 有褒有貶、mention 只提到；n 是被提到幾次。店家層是拉拉熊說的，community.dishes 是網友說的 |
| `post_urls` | 拉拉熊正式介紹這家店的貼文（lala/posts.js 另外也收他自己提到這家店的回覆） |
| `related_post_urls` | 所有跟這家店有關的拉拉熊貼文／回覆，包含只有網友在他串底下提到的情況 |
| `first_seen / last_seen / sources` | Threads 上第一次與最後一次提到的時間、所有原文連結 |
