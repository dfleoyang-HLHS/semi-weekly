---
title: "半導體 + AI 供應鏈週報 (2026-W49)"
date: "2026-11-30"
week: "2026-W49"
category: "週報"
regions: ["美國", "台灣", "日本", "韓國", "中國大陸", "歐洲"]
companies:
  - NVIDIA
  - Intel
  - Google
  - Amazon
  - Microchip
  - Anthropic
  - SpaceX
  - Tesla
  - CoreWeave
  - Dell
  - Super Micro
  - Micron
  - TSMC
  - MediaTek
  - GUC
  - ASE
  - SPIL
  - AUO
  - Gigabyte
  - Accton
  - Alpha Networks
  - WinWay
  - Kioxia
  - Toshiba
  - Kyocera
  - TDK
  - JERA
  - Samsung
  - SK Hynix
  - Samsung Electro-Mechanics
  - Samsung Display
  - Huawei
  - CXMT
  - YMTC
  - SMIC
  - DeepSeek
  - Weimob
  - ASML
  - ams OSRAM
tags: ["黃仁勳復職", "國會聽證", "標普負面觀察", "東南亞 AI 伺服器出貨暫停", "BIS 遠端算力管制", "GB300 流入上海", "客製化 HBM", "鎧俠 × NVIDIA SSD", "台積電 A14", "MATCH 法案"]
summary: "黃仁勳 11 月 23 日復任 NVIDIA 執行長,股價當日飆 31.48%,但標普隨即將 NVIDIA 的 AA 評級列入負面觀察,黃仁勳本週 12 月 1 日赴眾院閉門問詢、12 月 3 日出席參院銀行委員會公開聽證。BIS 遠端算力新規 11 月 19 日生效,NVIDIA 已通知戴爾、美超微暫停對馬來西亞、新加坡、泰國、印尼發運 AI 伺服器;技嘉則澄清上海出現的 GB300 機櫃為合法出口至馬來西亞的樣本機。產業面,客製化 HBM 成為新戰場:Google 傳找聯發科設計 HBM5 base die,三星改用全數位 PHY,華為將在 ISSCC 2027 發表介面寬度達 HBM4 兩倍的客製 HBM;台積電 A14 生態系就緒、Q3 純代工市佔升至 75%。"
cover_image: ""
---

## 本週重點

本週主軸是「黃仁勳回來了,但監管與信用壓力沒有離開」。黃仁勳 11 月 12 日辭職、11 月 23 日回任執行長,NVIDIA 股價當週一飆漲 31.48%、週三收 149.30 美元 [232];但標普將 NVIDIA 的 AA 評級列入負面觀察,指其過度依賴關鍵人物、董事會獨立性不足,90 天內不補強恐降評,穆迪則維持 Aa1 [240]。黃仁勳本週 12 月 1 日接受眾院閉門問詢、12 月 3 日出席參院聽證,原訂 11 月 30 日至 12 月 3 日在華府舉行的 GTC 主題演講改由副總裁 Ian Buck 代打 [85]。政策面,BIS 遠端算力新規已生效,NVIDIA 通知戴爾、美超微等暫停向馬來西亞、新加坡、泰國、印尼發運 AI 伺服器 [146];彭博報導上海資料中心出現 GB300 NVL72 機櫃,技嘉澄清是 2025 年底依有效許可出貨至馬來西亞客戶的樣本機 [11]。供給端仍緊:三星傳 HBM 明年已全數售罄 [37],台積電 3 奈米與 CoWoS 雙雙吃緊 [74],全球 8 吋晶圓代工產線傳已滿載並醞釀漲價 [40]。

---

## 一、產業全貌

**主軸一:NVIDIA 人事風波轉入國會、信評與反壟斷。** 川普表示已掌握足夠資訊,認定黃仁勳絕非國安威脅 [108];副總統 Vance 也稱司法部並未調查黃仁勳 [239]。但民主黨參議員 Cory Booker 要求 NVIDIA 說明復職過程,Booker 有望於 2027 年 1 月接掌參院反壟斷小組委員會,NVIDIA 的市場主導力將成審查重點 [237]。NVIDIA 內部也有雜音,應用深度學習副總裁 Bryan Catanzaro 曾公開反對黃仁勳復職 [96]。產品面,野村指出 Rubin 量產進度低於預期,短期出貨面臨修正 [70]。

**主軸二:出口管制從晶片延伸到「算力租用」。** BIS 11 月 16 日公布遠端存取新規,先進 AI 晶片出口至印尼、馬來西亞、新加坡、泰國與巴西一律改採許可制 [52],新規已於 19 日生效 [27]。晶片銷售商據悉已要求新雲端業者排除中國客戶,否則無法採購 NVIDIA 晶片 [160]。惠譽警告亞太資料中心投資將放緩,新雲端業者壓力最大 [165];星展、華僑與大華銀行也開始要求資料中心客戶提供更多資訊 [177]。瑞銀則認為衝擊有限,東南亞資料中心僅占 AI GPU 運算量 5% 至 10% [83]。

**主軸三:AI 需求預測下修,但記憶體與先進封裝仍搶產能。** SemiAnalysis 將未來四年全球 AI 加速器支出預測分別下修 19%、28%、41%、40%,NVIDIA 受衝擊最大、博通相對抗跌 [212][221]。另一方面,美光表示日本廣島廠滿載生產,預估 2027 年 DRAM 供需更吃緊 [5];三星傳再與 10 家客戶洽談記憶體長約 [37]。野村估台積電 CoWoS 產能 2027 年 181 萬片、2028 年 234 萬片,NVIDIA 占比約 54% 至 56% [82];另有報導指 ASIC 崛起將使 NVIDIA 2027 年在 CoWoS 產能的占比下降 8 個百分點 [144]。

---

## 二、美國 (USA)

### NVIDIA

- **復職與市場反應**:黃仁勳 11 月 23 日恢復總裁、執行長及董事職務 [206];股價週一飆漲 31.48%、週三回跌 3.91%,並拖累 AMD、美光、閃迪等 AI 鏈走弱 [240]。
- **國會與信評**:黃仁勳本週出席眾院 3 個委員會閉門問詢與 12 月 3 日參院銀行委員會公開聽證,焦點為出口管制與晶片流向 [24];標普 90 天內或將 NVIDIA 降至 AA- [203]。
- **東南亞出貨**:NVIDIA 已通知戴爾、美超微等暫停向馬來西亞、新加坡、泰國、印尼發運搭載 AI 晶片的伺服器 [146];新加坡副總理顏金勇則表示未證實 NVIDIA 暫停伺服器出貨 [45]。
- **轉運疑雲**:《華盛頓郵報》調查發現 B300 伺服器在深圳華強北公開叫賣,一台開價 300 萬美元 [152];CBS 調查指 NVIDIA 至少兩家總部設在美國的客戶實際由中資持有 [249]。
- **中國市場**:中國微盟計畫採購 5,000 張符合貿易規範的 RTX PRO 5500 [101],但 RTX PRO 5500 在中國的訂單取消,使三星、SK 海力士 8,400 萬顆 GDDR7 需求面臨考驗 [166];NVIDIA 傳將消費級與遊戲顯示卡供應減少 20% 至 30% [236]。
- **記憶體擴容**:鎧俠宣布與 NVIDIA 合作,以 SSD 擴充 GPU 記憶體容量、突破 1 PB [142]。
- **對 AI 供應鏈影響**:CoWoS 仍以 NVIDIA 為最大客戶,但出口管制與 ASIC 分食使其 2027 年占比估下滑 [82][144]。

### Intel

- 解封的聯邦法院文件顯示,川普政府在 2025 年 8 月施壓英特爾無償讓出 10% 股權,以換取解凍 89 億美元晶片補助 [16][226]。
- DigiTimes 週報整理指英特爾 18A 良率達 70%,並說明 14A 路線圖;微軟選用英特爾 EMIB 封裝,反映雲端業者尋找 CoWoS 替代方案 [21]。SemiWiki 整理執行長陳立武訪談,指英特爾計劃重啟 Tick-Tock 策略 [25]。

### Google / Amazon / Microchip

- **Google**:傳計劃在第十代 TPU 導入客製化 HBM,並找聯發科參與 base die 設計,南韓業界憂心 HBM 設計主導權弱化 [12][81]。
- **Amazon**:加速將自研 AI 晶片發展成對外銷售業務,Trainium3 主打高性價比、正面挑戰 NVIDIA [13]。
- **Microchip**:宣布分拆資料中心事業,計劃 18 個月內推動上市 [23]。

### Anthropic / SpaceX / CoreWeave

- **SpaceX × Anthropic**:據傑克森表示,SpaceX 出租約 32.5 萬顆 NVIDIA 晶片給 Anthropic,合約最高 1,205 億美元 [84];SpaceX 另融資 440 億美元採購 NVIDIA Vera Rubin [104]。
- **太空資料中心**:FCC 有條件核准 SpaceX 部署最多 100 萬顆「Starmind」衛星,是 FCC 首次批准太空資料中心計畫 [216]。Tesla 與 SpaceX 合併由概念討論走向正式談判 [200]。
- **CoreWeave / Nebius**:兩者市值跌出那斯達克 100 非金融成分股前 125 名,恐在年度重組遭剔除;結果預計 12 月 11 日盤後公布、12 月 21 日生效 [55]。

### 政策與總經

- 美股上週強彈,道瓊、標普、那指單週分別漲 5.46%、5.6%、6.68%,標普創 2025 年 4 月以來最佳單週;費半週五漲 4.69% [87]。
- 美國 11 月非農就業預估增 9 萬人、失業率 4.1%,本週另有邁威爾與 Salesforce 財報 [64]。
- 荷蘭反對美國《MATCH 法案》擴大限制 ASML 對中銷售,外長 Berendsen 11 月 25 日訪北京時表示正努力阻止國會通過 [196]。

---

## 三、台灣 (Taiwan)

### 台積電 TSMC (2330.TW)

- **市佔**:Counterpoint 統計 2026 年第 3 季台積電純晶圓代工市佔由 73% 升至 75%,產業年增 36%、季增 13%,台積電營收季增 16% [89]。
- **製程**:台積電在歐洲 OIP 研討會宣布 A14 製程生態系就緒,推出 0.9 版 PDK 並與兩大 EDA 廠完成驗證 [72];A14 預計 2028 年量產 [119]。
- **美國布局**:川普 12 月 4 日將出席台積電亞利桑那擴建動土典禮,台積電美國總投資達 2,650 億美元 [204]。美銀報告指台積電擬投資 226 億美元於德州新廠,規劃 2028 年動工、2031 年投產,目標價 3,260 元 [125]。
- **產能**:3 奈米與 CoWoS 雙重吃緊 [74];第 3 季北美客戶營收占比 79% [46]。

### IC 設計 (聯發科、創意)

- **聯發科**:傳參與 Google 次世代 TPU 客製化 HBM5 base die 設計 [81]。
- **創意**:據《工商時報》,創意已拿下 Tesla AI5 專案及微軟訂單,但 3 奈米產能吃緊可能限制短期放量 [155]。

### 封測、伺服器與網通 (日月光、技嘉、智邦、明泰)

- **矽品**:友達董事會通過將桃園華亞廠土地、建物及廠務設施以 197 億元售予日月光投控旗下矽品,處分利益估約 104 億元;先前與廣達的交易已告吹 [131]。
- **技嘉**:11 月 30 日召開記者會,表示上海機櫃序號為 2025 年底出貨至馬來西亞客戶的樣本機,出口前已取得美方許可 [18];並強調依合約禁止轉售,違規將追究到底 [20]。
- **智邦**:今明年資本支出逾 10 億美元,明年新加坡與達拉斯新廠同步開出;前三季營收 2,864 億元、年增 62%,EPS 58.09 元 [123]。今年初已出貨全液冷 1.6T 交換器 [124]。
- **明泰**:1.6T 交換器 12 月開始小量出貨,2027 年鎖定大型資料中心客戶 [185]。

### 測試介面與零組件

- **穎崴**:2026 年前三季營收突破百億元,產能供不應求導致錯失部分訂單,2027 年擴產仍難完全滿足需求 [174]。
- **旺矽**:產能擴張加快,花旗看好明年營收超預期 [149]。
- **大同**:取得德州與加州 345kV 大型變壓器訂單,並拿下首件模組化邊緣 AI 資料中心統包案 [143]。

### 市場與政策

- 台股 11 月 24 日大漲 3,310 點,創史上最大漲點 [73];27 日收 39,308.08 點 [105]。30 日在九合一選舉落幕後以 39,904.07 點開出,一度漲近 1,400 點、收復 40,000 點 [9]。
- 美光桃園廠勞資爭議持續發酵 [51];謝金河轉述美光高層說法,董事會可能暫停後續 1.6 兆元投資、最壞不排除關閉桃園廠 [228]。

---

## 四、日本 (Japan)

### 鎧俠 / 東芝 / 京瓷 / TDK

- **鎧俠**:與 NVIDIA 展開機櫃級 PoC,以 SSD 擴充 GPU 有效記憶體容量 [126];雙方測試 144 塊 SSD 直連伺服器,鎧俠稱 2027 年將推出 GPU 場景 SSD、效能翻倍 [10]。SK 海力士預計 12 月 4 日左右成為鎧俠最大股東 [225]。
- **東芝**:2026 會計年度上半年營業利益年增一倍,AI 帶動資料中心基礎設施、電力設備與大容量 HDD 需求 [8]。
- **京瓷**:截至 2031 年 3 月的 6 個會計年度將投資 8,100 億日圓,擴產 AI 伺服器 MLCC、陶瓷零組件與光通訊封裝 [153]。
- **TDK**:規劃投資 6.35 億美元擴產 TMR 感測器 [169]。
- **JERA**:正與 Anthropic、Meta、亞馬遜、微軟、Google 洽談在東京地區電廠附近興建資料中心 [111]。
- **美光廣島**:日本子公司高層表示廣島廠滿載生產 [5]。

---

## 五、韓國 (South Korea)

### Samsung Electronics (005930.KS)

- **客製化 HBM**:三星將 HBM 核心通訊介面改為 100% 數位設計,並結合 HBM4 採用的 4 奈米代工製程,回應 NVIDIA、Google 的客製化需求 [44];同時精簡記憶體研發組織、成立專責邏輯設計團隊 [158]。
- **NAND**:三星傳已開發 500 層級 NAND,將於 2027 年 2 月 ISSCC 發表 [182];三星與 SK 海力士傳透過交互授權導入長江存儲 Xtacking 技術 [213]。
- **晶圓代工**:第 3 季市佔不增反減,與台積電差距擴大 [171];美國奧斯汀廠聚焦 FD-SOI,泰勒新廠鎖定 2 奈米承接 Tesla [134]。
- **股利**:將發放 30 兆韓元現金股利,創南韓企業紀錄 [99]。

### SK Hynix (000660.KS)

- 11 月人才招募聚焦 HBM 與 HBF,HBM 設計職務將台積電 3 奈米經驗列為加分條件 [133]。
- 目標 4 至 5 年內量產 100 層 3D DRAM [235];三星走垂直堆疊、SK 海力士測試無電容器設計 [79]。
- 12 月將發放 14 兆韓元股利 [99]。

### 三星電機 / 政策

- **三星電機**:拒絕全球科技巨頭的 MLCC 降價要求,首度掌握價格主動權 [56];Exynos 2700 傳重回傳統封裝基板,為三星電機帶來新業務 [199]。
- **美韓關稅**:美方點名南韓光州-全羅半導體聚落,釋出產能過剩關稅信號,稅率談判後恐由 15% 升至 25% [162];美方並指三星、SK 海力士掌握 7 成 DRAM,質疑南韓扶植政策扭曲市場 [230]。

---

## 六、中國大陸 (China)

### 華為 / 記憶體 / 晶圓廠

- **華為**:將在 ISSCC 2027 發表客製 HBM,採 64 通道、4096 位元介面,寬度為 HBM4 的兩倍 [202];並對 UnifiedBus 互連技術提供免費專利授權、成立半導體與 AI 專利團隊 [242],也開始在南韓推銷昇騰 AI 晶片 [198]。
- **長鑫**:將在 ISSCC 2027 展示 32Gb DDR5 晶片,單腳速率 9.2Gbps [156]。
- **中芯**:全球設備供應鏈吃緊,部分設備交期拉長至 16 至 24 個月,少數已超過 24 個月 [128]。
- **國產 GPU**:11 月 25 日沐曦、摩爾線程、壁仞、天數智芯同步重挫,其中三檔收在歷史新低 [224];瑞銀預估中國產 AI 晶片 2028 年市占率將突破 88% [127]。
- **AI 應用**:DeepSeek 傳測試 App 付費功能,以減輕算力與營運成本壓力 [132]。
- **記憶體現貨**:中國年底資金壓力造成 DRAM、NAND 現貨價下跌,三星、SK 海力士守住合約價 [163]。

---

## 七、歐洲 (Europe)

### ASML / ams OSRAM

- **ASML**:執行長 Fouquet 表示今年 EUV 產量較去年增 50%、預計交付 65 台,明年目標 80 台以上;擴產瓶頸在蔡司反射鏡、Cymer 光源等光學供應鏈 [117]。荷蘭貿易部長表示若 MATCH 法案通過,將要求華府不要在荷蘭境內執行 [150]。
- **ams OSRAM**:三星顯示器以約 2.1 億歐元取得 9.1% 股權,預計成為最大股東,雙方合作開發 Micro LED [205]。

---

## 八、本週財報與重點數字

| 公司 | 期別 | 營收 / 金額 | YoY | 重點 |
|------|------|------|------|------|
| 台積電 | 3Q26 | 營收季增 16% | — | 純代工市佔 75%,產業年增 36% [89] |
| 智邦 | 1-3Q26 | 2,864 億元 | +62% | EPS 58.09 元 [123] |
| 大銀微系統 | 3Q26 | 12.18 億元 | +77% | CPO 測試訂單能見度至 2027 年中 [194] |
| 東芝 | FY26 上半年 | 營業利益倍增 | — | 淨利創同期新高 [8] |
| 友達 → 矽品 | 資產處分 | 197 億元 | — | 處分利益約 104 億元 [131] |
| SpaceX → Anthropic | 晶片租約 | 最高 1,205 億美元 | — | 約 32.5 萬顆 NVIDIA 晶片 [84] |
| 三星電子 | 股利 | 30 兆韓元 | — | 南韓企業紀錄 [99] |

---

## 九、風險與下週觀察點

1. **黃仁勳 12 月 1 日眾院閉門問詢、12 月 3 日參院公開聽證**:Megaspeed 採購與出口管制合規 [24]。
2. **標普 90 天負面觀察**:NVIDIA 董事會獨立性與接班機制的補強動作 [240]。
3. **東南亞 AI 伺服器出貨**:戴爾、美超微暫停發運的範圍與 BIS 許可審查進度 [146]。
4. **12 月 4 日**:川普出席台積電亞利桑那擴建動土 [204];SK 海力士約同日成為鎧俠最大股東 [225]。
5. **美國 11 月非農、邁威爾與 Salesforce 財報**:檢視 AI 支出與 Fed 動向 [64]。
6. **那斯達克 100 年度重組 (12 月 11 日公布)**:CoreWeave、Nebius 是否遭剔除 [55]。
7. **美光台灣勞資爭議**:是否影響後續 1.6 兆元在台投資 [228]。

---

## 資料來源

- [5] [廣島工廠滿載生產 美光：2027 年 DRAM 供需更吃緊](https://technews.tw/2026/11/30/micron-hiroshima-factory-full-production-dram-supply-demand-tighten-2027/) — TechNews
- [8] [AI infrastructure demand doubles Toshiba's operating profit in fiscal 2026 first half](https://www.digitimes.com/news/a20261130PD203/toshiba-2026-operating-profit-demand-infrastructure.html) — DigiTimes Asia
- [9] [〈台股開盤〉選後台積領軍電子股反攻 早盤漲逾1,300點站回4萬 光通訊、ASIC走強](https://news.cnyes.com/news/id/6675152) — 鉅亨網
- [10] [鎧俠攜輝達驗證SSD直連GPU 瞄準AI記憶體擴容新戰場](https://news.cnyes.com/news/id/6675163) — 鉅亨網
- [11] [Gigabyte says GB300 rack found in Shanghai was a licensed sample shipped to Malaysia](https://www.digitimes.com/news/a20261130PD211/gigabyte-shanghai-bloomberg-nvidia-data-center.html) — DigiTimes Asia
- [12] [Google傳攜手聯發科開發客製化HBM5 挑戰三星、SK海力士設計主導權](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776444_98K577EF3VONST51DHCT7) — DigiTimes
- [13] [亞馬遜加速布局自研 AI 晶片對外銷售，Trainium3 主打高性價比正面挑戰輝達](https://technews.tw/2026/11/30/amazon-angles-to-take-on-nvidia-with-its-own-ai-chip-business/) — TechNews
- [16] [法院解密文件揭露：川普政府施壓英特爾無償讓出 10% 股權，換取解凍 89 億美元晶片補助](https://finance.technews.tw/2026/11/30/trump-pressures-intel/) — TechNews
- [18] [GB300現身上海爆牽涉其中 技嘉喊冤「我們也是受害者」](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776445_WFO3V86I5C30T54IAM4QK) — DigiTimes
- [20] [GB300疑轉運上海 技嘉：依合約禁止轉售、違規將追究到底](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776450_RGM5WHLT4TGM0H1TJDBYK) — DigiTimes
- [21] [Weekly news roundup: Memory giants strike multi-year deals; Intel 18A hits 70% yield](https://www.digitimes.com/news/a20261130VL200/weekly-news-roundup-micron-samsung-sk-hynix-intel-capacity-demand-2026.html) — DigiTimes Asia
- [23] [Microchip 分拆資料中心事業，計劃 18 個月內推動上市](https://technews.tw/2026/11/30/microchip-technology-spins-off-data-center-business-relaunchs-pmc-brand-plans-ipo/) — TechNews
- [24] [AI行業好日子要到頭了？輝達未來3天迎四場關鍵事件 黃仁勳國會作證牽動AI交易](https://news.cnyes.com/news/id/6675158) — 鉅亨網
- [25] [Intel Plans to Revive Its Tick-Tock Strategy](https://semiwiki.com/semiconductor-manufacturers/intel/376946-intel-plans-to-revive-its-tick-tock-strategy/) — SemiWiki
- [27] [美收緊海外AI算力管道 中國各地加速鼓勵自主晶片布局](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776300_AX14PUCUL9F54P1MD87VH) — DigiTimes
- [37] [【Amy & Dr. Chip】三星再與10家客戶談記憶體長約 HBM明年全賣光](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776017_B5R15WVH0JI32C8KSJHU1) — DigiTimes
- [40] [全球8吋晶圓代工產線逼近滿載 新一波漲價潮蓄勢待發](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776314_ZXR2CGWU26WZPF3V6YMS6) — DigiTimes
- [44] [客製化HBM需求擴大 三星以全數位PHY結合一站式產能應戰](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776371_2N52XTW78O72YV0FE6PUL) — DigiTimes
- [45] [新加坡部長：未證實NVIDIA暫停伺服器出貨](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776352_GA72YCRI6BUVK31Z974D0) — DigiTimes
- [46] [美國廠賺得回來？ 台積電擴產3關卡：成本、人才與AI需求反轉（二）](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776343_YEZ216K65HVSXB2H1DVH3) — DigiTimes
- [51] [美光勞資爭議發酵 銅鑼新廠年底產能漸釋出、桃園廠警訊浮現](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776332_QZ54WZC62TN66B3QITXMV) — DigiTimes
- [52] [NVIDIA東協出口陷不確定性 ASIC陣營目光鎖定「台積產能」](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776279_ASW17ZD88YJK8J8DJD5J7) — DigiTimes
- [55] [年底大洗牌？輝達親兒子CoreWeave、Nebius恐被剔出那斯達克100指數](https://news.cnyes.com/news/id/6674936) — 鉅亨網
- [56] [MLCC供不應求成談判籌碼！韓媒：某全球科技巨頭要求砍價 三星電機罕見拒絕](https://news.cnyes.com/news/id/6674945) — 鉅亨網
- [64] [本週操盤筆記：美國非農就業報告、黃仁勳聽證會、邁威爾財報](https://news.cnyes.com/news/id/6674347) — 鉅亨網
- [70] [野村：Rubin 量產進度低於預期，雖短期出貨面臨修正但長期仍看漲](https://finance.technews.tw/2026/11/28/rubin-mass-production-progress-falls-short-of-expectations/) — TechNews
- [72] [台積電宣布 A14 製程生態系就緒，0.9 版 PDK 登場並攜手兩大 EDA 廠完成驗證](https://finance.technews.tw/2026/11/28/tsmc-announces-a14-process-ecosystem-is-ready/) — TechNews
- [73] [黃仁勳回鍋輝達CEO台股噴漲3310點創紀錄、富邦006208分割投票、融資維持率120%上路 本周大事回顧](https://news.cnyes.com/news/id/6674177) — 鉅亨網
- [74] [台積電 3 奈米與 CoWoS 雙重吃緊，AI 產能爭奪戰白熱化](https://finance.technews.tw/2026/11/28/the-battle-for-ai-production-capacity-intensifies/) — TechNews
- [79] [Samsung, SK Hynix pursue different DRAM designs](https://www.digitimes.com/news/a20261127VL215/samsung-dram-sk-hynix-data-production.html) — DigiTimes Asia
- [81] [Google 攜手聯發科推進新 TPU 客製化 HBM5 基礎晶片，韓國憂心主導權弱化](https://finance.technews.tw/2026/11/28/google-partners-with-mediatek-to-advance-new-tpu-custom-hbm5-base-die/) — TechNews
- [82] [野村重申「這幾檔」台股「買入」評級！看好2027年AI伺服器市場、上調營收預估](https://news.cnyes.com/news/id/6674424) — 鉅亨網
- [83] [瑞銀稱美國出口管制衝擊有限！看好AI晶片供應鏈：台積電、鴻海等6檔獲買進評級](https://news.cnyes.com/news/id/6674396) — 鉅亨網
- [84] [SpaceX不需要贏AI競賽也能斬獲「最大財富」！出租32.5萬顆輝達晶片給Anthropic、布局AI算力商機](https://news.cnyes.com/news/id/6674397) — 鉅亨網
- [85] [黃仁勳深陷調查風暴恐缺席輝達GTC！大會首次落地華盛頓、算力商機與美國戰略成焦點](https://news.cnyes.com/news/id/6674394) — 鉅亨網
- [87] [〈美股盤後〉AI強勢回血！標普創2025年4月來最佳單周 Sandisk飆16% Anthropic重返IPO價](https://news.cnyes.com/news/id/6674256) — 鉅亨網
- [89] [TSMC lifts pure-play foundry share to 75% as sector grows 36% in third quarter](https://www.digitimes.com/news/a20261127PR203/tsmc-pure-play-foundry-market-revenue-2026.html) — DigiTimes Asia
- [96] [NVIDIA高層不挺黃仁勳復職 曾與Anthropic CEO共事引揣測](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776295_PHZ1F246LT4GZ84TVDEGX) — DigiTimes
- [99] [三星發30兆韓元現金股利創南韓紀錄 SK海力士12月接棒](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776320_9M620SJB3CSR69LODQQ5M) — DigiTimes
- [101] [China's Weimob to form Nvidia RTX PRO 5500 cluster as chip export restrictions loom](https://www.digitimes.com/news/a20261127VL210/nvidia-rtx-chips-software-production.html) — DigiTimes Asia
- [104] [又力挺好兄弟黃仁勳，SpaceX 融資 440 億美元要買輝達 Vera Rubin](https://finance.technews.tw/2026/11/27/spacex-raises-44-billion-to-buy-nvidia-and-vera-rubin/) — TechNews
- [105] [〈台股盤後〉尾盤強拉197點由黑翻紅 收漲156點守3萬9 PCB、光通訊股走弱](https://news.cnyes.com/news/id/6673677) — 鉅亨網
- [108] [川普稱黃仁勳絕非國安威脅，稱助他復職對世界是件好事](https://technews.tw/2026/11/27/trump-jensen-huang-not-national-security-threat-return-office-good-world/) — TechNews
- [111] [Japan's JERA in talks with Anthropic, Meta on AI data centers](https://www.digitimes.com/news/a20261127VL212/anthropic-meta-data-infrastructure-electricity.html) — DigiTimes Asia
- [117] [不是賣鏟人是地基！ASML執行長：AI資料中心取決於我司擴產速度 用「代差槓桿」綁住陸半導體](https://news.cnyes.com/news/id/6673452) — 鉅亨網
- [119] [TSMC's A14 ready for chip design](https://www.digitimes.com/news/a20261127VL211/tsmc-ic-design-production-capacity.html) — DigiTimes Asia
- [123] [〈智邦法說〉明年新加坡、達拉斯新廠齊發 三大策略面對AI資本支出放緩疑慮](https://news.cnyes.com/news/id/6673820) — 鉅亨網
- [124] [〈智邦法說〉領先同業出貨1.6T全液冷交換器 明年灣區設研發中心卡位光通訊與800V商機](https://news.cnyes.com/news/id/6673825) — 鉅亨網
- [125] [台積電擬在美布局第二座先進晶圓廠！美銀重申買進、目標價3260、隱含漲幅逾5成](https://news.cnyes.com/news/id/6673758) — 鉅亨網
- [126] [(News) Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits](https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/) — TrendForce
- [127] [美出口限令加速轉變！瑞銀：中國產 AI 晶片 2028 年市占率將突破 88%](https://technews.tw/2026/11/27/ubs-see-chinese-ai-chip-market-by-2028/) — TechNews
- [128] [China's chip expansion stalls on two-year tool waits, and missing parts are to blame](https://www.digitimes.com/news/a20261127PD213/china-semiconductors-capacity-expansion-component-equipment-smic.html) — DigiTimes Asia
- [131] [友達華亞廠找到新買家 售予矽品處分利益估104億元](https://news.cnyes.com/news/id/6674033) — 鉅亨網
- [132] [算力成本壓力升高 DeepSeek傳出測試App付費功能](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776340_VHO4EWDA3U3G6812CE6LX) — DigiTimes
- [133] [SK海力士徵HBM、HBF人才 鎖定擁有「台積電3奈米經驗」](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776304_7YK2OAH314AZGR37RPGAG) — DigiTimes
- [134] [【Amy & Dr. Chip】一座拚太空、一座拚AI 三星美國晶圓代工雙軌出擊！](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776072_EZWLGOCF8ELK1T1Q6EL0S) — DigiTimes
- [142] [鎧俠攜手輝達以 SSD 擴充 GPU 記憶體容量，突破 1 PB 並支援處理 2 兆個向量](https://finance.technews.tw/2026/11/27/kioxia-and-nvidia-collaborate-to-expand-gpu-memory-capacity-via-ssds/) — TechNews
- [143] [Tatung secures 345 kV transformer order in US, lands first modular AIDC turnkey project](https://www.digitimes.com/news/a20261126PD235/tatung-aidc-2026-business-equipment.html) — DigiTimes Asia
- [144] [輝達占台積電 CoWoS 產能比例將被 ASIC 削弱，2027 年預計將下降 8 百分點](https://technews.tw/2026/11/27/nvidias-share-of-tsmcs-cowos-capacity-is-set-to-decrease/) — TechNews
- [146] [美管制從晶片伸向「雲端後門」！ 輝達暫停向新加坡、馬來西亞、泰國與印尼供應AI伺服器](https://news.cnyes.com/news/id/6673445) — 鉅亨網
- [149] [旺矽產能再擴大！花旗看好明年營收超預期，維持買進、高推薦評級](https://technews.tw/2026/11/27/citi-see-2026-mpi-vpc-mems/) — TechNews
- [150] [荷蘭硬槓美國MATCH法案 ASML CEO示警：恐逼中國加速自主](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776280_X9F1VDFQ9OXZPDLJFQDEI) — DigiTimes
- [152] [禁令擋不住！輝達 B300 伺服器現身深圳華強北，一台開價 300 萬美元](https://technews.tw/2026/11/27/export-banned-nvidia-b300-servers-offered-openly-in-shenzhen-for-up-to-3-4-million/) — TechNews
- [153] [京瓷6年砸8,100億日圓擴產AI伺服器MLCC、陶瓷零組件與光通訊封裝](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776288_S2S1AKHN9PLVBH74U1OM7) — DigiTimes
- [155] [(News) TSMC Affiliate GUC Reportedly Lands Tesla AI5 ASIC Project; 3nm Constraints May Limit Near-Term Ramp-Up](https://www.trendforce.com/news/2026/11/27/news-tsmc-affiliate-guc-reportedly-lands-tesla-ai5-asic-project-but-tight-3nm-supply-could-limit-near-term-ramp-up/) — TrendForce
- [156] [中韓記憶體廠拚技術！華為新HBM介面寬度達HBM4兩倍 長鑫秀新一代DDR5](https://news.cnyes.com/news/id/6673487) — 鉅亨網
- [158] [Samsung revamps memory R&D in custom HBM push](https://www.digitimes.com/news/a20261127VL206/samsung-development-hbm-lsi-design.html) — DigiTimes Asia
- [160] [美國封鎖中國遠端AI算力 中國客戶成新雲端業者採購紅線](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776294_MDD371DY8XLNFS5F7X5W7) — DigiTimes
- [162] [關稅恐跳至25%！美點名韓光州-全羅半導體聚落 三星、海力士擴產踩雷](https://news.cnyes.com/news/id/6673555) — 鉅亨網
- [163] [China's year-end cash crunch sparks a memory fire sale — Samsung, SK Hynix hold the line on contract prices](https://www.digitimes.com/news/a20261126PD209/sk-hynix-samsung-market-dram-2026.html) — DigiTimes Asia
- [165] [美AI晶片禁令升級！惠譽示警亞太AIDC融資趨緊 這類業者壓力最大](https://news.cnyes.com/news/id/6673563) — 鉅亨網
- [166] [84 million GDDR7 chips at stake: Nvidia's RTX Pro 5500 China cancellations test Samsung, SK Hynix](https://www.digitimes.com/news/a20261126PD213/nvidia-rtx-sk-hynix-samsung-chips.html) — DigiTimes Asia
- [169] [TDK砸6.35億美元擴產TMR感測器 拚2031前產量翻倍](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776301_YF74TRISLTQRK02UQ0T97) — DigiTimes
- [171] [台積電市佔再擴 三星苦追、泰勒廠與2奈米成反攻關鍵](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776306_9AE4UUOSL7KKHD7GVNQYU) — DigiTimes
- [174] [AI測試介面持續供不應求 穎崴喊2027產能倍增仍難滿足](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776158_VKF02KA161FNGJ73HQKIR) — DigiTimes
- [177] [美國晶片新規收緊 東南亞銀行嚴查資料中心算力流向](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776091_IMLLM1PJLJCVZL05TERLT) — DigiTimes
- [182] [三星傳成功開發500層級NAND ISSCC 2027揭曉技術布局](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776160_5JP23IUU5RHBJI1W8M7DJ) — DigiTimes
- [185] [明泰1.6T交換器12月小量出貨 2027鎖定大型資料中心擴大布局](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776184_QZC2WKVT7FIVNH5R3A8VT) — DigiTimes
- [194] [Hiwin Mikrosystem's 3Q26 revenue jumps 77% as CPO test orders extend visibility to mid-2027](https://www.digitimes.com/news/a20261126PD202/hiwin-technologies-cpo-profit-revenue-2026-testing.html) — DigiTimes Asia
- [196] [Netherlands pushes back on US MATCH Act to protect ASML's China business](https://www.digitimes.com/news/a20261126PD231/netherlands-asml-business-dutch-equipment.html) — DigiTimes Asia
- [198] [Huawei pitches Ascend AI chips to South Korean customers](https://www.digitimes.com/news/a20261126VL214/huawei-ascend-chips-nvidia-atlas.html) — DigiTimes Asia
- [199] [Samsung returns to package substrates with Exynos 2700](https://www.digitimes.com/news/a20261125VL227/samsung-exynos-ap-business-mobile-substrate.html) — DigiTimes Asia
- [200] [Tesla-SpaceX merger talks advance, but China exposure tests Musk's vertical integration ambitions](https://www.digitimes.com/news/a20261125VL224/tesla-spacex-merger-vertical-integration-elon-musk.html) — DigiTimes Asia
- [202] [(News) Huawei May Unveil Custom HBM Architecture with 2x HBM4 Interface Width and Hybrid Bonding](https://www.trendforce.com/news/2026/11/26/news-huawei-reportedly-set-to-unveil-custom-hbm-architecture-with-twice-hbm4s-interface-width-and-hybrid-bonding/) — TrendForce
- [203] [AI信仰遭遇極限壓力測試！美股超級「V轉」 分析師：深V不是轉折 是分歧](https://news.cnyes.com/news/id/6671911) — 鉅亨網
- [204] [川普12/4赴亞利桑那州 出席台積電晶片廠擴建動土典禮](https://news.cnyes.com/news/id/6671912) — 鉅亨網
- [205] [Samsung Display to become ams OSRAM's largest shareholder in microLED push](https://www.digitimes.com/news/a20261126PR200/sdc-microled-technology-investment-partnership.html) — DigiTimes Asia
- [206] [黃仁勳「失業11天」在幹嘛？曾私訊好友想騎重機橫越美國](https://news.cnyes.com/news/id/6671964) — 鉅亨網
- [212] [美AI晶片恐供過於求！SemiAnalysis下修2030年支出40% 輝達首當其衝](https://news.cnyes.com/news/id/6672014) — 鉅亨網
- [213] [YMTC now licenses NAND tech to Samsung, SK Hynix: Inside the Xtacking patent wall reshaping 400-layer memory](https://www.digitimes.com/news/a20261126VL210/samsung-sk-hynix-ymtc-nand-patent.html) — DigiTimes Asia
- [216] [FCC批准SpaceX部署100萬顆衛星 太空AI資料中心計畫邁大步](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776121_P7N20HFU152V162NEVSOY) — DigiTimes
- [221] [〈SemiAnalysis報告解析〉AI加速器需求與出貨預測大降！輝達受衝擊最大 博通相對抗跌](https://news.cnyes.com/news/id/6672045) — 鉅亨網
- [224] [How new US export controls and fragile trade truces triggered sell-off in China's domestic GPU sector](https://www.digitimes.com/news/a20261126VL212/us-china-trade-war-gpu-supply-chain-demand-2026.html) — DigiTimes Asia
- [225] [從避險到主導？ SK海力士將成鎧俠大股東、NAND競爭格局短期不變](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776129_Y7F2AURE1WQ3OALYGP35A) — DigiTimes
- [226] [英特爾董事會遭警告「勿當成談判」 川普政府以補助解凍逼企業讓股](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776131_IVK0KZF64YC2EB0FMKH9A) — DigiTimes
- [228] [美光勞資協商陷僵局 謝金河憂1.6兆元加碼投資生變、最壞恐關桃園廠](https://news.cnyes.com/news/id/6672056) — 鉅亨網
- [230] [美國點名三星、SK海力士掌握7成DRAM 質疑南韓扶植扭曲市場](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776145_RGW0C6465RG0NF4N7VE26) — DigiTimes
- [232] [「有些人不該從菜單移除」 Denny’s 迎黃仁勳回歸 重掛輝達創業紀念牌](https://news.cnyes.com/news/id/6672046) — 鉅亨網
- [235] [SK Hynix eyes 100-layer 3D DRAM production by 2031](https://www.digitimes.com/news/a20261126VL216/dram-sk-hynix-3d-production-manufacturing.html) — DigiTimes Asia
- [236] [傳NVIDIA遊戲GPU中國供貨縮減30% 顯示卡價格恐再漲](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776130_AF72NQC32IT0C11OG4KOV) — DigiTimes
- [237] [黃仁勳回歸NVIDIA 美國參院民主黨擬啟動NVIDIA反壟斷調查](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776122_4072DFJH1BKBP53Q5LKC0) — DigiTimes
- [239] [稱司法部未調查黃仁勳 美國副總統：沒觸法何來特赦](https://www.digitimes.com.tw/tech/dt/n/shwnws.asp?id=0000776150_BUH0B7CI6RN1S6LQUG1T0) — DigiTimes
- [240] [兩大信評機構接連拆台！穆迪展望下修+標普負面觀察 輝達「治理缺陷」90天不補恐遭降評](https://news.cnyes.com/news/id/6672064) — 鉅亨網
- [242] [Huawei offers free chip patent licenses to take on Nvidia](https://www.digitimes.com/news/a20261126VL211/huawei-ascend-patent-ip-nvidia.html) — DigiTimes Asia
- [249] [CBS：中資美企獲輝達高階晶片，出口管制漏洞浮現](https://technews.tw/2026/11/26/cbs-export-control-loopholes-chinese-funded-us-firms-nvidia-advanced-chips/) — TechNews
