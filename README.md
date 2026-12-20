# 經濟學 Economics 筆記與報告

臺灣科技大學「經濟學 Economics（MI1002301）」的學習資料：期中考重點整理、測驗專區，以及分組報告 7「青年低薪及失業」的簡報、講稿與 PDF。

## 線上瀏覽

| 內容 | 網址 |
|---|---|
| 期中考重點整理 | https://kaigiii.github.io/Economics-note/ |
| 測驗專區 | https://kaigiii.github.io/Economics-note/quiz.html |
| 分組報告・簡報 | https://kaigiii.github.io/Economics-note/youth-report/ |
| 分組報告・講稿（手機版） | https://kaigiii.github.io/Economics-note/youth-report/script/ |
| 分組報告・PDF | https://kaigiii.github.io/Economics-note/youth-report/youth-low-pay-and-unemployment.pdf |

---

## 期中考重點整理與測驗

- `index.html`：Ch1–Ch6 與 Appendix B（無異曲線）的重點、公式總整理、易混淆觀念。講義圖片放在 `img/`。
- `quiz.html`：課前準備、作業與小考題目的測驗專區，共 484 題：Ch1–Ch6（258 題）與 Ch12、Ch14、Ch19–Ch21（226 題）。可複選章節（或一鍵選期中／期末範圍），並用「隨機順序」打亂題目做模擬測驗。每題附中文解析；有表格的題目附原題截圖（`img/quiz/`，已遮掉答案）。

---

## 分組報告 7：Youth Low Pay & Unemployment

**Group 7**：范愷鈞（B11209044）、楊岷澤（B11509007）、張銘軒（B11509023）、魏浩宇（B11509030）、李睿豐（B11509031）
**報告日期**：2026/12/14（課程進度 Ch21 Unemployment 當週）
**長度**：20 分鐘（英文報告，含同學提問回覆）

核心觀點：**青年低薪與失業是同一個問題的兩面**——年輕人進入勞動市場的第一步太弱。報告依老師的三個討論題展開，並用課本 Ch4、Ch14、Ch21 的概念分析。

| # | 段落 | 講者 | 對應討論題 |
|---|---|---|---|
| 1–5 | The numbers：台灣 15–24 歲失業率 11.59%（整體的 3.4 倍）、全球數據、起薪與薪資分布 | 范愷鈞 | — |
| 6–9 | The causes：摩擦性／結構性／循環性失業、低薪的供需分析、AI 對入門職缺的影響、疤痕效應 | 楊岷澤 | 討論題 1 |
| 10–13 | What government can do：供給面 vs 需求面政策、針對低薪的三個工具、比較與建議 | 張銘軒 | 討論題 2 |
| 14–16 | What we can do：個人策略、現有資源（產業新尖兵計畫）、資管系學生的規劃 | 魏浩宇 | 討論題 3 |
| 17 | Wrap-up：三個結論 | 李睿豐 | — |
| 18–23 | 回答同學提問（一題一頁，Q1–Q6） | Q1 范愷鈞、Q4 魏浩宇，其餘李睿豐 | — |
| 24–25 | 參考資料、致謝 | 李睿豐 | — |

### 簡報操作

用瀏覽器打開簡報網址即可，電腦、平板、手機都能用。

| 動作 | 下一步 | 上一步 |
|---|---|---|
| 滑鼠／觸控 | 點畫面右側（約右邊 2/3） | 點畫面左側 1/3 |
| 鍵盤／簡報筆 | → 、空白鍵、Enter、PageDown | ← 、Backspace、PageUp |
| 手勢 | 向左滑 | 向右滑 |

- **F** 或右下角按鈕：全螢幕（移動滑鼠或點一下畫面時才會出現）
- **Home**：回到第一張
- 內容會分段出現：講稿中的 ▶ 標示按下去的時機，每一下都對應講到的那一句。

### 講稿（手機版）

- 上方數字可跳到任一張，左邊色條代表講者。
- **全部**：切換成只看某一位講者的段落。
- **A− / A+**：調整字級；**背**：背稿模式，講稿會模糊，點一下才顯示。
- 「進場」＝換到該頁時自動出現；「▶1」＝按一次後出現；「PAUSE」＝停一拍。
- 頁尾附完整參考資料連結。

### 檔案結構

```
youth-report/
├── index.html                              簡報（單一 HTML，動畫用 GSAP）
├── fonts/                                  字型（僅保留簡報用到的字）
├── assets/photos/                          照片
├── youth-low-pay-and-unemployment.pdf      PDF 版（25 頁簡報＋3 頁完整問答附錄）
└── script/
    ├── index.html                          講稿手機版
    └── 逐字稿.md                           講稿文字檔（含參考資料）
```

### 資料與素材來源

- 數據：主計總處、勞動部、內政部、ILO《Global Employment Trends for Youth 2026》、Eurostat、Stanford Digital Economy Lab、Kahn (2010) 等，完整清單見簡報「References」頁與 `script/逐字稿.md`。
- 照片：[Unsplash](https://unsplash.com/)（Unsplash License，可免費使用），攝影師 RUT MIIT、ThisisEngineering、Nathan Sack。
- 字型：Inter、DM Serif Display、Noto Sans TC（SIL Open Font License）。
- 圖表（供需圖、疤痕效應示意圖等）為自行以 SVG 繪製。
