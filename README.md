## 新手安裝：照順序做就好

![新手安裝四步驟](images/new-user-install-steps.jpg)

想試 Afabim，卻卡在「pyRevit 怎麼裝」？照下面四步做就好：

1. 下載 pyRevit v5：[pyRevit v5 下載位置](https://github.com/pyrevitlabs/pyRevit/releases/tag/v5.1.0.25094+1017)
2. 看 pyRevit 安裝影片：[pyRevit安裝展示.mp4](https://afabim.github.io/afabim-office/pyRevit安裝展示.mp4)
3. 看 Afabim 安裝影片：[afabim安裝教程影片.mp4](https://afabim.github.io/afabim-office/afabim安裝教程影片.mp4)
4. 下載試用版（到 2027/5/30，Revit 2024）：[Afabim 試用版下載](https://drive.google.com/file/d/1Le89EbdjAG3vZ_uiVTACcMP1jrcg_qaV/view)

---
## 下載程式介紹

- Afabim(試用到270530)(V261201)下載位置
  
   [Afabim(試用到270530)(V261201).zip](https://drive.google.com/file/d/1Le89EbdjAG3vZ_uiVTACcMP1jrcg_qaV/view?usp=drive_link)
---
-  afabim安裝教程影片：
  
   [afabim安裝教程影片.mp4](https://afabim.github.io/afabim-office/afabim安裝教程影片.mp4)
- Afabim 官方信箱
  
    revit.afabim@gmail.com
---

-  Web Browser 線上觀看：
  
   [afabim 線上教學網頁](https://afabim.github.io/afabim-office/afabim-tutorial.html)
- 若上方連結無法開啟，請改用備用網址：

  [afabim 線上教學網頁（備用）](https://afabim-office.pages.dev/afabim-tutorial)
---
---
- Afabim是在Revit 2024與pyrevit v5下開發
其功能架構在pyrevit平台,必須先安裝pyrevit
pyrevit是revit 免費api,本身也提供很多工具給
revit使用
(pyrevit相關知識可在google查找)

- Pyrevit v5下載位置

  [ Pyrevit v5下載位置](https://github.com/pyrevitlabs/pyRevit/releases/tag/v5.1.0.25094+1017)
-  pyRevit安裝展示教程影片：
  
   [pyRevit安裝展示.mp4](https://afabim.github.io/afabim-office/pyRevit安裝展示.mp4)

---
---
## AutoCAD 轉 Revit 觀念系列

### 觀念（一）｜從「畫線」變成「蓋房子」

![AutoCAD 轉 Revit 觀念（一）配圖](images/autocad-to-revit-concept-1.jpg)

模擬動畫：[AutoCAD轉Revit觀念一-從畫線到蓋房子.mp4](https://github.com/afabim/afabim-office/raw/main/videos/AutoCAD%E8%BD%89Revit%E8%A7%80%E5%BF%B5%E4%B8%80-%E5%BE%9E%E7%95%AB%E7%B7%9A%E5%88%B0%E8%93%8B%E6%88%BF%E5%AD%90.mp4)

### 觀念（二）｜平面是切出來的，不是畫出來的

![AutoCAD 轉 Revit 觀念（二）配圖](images/autocad-to-revit-concept-2.jpg)

模擬動畫：[AutoCAD轉Revit觀念二-平面是切出來的.mp4](videos/AutoCAD轉Revit觀念二-平面是切出來的.mp4)

延伸旁白教學影片（約 4 分鐘，AutoCAD 圖層與 Revit VV、視圖範圍）：[AutoCAD轉Revit觀念二-延伸-顏色線型與VV旁白教學.mp4](videos/AutoCAD轉Revit觀念二-延伸-顏色線型與VV旁白教學.mp4)

### 觀念（三）｜一棟房子一個檔，不是一疊 dwg

![AutoCAD 轉 Revit 觀念（三）配圖](images/autocad-to-revit-concept-3.jpg)

模擬動畫：[AutoCAD轉Revit觀念三-一棟房子一個檔.mp4](videos/AutoCAD轉Revit觀念三-一棟房子一個檔.mp4)

### 觀念（四）｜線，不能再隨手畫

![AutoCAD 轉 Revit 觀念（四）配圖](images/autocad-to-revit-concept-4.jpg)

模擬動畫：[AutoCAD轉Revit觀念四-線不能再隨手畫.mp4](videos/AutoCAD轉Revit觀念四-線不能再隨手畫.mp4)

---
# Afabim(總介紹)

**以 CAD 思維驅動的 Revit 高效自動化工具集**

Afabim 是專門為 Revit 建築建照申請流程開發的 Pyrevit 工具集，主要目標不是取代 Revit，而是讓熟悉 AutoCAD 的使用者能更快速適應 BIM 工作流程。

---

## 一句話介紹

> Afabim 是一套以 Pyrevit 與 Revit API 開發的 Revit 效率工具，將 AutoCAD 的操作習慣導入 Revit，簡化繁瑣流程，協助建築事務所快速完成建照申請圖，提高繪圖效率。

---

## 開發理念

### 1. 降低 AutoCAD 使用者轉換 Revit 的門檻

AutoCAD 以 **2D 線條繪圖** 為主，而 Revit 則是以 **3D 構件（Building Information Modeling）** 為核心。這種思維上的差異，是許多設計事務所導入 Revit 時最大的障礙。

Afabim 的設計理念，就是：

- 讓 Revit 保有 BIM 的優點，同時具備 AutoCAD 的操作習慣
- 使用者可以用更熟悉的方式進行平面圖編修，而不必完全改變原有的工作模式

### 2. 將 AutoCAD 的操作習慣移植到 Revit

Afabim 將許多 AutoCAD 常用的操作方式重新設計成 Revit 工具，例如：

- 一鍵完成常用命令
- 簡化物件選取方式
- 快速編修牆、柱、梁、門窗
- 提供接近 AutoCAD 的繪圖流程

讓 AutoCAD 使用者不用重新建立整套操作習慣，即可在 Revit 中工作。

### 3. 簡化 Revit 繁瑣的操作流程

Revit 原生許多功能需要經過多層選單與多次點擊。Afabim 利用 Python 與 Revit API 將流程重新整合，例如：

- 原本需要 8～10 個操作步驟
- 簡化成 3～4 個步驟即可完成

減少重複操作，提高繪圖效率，也降低新手學習成本。

### 4. 專注於建照申請圖的實務需求

Afabim 並不是面向大型 BIM 專案管理，而是針對台灣建築事務所最常見的工作內容開發。開發重點包括：

- 建照申請圖繪製
- 平面圖快速修改
- 圖說整理
- 常用元件管理
- 重複性工作自動化

目標是讓設計師把更多時間放在設計本身，而不是花在重複性的操作上。

因此，Afabim 不以材料數量統計、工程成本估算、施工發包等大型公共工程 BIM 管理功能為主要開發方向，而是聚焦於提升**小型建築事務所的日常繪圖效率**。

---

## 定位與差異化

大多數 Afabim 工具並不是在新增 BIM 功能，而是在把 Revit 變得更符合 AutoCAD 使用者的工作習慣，並將建照申請圖的重複工作自動化。這樣的特色使其與市面上著重大型 BIM 管理的工具有明顯區隔——**Afabim 服務的是需要快速產圖、而非複雜資訊管理的小型事務所**。

---

## 開發背景

累積 35 年小型事務所實務經驗與 AutoLISP 開發背景，深知唯有透過軟體提升效率，才是降低事務所人力成本的根本之道。而「把 Revit 當作 AutoCAD 來操作」，正是 Afabim 開發的核心出發點。
