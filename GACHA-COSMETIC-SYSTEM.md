# 抽獎 × 造型系統 — 可重用設計藍圖

> 一套「賺 → 抽 → 開箱 → 收集 → 用第二貨幣買更稀有」的完整遊戲化模組。
> 從《餘溫 (Ember)》抽出來,做成**跨遊戲可直接搬**的規格書。
> 只要新遊戲有「抽獎 / 造型收集」,就照這份文件接上去。

版本:v1(對應 Ember v1.52)· 最後更新 2026-09-08

---

## 0. 一句話 & 核心循環

玩家在遊戲裡做事 → 賺到**抽獎卷** → 丟進**寶箱開箱** → 轉盤轉出**造型**或**代幣** → 代幣拿去**商店**買更屌更稀有的造型 → 造型可以**套在角色 / 卡片上炫耀**。

```
  ┌─────────────┐   賺取        ┌──────────┐
  │  遊戲行為     │ ───────────▶ │  抽獎卷    │ (第一貨幣, 只進不買)
  │ (成就/任務…)  │              │  Tickets  │
  └─────────────┘              └────┬─────┘
                                    │ 花 1 張
                                    ▼
                          ┌───────────────────┐
                          │   開箱動畫 + 轉盤    │
                          │   Chest → Reel     │
                          └───┬───────────┬───┘
                    抽到造型   │           │   抽到代幣
                              ▼           ▼
                       ┌──────────┐  ┌──────────┐
                       │ 造型入收藏 │  │  代幣 +N   │ (第二貨幣)
                       │ Cosmetic  │  │  Coins    │
                       └────┬─────┘  └────┬─────┘
                            │             │ 花代幣
                            │             ▼
                            │       ┌──────────┐
                            │       │  商店     │ 買「限定 / 更稀有」造型
                            │       │  Shop     │ (價格依稀有度)
                            │       └────┬─────┘
                            ▼            ▼
                       ┌────────────────────┐
                       │   套用 / 圖鑑炫耀     │
                       └────────────────────┘
```

**兩種貨幣是刻意的**:
- **抽獎卷 (Tickets)** = 玩得多才有,**不能用錢/代幣買** → 保住「努力才有的抽獎次數」價值。
- **代幣 (Coins)** = 抽獎的副產物,**能精準指定購買** → 給非酋一條保底路,也讓最稀有的造型有「存錢直接買」的成就感。

---

## 1. 稀有度系統(4 級)

一切的地基。造型、代幣、掉落機率、商店價格全部掛在稀有度上。

| 代碼 | 名稱 | 顏色 | 稀有度序 |
|---|---|---|---|
| `c` | 普通 | `#5b8def` 藍 | 最低 |
| `r` | 稀有 | `#b06fef` 紫 | |
| `e` | 史詩 | `#ff6fae` 粉 | |
| `l` | 傳奇 | `#ffc24b` 金 | 最高 |

```js
const RAR_META = { c:{name:"普通",col:"#5b8def"}, r:{name:"稀有",col:"#b06fef"},
                   e:{name:"史詩",col:"#ff6fae"}, l:{name:"傳奇",col:"#ffc24b"} };
const RAR_ORDER = ["l","e","r","c"];   // 由稀有到普通,顯示/排序都用它
```

> 想擴充成 5 級(例如加 `m` 神話)只要在這兩個表加一列,其餘機率/價格表補一欄即可,程式邏輯不動。

---

## 2. 造型資料模型

造型分 4 種**類型 (type)**:`frame`(外框)、`line`(折線 / 軌跡)、`bg`(背景)、`pet`(寵物 / 掛件)。
換到別的遊戲時,type 換成你的分類(武器皮膚 / 頭像框 / 稱號 / 特效…),機制完全一樣。

每個造型是一個物件,啟動時自動補上三個內部欄位:

```js
// 原始定義(每個 type 一個陣列)
FRAMES = [ {id:"gold", name:"流金", /* …繪製資料… */, shop:false}, … ]

// 啟動時對所有造型注入:
o._key  = type + ":" + o.id     // 全域唯一鍵,例如 "frame:gold" → 擁有/抽獎/商店都用它
o._type = type                  // "frame" | "line" | "bg" | "pet"
o._rar  = _rarOf(type, o.id)    // "c"|"r"|"e"|"l",查 RAR_DEF 決定
```

**稀有度是「名單制」**——不是寫在每個造型上,而是集中一張表,好調整、好一眼看出每級各有幾個:

```js
const RAR_DEF = {
  frame:{ c:["gold","snow",…], r:["aurora","neon",…], e:["hologram","matrix",…], l:["tv","galaxy",…] },
  line: { r:[…], e:[…], l:[…] },          // 某些 type 可以沒有普通級
  bg:   { c:["night"], r:[…], e:[…], l:[…] },
  pet:  { c:[…], r:[…], e:[…], l:[…] },
};
const _rarOf = (type,id) => { const d=RAR_DEF[type]||{};
  for(const k of ["l","e","r","c"]) if((d[k]||[]).includes(id)) return k; return "c"; };
```

**擁有制 = 明確集合**(不要用「進度階梯」隱式推算,會很難維護):

```js
DB.settings.owned = { "frame:gold": 1699999999999, /* key: 取得時間戳 */ };
const _isOwned = key => !!(key && DB.settings.owned && DB.settings.owned[key]);
```

**造型來源旗標**:`o.shop === true` → 只能用代幣在商店買,不會出現在轉盤;`o.shop` 為假 → 只能抽。
(想要「又能抽又能買」就再加一個旗標分流,預設是二選一,收藏目標更清楚。)

---

## 3. 經濟數值表(全部旋鈕集中在這)

> 這一節就是「調參面板」。搬到新遊戲後,**先只動這裡的數字**做平衡,不要改邏輯。

### 3.1 抽獎卷產出(第一貨幣)

來源接遊戲自己的成就 / 任務系統。Ember 的規則:**最少 1、最多 3、絕大多數是 1**。

```js
function _achvTickets(a){          // a = 一個成就
  if(a.group === "最難的meta成就") return 3;   // 需要先解一堆別的才拿得到
  if(a.difficulty >= HARD)         return 2;   // 較難的一批
  return 1;                                    // 其餘(佔絕大多數)
}
```

原則:發放要**稀有得有感**。3 張只保留給最硬的成就;2 張給進階;其餘一律 1 張。
> 若舊存檔曾經超發,寫一支一次性 `_rebalance()`:用舊公式重算「當初共發幾張」、用新公式重算「應該幾張」,差額補進 `_tickets`,並存一個 `_reb:true` 旗標避免重跑。

### 3.2 抽獎真實機率(決定「你實際拿到什麼」)

```js
const RAR_WEIGHT = { c:52, r:28, e:14, l:6 };   // 造型池內的加權(總和不必=100)
const COIN_CHANCE = 0.28;                        // 每抽有 28% 抽到「代幣」而非造型
```

單抽結果的決定式(**這是真實機率,和轉盤看到的東西無關**):

```js
function _drawOutcome(pool){
  if(!pool.length) return _makeCoinReward();               // 造型全收集完 → 一定給代幣(保底)
  return Math.random() < COIN_CHANCE ? _makeCoinReward()
                                     : _pickWeighted(pool); // 依 RAR_WEIGHT 加權抽一個造型
}
function _pickWeighted(pool){ let tot=0; pool.forEach(o=>tot+=RAR_WEIGHT[o._rar]||10);
  let r=Math.random()*tot; for(const o of pool){ r-=RAR_WEIGHT[o._rar]||10; if(r<=0)return o; }
  return pool[pool.length-1]; }
```

> `pool = 全部造型.filter(不是商店限定 && 尚未擁有)` → **已擁有的不會再抽到**,重複只會抽到代幣或新造型,不會有「又是它」的挫折。

### 3.3 代幣獎池(第二貨幣)

代幣本身也有稀有度,金額越大越稀有,整體出現率比造型低:

```js
const COIN_TIERS  = { c:10,  r:25,  e:50,  l:100 };   // 金額
const COIN_WEIGHT = { c:60,  r:26,  e:11,  l:3   };   // 抽到代幣時,各檔的加權
function _makeCoinReward(){ /* 依 COIN_WEIGHT 抽一檔 → 回傳 {_type:"coin",coin:金額,_rar,_key:"coin:金額"} */ }
```

### 3.4 商店價格(代幣 → 造型)

```js
const SHOP_PRICE = { c:80, r:200, e:450, l:1000 };   // 依稀有度定價
```

平衡感:一個傳奇造型 = 1000 代幣 ≈ 需要抽出約 10 個「100 代幣」的傳奇代幣檔,或大量小額累積 → 存得到,但很有份量。商店只放**限定 / 更稀有**的造型,和轉盤池不重疊,給代幣一個非它不可的用途。

### 3.5 平衡速查

| 旋鈕 | 變數 | 調高的效果 |
|---|---|---|
| 抽獎慷慨度 | `_achvTickets` 上限 | 抽得更頻繁 |
| 出貨稀有度 | `RAR_WEIGHT` 的 `l`/`e` | 更容易出高稀有造型 |
| 代幣 vs 造型比 | `COIN_CHANCE` | 更常抽到代幣(保底變強、造型變慢) |
| 代幣通膨 | `COIN_TIERS` / `COIN_WEIGHT` | 存錢更快 |
| 商店門檻 | `SHOP_PRICE` | 直購更貴 / 更便宜 |

---

## 4. 開箱動畫規格(這是靈魂,不能只做特效)

**要求:是一段「有起承轉合的小動畫」,不是灑粒子。** 抽之前畫面中央就擺一個蓋著的寶箱。

### 4.1 箱子的狀態機

一個 `.gchest` 容器,靠切 class 演戲(純 CSS transition/keyframes,不逐幀 JS):

| class | 意義 | 視覺 |
|---|---|---|
| `.show` | 待機(蓋著) | 箱子顯示,蓋子閉合 |
| `.rattle` | 晃動 | `@keyframes chestRattle` 越晃越大力 |
| `.open` | 開蓋 | 蓋子 `rotateX(-118deg)` 翻開 + 中心爆光 |
| `.gone` | 淡出 | `opacity:0`,讓位給轉盤 |

### 4.2 時間軸(單抽)

```
t=0ms      扣掉 1 張抽獎卷(只扣卷!獎勵先不入帳)+ 內部決定 winner
           抽獎卷圖示從「抽」鈕飛進箱子中心 (.tkfly, transform .5s)
t=380ms    箱子 .rattle           ← 卡片落進去,開始晃
t=1580ms   .rattle→.open + 金色粒子爆發   ← 開蓋
t=2000ms   .open→.gone,轉盤開始轉 spin()
t≈7850ms   轉盤停 → 揭曉卡跳出 → **此刻才把獎勵入帳** → 箱子重置回 .show
```

**總長約 7.8 秒**,刻意「轉久一點」才有戲。減量動態 (`prefers-reduced-motion`) 走捷徑:箱子直接 `.gone`、轉盤 0.2s、揭曉 260ms。

```js
function gachaDraw(){
  if(_spinning) return;
  if(tickets <= 0){ toast("沒有抽獎卷"); return; }
  _spinning=true; tickets--; save();                // ① 只扣卷
  const winner=_drawOutcome(pool);                   // ② 先決定結果(但不入帳)
  if(reduced){ chest.gone(); spin(); return; }       // 減量動態:略過開箱
  flyTicketToChest();                                // ③ 卷飛進箱
  setTimeout(()=>chest.add("rattle"), 380);
  setTimeout(()=>{ chest.swap("rattle","open"); goldBurst(); }, 1580);
  setTimeout(()=>{ chest.add("gone"); spin(); }, 2000);
}
```

### 4.3 轉盤(CS2 直線滾輪)

```js
function spin(){
  const WINPOS=52;                                   // 贏家固定放在第 52 格(前面鋪 52 格假的墊跑道)
  const tiles=[]; for(let i=0;i<WINPOS+8;i++) tiles.push(i===WINPOS ? winner : _reelFiller());
  strip.innerHTML = tiles.map(reelTile).join("");
  // ★ 關鍵:量「真實」的贏家格位置,不要硬寫格寬(見 §8 陷阱)
  const winEl=strip.children[WINPOS];
  const winCenter=winEl.offsetLeft + winEl.offsetWidth/2;
  const jitter=(Math.random()*2-1)*winEl.offsetWidth*0.16;   // 只停在格子中間 1/3,永不壓在縫上
  const dest=-(winCenter - reel.clientWidth/2 + jitter);
  strip.style.transition="transform 5.8s cubic-bezier(.09,.72,.04,1)";
  strip.style.transform=`translateX(${dest}px)`;
  setTimeout(()=>{                                   // 5850ms 後:停 + 揭曉 + 入帳
    _spinning=false;
    if(winner._type==="coin") coins += winner.coin;  // ★ 獎勵在這一刻才入帳(§7)
    else owned[winner._key]=Date.now();
    save(); revealCard(winner); rarityBurst(winner._rar);
    chest.reset();                                    // 收回蓋著,等下次
  }, 5850);
}
```

**轉盤上看到的稀有度分佈 ≠ 真實機率**(刻意解耦,製造「看到金色好興奮」但不影響公平):

```js
const REEL_RAR_WEIGHT = { c:56, r:31, e:9, l:4 };    // 純視覺:填充格用這個(比真實更偏普通)
function _reelFiller(){                               // 墊跑道的每一格
  if(Math.random()<0.13) return _makeCoinReward();    // 偶爾夾代幣格
  const rar=weightedPick(REEL_RAR_WEIGHT);
  return randomOf(cosmeticsByRarity[rar]);            // 只是拿來「看」的,不入帳
}
```

### 4.4 開箱 CSS(可直接抄)

```css
.gchest{position:absolute;inset:0;display:flex;flex-direction:column;
        align-items:center;justify-content:center;z-index:6;perspective:220px;transition:opacity .4s;}
.gchest:not(.show){display:none;}
.gchest.gone{opacity:0;}
.chest{position:relative;width:78px;height:56px;transform-origin:bottom center;}
.chest-lid{position:absolute;top:0;width:78px;height:27px;border-radius:10px 10px 3px 3px;
           background:linear-gradient(180deg,#f0c246,#c1901e);transform-origin:center bottom;
           transition:transform .38s cubic-bezier(.34,.9,.4,1.4);}
.gchest.open .chest-lid{transform:rotateX(-118deg);}   /* 開蓋翻起 */
@keyframes chestRattle{0%{transform:rotate(0)}24%{transform:rotate(3deg)}
  40%{transform:rotate(-5deg) translateY(-1px)}70%{transform:rotate(-8deg) translateY(-2px)}
  84%{transform:rotate(8deg) translateY(-2px)}100%{transform:rotate(0) scale(1.1)}}  /* 越晃越大 */
.gchest.rattle .chest{animation:chestRattle 1.2s ease-in-out;}
```

> 轉盤指針(marker)在箱子顯示時要**藏起來**,別讓指針線穿過箱子:
> `.reel:has(.gchest.show:not(.gone)) .marker{opacity:0}`(箱子 `.gone` 開轉時再淡回來)。

---

## 5. 十連抽(和單抽完全不同的體驗)

- **不用轉盤**,改播一段扭蛋小動畫:扭蛋掉落 → 越晃越用力 → 裂開爆光 → **十顆一次亮相**(全部看得到)。
- 抽 10 次,**同一批不重複**(用一個 `won` Set 過濾),每次都從「未擁有且未在這批抽過」的池抽。
- 揭曉時一次入帳全部;用這 10 個裡**最高稀有度**驅動扭蛋顏色與爆光強度。

```js
const won=new Set(), results=[];
for(let i=0;i<10;i++){ const pool=all.filter(o=>!o.shop && !isOwned(o._key) && !won.has(o._key));
  const out=_drawOutcome(pool); if(out._type!=="coin") won.add(out._key); results.push(out); }
const best=results.reduce((a,b)=> rarRank(a._rar)<=rarRank(b._rar) ? a : b);
// 動畫 → t≈1500ms 一次 credit 全部 → 顯示 10 格 grid(每格標稀有度/代幣)
```

> 版面陷阱:10 格用 grid,格子要 `min-width:0; overflow:hidden`,否則縮放的預覽會把第 5 欄擠出去(見 §8)。

---

## 6. 商店 · 圖鑑 · 套用

- **商店**:`items = 全部造型.filter(o=>o.shop)`,依 `RAR_ORDER` 分組、標 `SHOP_PRICE[rar]`。買:檢查代幣夠 → 扣代幣 → 寫 `owned[key]` → 爆光回饋。
- **圖鑑 (Gallery)**:兩種檢視 —「依種類」/「依稀有度」。**不要灰階鎖圖**,全彩顯示 + 角落 ✓/🔒 標已擁有/未擁有,並顯示 `擁有 N / 總數`。看得到才想收集。
- **套用**:造型存在角色物件上(`friend.frame` / `friend.line` / `friend.bg` / `friend.pet`),套用前用 `_isOwned` 防呆。重置造型時退回等值資源讓玩家重抽。

---

## 7. 三個「非做不可」的設計鐵則

1. **獎勵延後到揭曉才入帳。** 扣抽獎卷在抽的當下;但代幣 `+N` / 造型入收藏,要等**開箱揭曉動畫跳出來那一刻**才寫進資料。轉盤還在轉就先加,驚喜感全毀。實作:入帳寫在揭曉的 `setTimeout` 裡,不寫在 `draw()` 開頭。
2. **真實機率與視覺表演解耦。** `RAR_WEIGHT`(真的中什麼)和 `REEL_RAR_WEIGHT`(轉盤上看到什麼)是兩張表。玩家永遠覺得「差一點就中傳奇」,但公平性由前者保證。
3. **已擁有不再抽到。** 抽獎池永遠 filter 掉 owned;重複只會變成代幣或新造型。避免「又抽到重複」的體感崩壞。

---

## 8. 踩過的雷(搬過去前先看這段,省幾小時)

| 症狀 | 根因 | 解法 |
|---|---|---|
| 指針停在 A,卻拿到轉盤上沒看到的東西 | 硬寫 `TILE=84` 當格寬,但實際渲染寬不同(縮放預覽的 min-content 撐大了 flex 格) | **執行期量** `winEl.offsetLeft/offsetWidth`,別寫死 |
| 指針壓在兩格中間的縫上,看起來沒中任何一個 | 停點沒偏移 | 加 `jitter = ±格寬*0.16`,只停在中間 1/3 |
| 十連抽第 5 欄被切掉 | `transform:scale()` 縮的是視覺,版面盒子還是原尺寸 | 格子加 `min-width:0; overflow:hidden` |
| 轉盤還在轉,總代幣就先跳號 | 獎勵在 draw 開頭就入帳 | 見鐵則 1,搬進揭曉 setTimeout |
| 開箱時指針線穿過箱子 | marker 和箱子同層都在畫 | `.reel:has(.gchest.show:not(.gone)) .marker{opacity:0}` |
| 上一輪的轉盤格從箱子後面露出來 | 重置箱子時沒清 strip | 重置時 `strip.innerHTML=""; transform:translateX(0)` |
| 低階手機掉幀 | 逐幀重繪 / `mix-blend-mode` / canvas `shadowBlur` | 動畫只動 `transform`/`opacity`;畫面外的卡片用 IntersectionObserver 暫停動畫;每個框 `contain:layout paint style` |

**減量動態**:全程尊重 `prefers-reduced-motion` — 開箱略過、轉盤 0.2s、揭曉即時、粒子關閉。結果(入帳、揭曉卡)必須照常。

---

## 9. 存檔資料表(localStorage 最小集合)

```js
DB.settings = {
  _tickets: 0,                 // 抽獎卷(第一貨幣)
  _coins:   0,                 // 代幣(第二貨幣)
  owned:    {},                // { "frame:gold": 取得時間戳, … } 明確擁有集合
  achv:     {},                // 成就完成表(接抽獎卷產出)
  // 一次性遷移旗標,升級舊存檔用:
  _gachaMig:true, _gachaReb:true,
};
// 角色身上套用的造型:
friend = { …, frame:"gold", line:"rainbowflow", bg:"night", pet:"cat" };
```

---

## 10. 移植檢查清單(搬到新遊戲時逐項確認)

- [ ] **抽獎卷來源**:把 `_achvTickets` 接到新遊戲的成就 / 任務 / 每日獎勵(保持 1~3、稀有得有感)。
- [ ] **造型內容**:重畫 `FRAMES/LINES/BGS/PETS`(或你的分類),每個給 `id`/`name`/繪製資料/`shop` 旗標。
- [ ] **稀有度名單**:填 `RAR_DEF`,確認每級數量分佈合理(普通多、傳奇少)。
- [ ] **數值平衡**:只調 §3 那幾張表,先跑幾十抽看手感。
- [ ] **套用點**:決定造型套在什麼物件上(角色 / 頭像 / 武器…),接 `owned` 防呆。
- [ ] **動畫資產**:寶箱 / 扭蛋 / 轉盤的視覺換成新遊戲的美術,但**狀態機與時間軸照抄**。
- [ ] **三鐵則**:延後入帳、機率/視覺解耦、已擁有不再抽 —— 逐一確認沒被改掉。
- [ ] **雷區 §8**:量真實格寬、seam jitter、reduced-motion、畫面外暫停。
- [ ] **測試**:單抽 / 十連 / 商店購買 / 撤銷 / 減量動態 / 池抽乾(全收集後只出代幣)各驗一次。

---

## 附:關鍵函式對照(Ember 原始碼命名)

| 功能 | 函式 |
|---|---|
| 全部造型(注入 key/type/rar 後) | `_allCosms()` |
| 可抽池(非商店 & 未擁有) | `_gachaPool()` |
| 加權抽造型 | `_pickWeighted(pool)` |
| 單抽真實結果(造型 or 代幣) | `_drawOutcome(pool)` |
| 造代幣獎勵 | `_makeCoinReward()` |
| 轉盤填充格(視覺用) | `_reelFiller()` |
| 是否擁有 | `_isOwned(key)` |
| 稀有度查詢 | `_rarOf(type,id)` |
| 開箱 + 轉盤主流程 | `gachaDraw()` → `spin()` |
| 揭曉卡 | `_gachaRevealCard(o)` |
| 十連抽 | `gachaDraw10()` |
| 商店品項 / 購買 | `_shopItems()` / `buyCosm(key)` |
| 抽獎卷產出 | `_achvTickets(achievement)` |

> 這份文件描述的是**機制與數值**,不綁定框架。Ember 用的是單檔 vanilla JS + 內嵌 SVG/CSS,但同一套規格可以照搬到 React / Unity / 任何引擎:資料表原封不動,把 DOM 操作換成你的渲染層即可。
