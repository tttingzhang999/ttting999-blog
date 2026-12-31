---
title: 2026 台灣棒球數據分析競賽第三名心得
description: 和兩位隊友把改良過的 Elo 評分系統套用到中職的投打對決，拿下 2026 台灣棒球數據分析競賽球隊經營戰略組第三名。
date: "2026-12-31"
tags:
  - Baseball
  - CPBL
  - Elo
category: 心得
author: Ting Zhang
image: "/images/blog/2026-baseball-analytics-contest/banner.jpg"
---

最近在工作之餘發現一個有趣的比賽「2026 台灣棒球數據分析競賽」，沒有想太多就先報名了。中間在選題與實驗設計的過程中遇到很多困難，但我們也一一克服，最後以隊名「永遠想念盧記左」拿下球隊經營戰略組第三名。

![決賽當天，我們在會場座位上討論](/images/blog/2026-baseball-analytics-contest/team.jpg)

我們的題目是「成績單看不到的對手：用 ELO 等級分解讀中職投打」。

從王牌投手手中敲出的安打，和從敗戰處理手中敲出的安打，在打擊率、OPS 這類傳統數據裡的價值完全一樣。但有在看球的人都知道，這兩支安打的難度差很多。

所以我們借用西洋棋的 Elo 評分系統，把每個打席當成打者和投手的一場對決，再依照棒球的特性調整公式。每位球員都有一個分數，打贏越強的對手，加分也越多。

以 2026 年 9 月 18 日潘傑楷從勝騎士手中敲出的二壘安打為例，在我們的比賽版本裡可以加 34.2 分。同一支安打如果是從當天排在後段的投手手中敲出來，就只會加 26.1 分。

![決賽上台報告，投影片是魔力藍與魔鷹的 Elo 對決](/images/blog/2026-baseball-analytics-contest/presentation.jpg)

我們分析了中職 2023 到 2026 年四個球季、超過 10 萬個打席，把結果濃縮成一個分數，讓不熟進階數據的球迷也能快速看懂球員近況。

> 不過 Elo 描述的是球員近況，沒辦法拿來預測下一場的表現，且只包含打擊成績，沒有把守備和跑壘算進去。

我們也做了一個簡單的網站 [CPBL ELO](https://cpbl-elo.tttingzhang999.com/)，可以查各選手目前的分數與排行，中職 2027 賽季開始以後也會持續更新。

感謝主辦單位與評審的肯定，也感謝隊友[陳騰睿](https://www.linkedin.com/in/teng-ruei-chen/zh/)和[盧禹叡](https://www.linkedin.com/in/uray-lu/)的支持。

## 參考資料

- [2026 台灣棒球數據分析競賽簡章](https://twsbss.blogspot.com/2026/07/SabrContest2026.html)
- [2026 台灣棒球數據競賽決賽賽後報導](https://twsbss.blogspot.com/2026/12/2026_01802996023.html)
