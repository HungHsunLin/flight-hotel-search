# 用瀏覽器掃日期、查官網價（腳本被限流或要官網價時）

任何能導航並執行 JavaScript 的瀏覽器工具都適用（Claude Code 的內建瀏覽器、Playwright MCP）。
實測同一時段腳本連續回 "Verifying..."，瀏覽器查 60 多頁都正常。

## 什麼時候必須走這條

1. 腳本輸出 `⛔ 被 Google 限流`，或任何 0 筆而你準備說「沒有／查不到」
2. 使用者要**官方價**（航空公司官網、飯店官網）
3. **地方機場航線**（小松 KMQ、富山 TOY、岡山、高松⋯）——班次只在特定星期幾飛，
   必須逐日掃（見 SKILL.md〈地方航線只有特定星期幾〉）

## 1. 逐日掃描（每個出發日一頁）

用 `browser_batch` 把「navigate + javascript_exec」成對排進去，一次 7–10 個日期。
回程日 = 出發日 + 晚數。**晚數取 7 的倍數**時去回程是同一個星期幾，對週班航線最穩。

URL：`https://www.google.com/travel/flights?q=Flights%20from%20臺北市%20to%20小松市%20on%20<出發>%20through%20<回程>&curr=TWD&hl=zh-TW&gl=tw`
（中文要 URL encode）

起降點用城市名（「臺北市」「仙台市」）。`TPE` 不含松山（見 SKILL.md〈單次查詢〉）；機場代碼也比較常
整句解析失敗：實測 `TPE to SDJ` 有 4 個日期回首頁，其中一個重跑同一頁仍失敗，改成
`臺北市 to 仙台市` 四個都查到。

**不要在 q 裡加航空公司名或 nonstop**——實測 `on China Airlines nonstop`、`TPE TOY 長榮航空`
這類常整句解析失敗回首頁。抓全部結果後在 JS 裡過濾。

擷取 JS（每頁一份，導航會清掉 window 上的東西，不能定義一次重用）：

```js
await new Promise(r=>setTimeout(r,3500));
const LCC=/虎航|樂桃|捷星|酷航|亞洲航空|獅航|香港快運|越捷|春秋/;   // 不要廉航時用
const m={};
[...document.querySelectorAll('[role=link][aria-label]')].map(e=>e.getAttribute('aria-label')).forEach(a=>{
  const p=a.match(/來回總價 (\d+) 新台幣起。 搭乘(.+?)的直達航班。 星期., (\d+)月 (\d+) (\S+) 於/);
  if(!p) return;
  const k=p[2]+(a.includes('商務艙')?'(商務)':'');
  if(!m[k]||+p[1]<m[k][0]) m[k]=[+p[1],p[5]];
});
[document.title.slice(0,10), location.href.match(/on%20(\d{4}-\d\d-\d\d)/)[1], JSON.stringify(m)]
```

**判讀規則**：
- title 是「搜尋全球便宜航班…」首頁標題 → 這頁解析失敗，不是沒航班。用的是機場代碼就改城市名，
  已經是城市名就重跑同一頁（實測小松 4/1、4/3 重跑就有資料）
- 列表價是「來回總價 X 起」：去程直飛，回程可能是轉機、商務艙或別的班次湊出來的下限。
  要定案的日期走第 2 步確認

## 2. 查官網價（訂購頁）

流程：搜尋頁點去程 → 回程頁點回程 → `/travel/flights/booking` 讀「預訂選項」。
用 `[role=link][aria-label]` 的 `.click()`，不要點 `li`（點了沒反應）。

```js
const sleep=ms=>new Promise(r=>setTimeout(r,ms)); await sleep(4000);
const A='長榮航空';                                   // 航空公司（中文介面名稱）
const L=()=>[...document.querySelectorAll('[role=link][aria-label]')];
const ok=a=>a.includes('搭乘'+A+'的直達')&&!a.includes('商務艙');
L().find(e=>ok(e.getAttribute('aria-label'))).click(); await sleep(6000);
const ret=L().find(e=>ok(e.getAttribute('aria-label')));
if(!ret){ 'no economy direct return' } else {
  const r=ret.getAttribute('aria-label').slice(0,120); ret.click(); await sleep(7000);
  const t=document.body.innerText, i=t.indexOf('預訂選項'); [r, t.slice(i,i+300)] }
```

輸出裡 `透過<航空公司英文名>預訂航空公司` 那一行就是官網價（「航空公司」這個 badge
只有官網才有）。搜尋頁的「起」價不一定等於直飛來回的官網價：實測台北→大阪 4/10–4/17 中華列表
「起」NT$15,014，選直飛回程後官網價是 NT$16,877，差額來自搭配了另一個回程。所以要定案的日期
一定走完這一步；回程找不到經濟艙直飛，就照實回報。

## 3. 飯店官網價

`ghotel.sh` 抓不到時（限流、或單館名查詢回空），用 `gtsgen.py` 組 URL 開瀏覽器：

```bash
TS=$(python3 scripts/gtsgen.py "" "" 2027-04-06 2027-04-13 1 TWD)
# https://www.google.com/travel/search?q=<館名 URL encode>&ts=<TS URL encode>&hl=zh-TW&gl=tw&curr=TWD
```

館名精確時會直接跳到該館詳情頁。讀 `document.body.innerText` 中「所有選項」之後的區塊，
標「官方網站」那筆就是官網價（每晚、含稅）。**這只是官網的其中一個方案**——
官網還有會員價／連泊／含早方案，下訂前要提醒使用者進官網看全部方案。
