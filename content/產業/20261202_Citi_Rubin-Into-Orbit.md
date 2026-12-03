---
modified: 2026-12-03
type: 產業報告
broker: Citi
date: 2026-12-02
sectors: [AI伺服器, 低軌衛星, CCL, 散熱, ODM-EMS]
---

# Citi｜NVIDIA Takes Rubin Into Orbit（Kyber Galaxy 軌道資料中心）

**券商**：Citi（Citi Research）  
**分析師**：Laura (Chia Yi) Chen、Jack Chen、Michael Hung、Nicholas Lai  
**日期**：2026-12-02  
**主題**：NVIDIA Takes Rubin Into Orbit（Flash；Taiwan Semiconductors and Electronic Components）  
**評級**：無產業評等；個股 鴻海／台光電／奇鋐 均為 Buy（1）  
<a href="https://layx.uk/dl?g=產業&b=Citi&d=20261202&h=Rubin-Into-Orbit">📎 下載 PDF</a>

---

## 報告總結

NVIDIA 與 SpaceX 以 Vera Rubin NVL72 共同設計軌道資料中心機櫃 Kyber Galaxy，目標質量與體積為地面 Oberon 的三分之一，預計 2027 年首發，Citi 趁發布出 Flash。

核心論點是硬體價值轉向無線纜 NVLink 中板、電源轉換與散熱，台光電（CCL）、奇鋐（散熱）可能受惠；鴻海憑 DSX Pod 合作有機會成為機櫃組裝商，xAI＋SpaceX 可望成為 2027 年新增客戶。組裝商身分仍屬推測。

---

## Citi 完整投資邏輯鏈

| 論點層次 | Exhibit | 內容 |
|---|---|---|
| 事件確認 | Fig. 1 | NVIDIA 與 SpaceX 共同設計 Vera Rubin NVL72 太空版機櫃 |
| 設計差異 | Fig. 2 | 無線纜、太空等級零組件、太陽能供電與散熱器散熱 |
| 價值轉移 | Fig. 1–2 | 中板、電源轉換、散熱取代線纜成為價值核心 |
| 受益排序 | 報告文字 | 台光電、奇鋐為中板與散熱的潛在受益者 |
| 組裝夥伴 | Fig. 3–4 | 鴻海有 DSX Pod 合作基礎，可能承接機櫃組裝 |
| **結論** | 報告封面 | **鴻海 2027 年有上行空間，xAI＋SpaceX 成為新資料中心客戶** |

> **報告最大邏輯缺口**：鴻海是否為 Kyber Galaxy 機櫃組裝商，報告用的是「could potentially」的推論（現有合作＋Tech Day 技術展示），沒有公司或 NVIDIA 證實；也沒有給出出貨量、單櫃價值或對鴻海 EPS 的量化貢獻，「2027 年上行」目前無數字可驗證。

---

## 報告核心觀點

| 主題 | Citi 觀點 | 市場共識 | 是否 Contra-Consensus |
|---|---|---|---|
| 軌道 AI 推論 | 在衛星資料產生處做推論，減少回傳地面的原始資料量、加快野火偵測等時效性應用 | 報告未提 | 否（新應用題材） |
| 硬體價值轉移 | 無線纜 NVLink 中板、電源轉換與散熱取代 Oberon 的線纜互連成為價值核心 | 報告未提 | 報告未明示 |
| 受益供應商 | 台光電（CCL）與奇鋐（散熱）作為現有 NVIDIA 供應商與先進技術領先者，可能受惠於軌道資料中心中板與散熱方案 | 報告未提 | 報告未明示 |
| 鴻海定位 | 受惠 DSX Pod 與 Kyber Galaxy，來自 CSP 與 xAI／SpaceX 等 neocloud 的上行 | 市場近期擔憂 AI 投資見頂 | 是（逆著「AI 投資見頂」的擔憂） |

**偏好排序**：鴻海（組裝＋DSX Pod）居首，台光電、奇鋐為供應鏈次層受益。  
**零件/個股偏好**：中板（高速 CCL、連接器）、電源轉換、散熱；太空等級電子零組件。

---

## Fig. 1｜Kyber Galaxy

![Fig. 1](../assets/20261202_Citi_Rubin-Into-Orbit/exhibit_01.png)

### 解讀摘要

圖中是 Kyber Galaxy 外觀與配置：72 顆 Rubin GPU、36 顆 Vera CPU，前面板 10 個運算刀片＋4 個交換刀片、後面板 8 個運算刀片＋5 個交換刀片，中間是 NVLink 中板。前後合計 18 個運算刀片、9 個交換刀片，正是報告文字所說「無線纜 NVLink 中板連接 18 個運算刀片與 9 個交換刀片」的實體樣貌，這個配置取代了 Oberon 以線纜互連的做法，是價值從線材轉到中板的起點。

> **原文補充**：NVIDIA 目標讓 Kyber Galaxy 的質量與體積只有地面版 Oberon 系統的三分之一，並計畫 2027 年首次發射；設計用途是在軌道上執行 AI 推論，包含就近處理衛星資料。

### 表格

| 項目 | 數量 |
|---|---|
| Rubin GPU | 72 |
| Vera CPU | 36 |
| 前面板：運算刀片／交換刀片 | 10／4 |
| 後面板：運算刀片／交換刀片 | 8／5 |
| 合計：運算刀片／交換刀片 | 18／9 |

> **洞察一**：72 顆 GPU 與 36 顆 CPU 分攤到 18 個運算刀片，平均每個刀片 4 顆 Rubin GPU＋2 顆 Vera CPU（72 ÷ 18 = 4；36 ÷ 18 = 2，為依圖中數字做的算術推導，非報告明述）。

---

## Fig. 2｜Kyber Galaxy

![Fig. 2](../assets/20261202_Citi_Rubin-Into-Orbit/exhibit_02.png)

### 解讀摘要

NVIDIA 官方簡報把太空版設計歸納成三項：緊湊的無線纜設計、太空等級材料與零組件、太陽能供電加散熱器冷卻。這三項正好對應 Citi 判斷的價值轉移方向——無線纜 NVLink 中板（高速 CCL、連接器與太空等級電子）、電源轉換、以及用液冷迴路把運算與交換刀片的熱帶到航天器散熱器。與 Fig. 1 是不同圖（Fig. 1 為外觀與刀片配置，本圖為設計理念三分），並非重複刊出。

> **原文補充**：太陽能板供電；液冷迴路將運算與交換刀片的熱帶往航天器散熱器；無線纜 NVLink 中板取代 Oberon 的線纜式互連。Citi 認為身為現有 NVIDIA 供應商且技術領先的台光電（EMC）與奇鋐（AVC），也可能受惠於軌道資料中心的中板與散熱方案。

### 表格

| 設計重點 | 對應零組件機會（Citi 文字） |
|---|---|
| Compact, Cableless Design | 無線纜 NVLink 中板、高速 CCL、連接器 |
| Space-Qualified Materials & Components | 太空等級電子零組件 |
| Solar-Powered, Radiator-Cooled | 電源轉換、液冷迴路與散熱 |

> **值得驗證**：Citi 把台光電、奇鋐列為「可能」受益者，依據是兩者現為 NVIDIA 供應商，並非已確認的 Kyber Galaxy 供應名單。若實際中板用料或散熱方案由其他供應商取得，這兩檔的題材將落空；報告也沒有提供單櫃用量，無法估算貢獻。

---

## Fig. 3｜Nvidia DSX Pod

![Fig. 3](../assets/20261202_Citi_Rubin-Into-Orbit/exhibit_03.png)

### 解讀摘要

照片為 Foxconn 與 NVIDIA 聯名展示的 DSX Pod，是 AI 工廠用的模組化資料中心單元。Citi 引用這項合作作為鴻海的核心論據：此前 GTC Berlin 與 10 月鴻海科技日已宣布 DSX Pod 合作，並把 AI 工廠部署時間縮短到僅 14 天；加上科技日已展示軌道科技，Citi 因而推論鴻海「可能」承接 Kyber Galaxy 機櫃組裝。

> **原文補充**：Citi 認為在近期 AI 投資見頂的疑慮升溫下，鴻海仍然定位良好，上行來自 CSP 與 xAI／SpaceX 等 neocloud；xAI＋SpaceX 可望在明年成為鴻海重要的資料中心客戶。

> **洞察二**：這條論點的推理鏈是「既有合作（DSX Pod）＋公開展示（科技日軌道技術）→ 可能組裝」，而 MS 12/1 的 Kyber Galaxy 報告也提到鴻海集團為組裝夥伴但未經公司證實（見 [[20261201_MS_Kyber-Galaxy-AI-Infrastructure]]，該處屬另一份報告，非本報告內容），兩家券商都是推論而非公司揭露，彼此不能互相當作驗證。

---

## Fig. 4｜Nvidia DSX full-stack AI factory platform

![Fig. 4](../assets/20261202_Citi_Rubin-Into-Orbit/exhibit_04.png)

### 解讀摘要

這是 NVIDIA 在活動現場展示的 DSX 全端 AI 工廠平台簡報：上層是 CUDA-X 函式庫、平台函式庫與開放模型，下層是各個硬體模組——Vera Rubin NVL72、NVLink 6 交換器、Vera BlueField-4 運算與儲存、Spectrum-6 交換器、Groq 3 LPX、Vera RTX 運算。（以上模組名稱為依簡報畫面辨識，畫面解析度有限。）意義在於 DSX Pod 不是單一機櫃，而是涵蓋運算、網路、儲存的整套部署單元；Kyber Galaxy 則與其共用 Vera Rubin NVL72 這一世代平台。

> **原文補充**：Citi 認為鴻海同時受惠於 DSX Pod 與 Kyber Galaxy，來自 CSP 與 xAI／SpaceX 等 neocloud 的需求，對鴻海明年獲利成長有上行潛力。

> **洞察三（配合 Fig. 3）**：Fig. 3 的實體 Pod 與 Fig. 4 的平台簡報合看，Citi 對鴻海的論點是「整套 Pod 部署速度（14 天）」而不是單一機櫃毛利，驗證重點應放在 Pod 的訂單與客戶（xAI／SpaceX），而非 Kyber Galaxy 單櫃價值（報告未提供）。

---

## 相關個股清單

| 類別 | 公司 | Ticker | 評等 | 備註 |
|---|---|---|---|---|
| 組裝 | 鴻海 | 2317 | Buy（1） | TP NT\$400（15x 2026E–27E 平均 EPS，位於歷史交易區間高端）；DSX Pod 與 Kyber Galaxy 潛在組裝商 |
| CCL | 台光電 | 2383 | Buy（1） | TP NT\$7,400（28x 2027E EPS 平均）；無線纜 NVLink 中板潛在受益 |
| 散熱 | 奇鋐 | 3017 | Buy（1） | TP NT\$4,350（25x 2027E EPS）；軌道資料中心散熱方案潛在受益 |
