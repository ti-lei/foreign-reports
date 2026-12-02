---
modified: 2026-12-02
type: 產業報告
broker: Morgan Stanley
date: 2026-12-01
sectors: [AI伺服器, PCB, CCL, 連接器]
---

# MS｜Kyber Galaxy AI Infrastructure 供應鏈受益股

**券商**：Morgan Stanley  
**分析師**：Howard Kao、Irene Yen、Andy Meng, CFA  
**日期**：2026-12-01  
**主題**：Kyber Galaxy AI Infrastructure Supply Chain Beneficiaries（NVIDIA 軌道資料中心機櫃 Kyber Galaxy）  
**評級**：Industry View In-Line（Greater China Technology Hardware）  
<a href="https://layx.uk/dl?g=產業&b=MS&d=20261201&h=Kyber-Galaxy-AI-Infrastructure">📎 下載 PDF</a>

---

## 報告總結

NVIDIA 與 SpaceX 合作推出 Vera Rubin NVL72 Space Computing Platform，MS 趁機櫃架構與零件規格曝光，依供應鏈查核盤點大中華區受益股：新機櫃 Kyber Galaxy 以 84 層中板 PCB 取代線纜匣、改採 M10 等級 CCL，板價預估 US\$5k+（VR200 NVL72 的 Bianca 板約 US\$1.1k），因此 PCB／CCL 的單櫃價值最先被重估。

結論偏「點名受益者」而非量化：EMC（CCL）、WUS／TTM（PCB）、Lotes／FIT（SOCAMM 連接器）、HH／FII（組裝）。報告未給出貨量或單櫃 BOM 總額，放量時點預估約 2027 年底，且鴻海集團為唯一組裝夥伴的說法尚未經公司證實，屬早期、選擇權性質的題材。

---

## MS 完整投資邏輯鏈

| 論點層次 | Exhibit | 內容 |
|---|---|---|
| 需求載體確認 | 封面 | NVIDIA 與 SpaceX 合作推出 Vera Rubin NVL72 Space Computing Platform，機櫃代號 Kyber Galaxy |
| 機櫃架構 | Exhibit 1 | 18 個 compute tray ＋ 9 個 NVSwitch tray，前後分置，中間夾單片中板 PCB |
| 運算板設計 | Exhibit 2 | 每片 compute board 4 GPU、2 CPU、16 SOCAMM、4 SSD，取消 GPU socket |
| 受益排序 | Exhibit 1、2 | 中板（PCB／CCL）價值最大、SOCAMM 連接器按模組數放大、組裝與液冷連接器為輔 |
| **結論** | 封面 | **EMC、WUS／TTM、Lotes／FIT、HH／FII 為大中華區關鍵受益者；放量約 2027 年底** |

> **報告最大邏輯缺口**：全文沒有出貨量、單櫃 BOM 總額或軌道資料中心部署規模，受益排序只能停在定性層級；且 84L／M10 CCL、鴻海獨家組裝、ZQD 液冷連接器均來自供應鏈查核，未經公司確認。

---

## 報告核心觀點

| 主題 | MS 觀點 | 市場共識 | 是否 Contra-Consensus |
|---|---|---|---|
| 運算板設計 | 每板 4 GPU／2 CPU／16 SOCAMM／4 SSD，較 Cordelia 取消 GPU socket | 報告未提供 | 未明示 |
| 中板 PCB／CCL | 84L 中板取代線纜匣，採 M10 級 CCL，板價 US\$5k+（Bianca 板約 US\$1.1k） | 報告未提供 | 未明示 |
| 液冷連接器 | 預期採 OCP 2026 發表的新 QD 設計 ZQD | 報告未提供 | 未明示 |
| 組裝 | HH／FII 可能為 SpaceX 軌道運算系統唯一組裝夥伴（未經公司證實），放量約 2027 年底 | 報告未提供 | 未明示 |

**偏好排序**：報告未排序，僅點名各環節受益者。  
**零件／個股偏好**：CCL＝EMC；PCB＝TTM Technologies／WUS；SOCAMM 連接器＝Lotes、FIT；組裝＝Hon Hai／FII。

---

## Exhibit 1｜Kyber Galaxy Orbital Compute Rack Layout

![Exhibit 1](../assets/20261201_MS_Kyber-Galaxy-AI-Infrastructure/exhibit_01.png)

### 解讀摘要
Kyber Galaxy 把 18 個 compute tray 與 9 個 NVSwitch tray 對半分置於中板兩側，前側 10 compute＋4 switch、後側 8 compute＋5 switch，兩側托盤共用同一片中板 PCB（圖中橘色直條）。互連架構的關鍵變化是「中板取代線纜匣」：單一櫃只有一片中板，所有高速訊號都經過它，因此單板的層數、板材等級與價格會決定這個零件的供應商格局。從托盤數看，前側 14 個、後側 13 個，合計 27 個，與 18＋9 一致。

> **原文補充**：中板為 84 層設計，取代原先的線纜匣（cable cartridge），簡化互連；供應鏈查核顯示採 M10 等級 CCL，可能受益者為 TTM Technologies／WUS（PCB）與 EMC（CCL）。較高等級 CCL 可支撐板價 US\$5k+，對照 VR200 NVL72 的 Bianca 板約 US\$1.1k。

### 表格

| 位置 | Compute tray | NVSwitch tray | 合計 |
|---|---|---|---|
| Front（前側） | 10 | 4 | 14 |
| Back（後側） | 8 | 5 | 13 |
| **合計** | **18** | **9** | **27** |

| 其他組件 | 數量 | 說明 |
|---|---|---|
| Midplane PCB | 1 | 圖例橘色；位於前後兩側之間，84L、M10 級 CCL（原文） |

> **洞察一**：單櫃只有一片中板，板價 US\$5k+ 對 Bianca 板約 US\$1.1k 為 5.0 / 1.1 ≈ 4.5 倍以上。價值集中在一片板上，意味著 PCB 與 CCL 的受益程度取決於極少數廠商（TTM／WUS、EMC）的良率與認證進度，而不是靠托盤數量放大。

> **值得驗證**：US\$5k+ 對 US\$1.1k 的比較基礎報告沒有說明（單片中板對 Bianca 板，且未註明是否為同一單位），且 84L 與 M10 級 CCL 都來自供應鏈查核。若實際板價低於 US\$5k 或規格調降，PCB／CCL 的受益幅度會明顯縮小。

---

## Exhibit 2｜Kyber Galaxy Compute Board Layout

![Exhibit 2](../assets/20261201_MS_Kyber-Galaxy-AI-Infrastructure/exhibit_02.png)

### 解讀摘要
單片運算板整合 4 顆 GPU、2 顆 CPU、16 條 SOCAMM 記憶體模組與 4 顆 SSD，其中 SOCAMM 分成兩組，各環繞一顆 CPU 排列，GPU 排在板子上緣。報告指出相較 Cordelia 設計，此板取消 GPU socket，GPU 與板子之間少了一層可插拔連接，圖中 4 顆 GPU 也都直接排在同一片板上。SOCAMM 數量（每板 16 條）是連接器用量的放大點，所以報告點名 Lotes 與 FIT 為受益者。

> **原文補充**：液冷連接器方面，供應鏈查核顯示 Kyber Galaxy 將採用 OCP 2026 發表的新 QD 設計 ZQD；組裝端 HH／FII 可能是 SpaceX 軌道運算系統的唯一組裝夥伴（兩家公司尚未證實），部署預計隨規模擴大、約 2027 年底放量。

### 表格

| 元件 | 每片 compute board | 每櫃（自行推算：×18 compute tray） |
|---|---|---|
| GPU | 4 | 72 |
| CPU | 2 | 36 |
| SOCAMM | 16 | 288 |
| SSD | 4 | 72 |

> **洞察二（配合 Exhibit 1）**：每櫃 18 個 compute tray × 每板 4 GPU = 72 GPU，與報告把平台稱為 Vera Rubin NVL72 的命名一致，可作為架構圖的交叉驗證。SOCAMM 每櫃 16 × 18 = 288 條；若每條 SOCAMM 搭配一個連接器（SOCAMM 為單模組單連接器的一般設計，此為外部知識，報告未載明），則單櫃連接器用量約 288 個，Lotes／FIT 的受益來自「顆數」，而中板的受益來自「單價」，兩者邏輯不同。

> **洞察三（配合 Exhibit 1、2）**：取消 GPU socket 會讓連接器用量減少，但 SOCAMM 與液冷 ZQD 連接器仍在，所以連接器類供應商的結構是「socket 減少、SOCAMM 與 QD 增加」，淨影響報告沒有量化，不宜直接當作增量題材。

---

## 相關個股清單

| 類別 | 公司 | Ticker | 評等 | 備註 |
|---|---|---|---|---|
| CCL | 台光電 EMC | 2383.TW | OW | M10 級 CCL 供應商（評等取自報告附錄評等清單，2026-09-14） |
| PCB | TTM Technologies | TTMI US | — | 84L 中板可能受益者（MS 非本報告評等標的） |
| PCB | WUS（滬電股份） | 002463.SZ | — | 84L 中板可能受益者（Ticker 為外部知識，報告未載） |
| SOCAMM 連接器 | 嘉澤 Lotes | 3533.TW | OW | 評等取自報告附錄評等清單，2026-10-27 |
| SOCAMM 連接器 | FIT Hon Teng | 6088.HK | EW | 評等取自報告附錄評等清單，2026-11-09 |
| 組裝 | 鴻海 Hon Hai | 2317.TW | OW | 可能為 SpaceX 軌道運算系統唯一組裝夥伴（未經證實） |
| 組裝 | 工業富聯 FII | 601138.SS | OW | 同上 |
