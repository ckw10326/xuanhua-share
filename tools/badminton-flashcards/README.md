# 羽球技術閃卡（badminton-flashcards）

- 這是什麼：羽球技術與發力要點的閃卡複習網頁（不是反應訓練器）。
- 用途：練球前用手機快速複習技術修正與力量傳遞。
- 網址：https://ckw10326.github.io/xuanhua-share/tools/badminton-flashcards/
- 來源：2026-12-23 自獨立專案 `badminton-flashcards` 併入 `xuanhua-share`；舊專案不再使用，舊網址會轉址到這裡。

## 包含主題

- **技術修正**：防禦接殺、搓撥撲網、殺球連貫
- **力量傳遞**：單腳發力、轉身跳越、手臂收尾

## 使用方式

- 上方按鈕切換主題
- 下方按鈕或 `←` `→` 方向鍵切換卡片

## 新增卡片

編輯 `data/cards.js`，在對應主題的卡片清單新增一筆資料即可，不需要改動 HTML 結構。呈現邏輯在 `js/app.js`，樣式在 `css/styles.css`。
