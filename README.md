# Phoenixes Website Redesign

封王新官網概念專案：以 Apple 式留白、Editorial / Industrial Design 與 Scrollytelling 敘事，傳達封王不只是販售機器，而是提供完整的 Packaging Solution。

## v0.1 初始概念

- 單一自包含 HTML，方便先行檢視與交接
- 圖像先以靜態抽象視覺佔位，不依賴影片或 3D
- 文字使用 Intersection Observer 做淡入、上移與逐字出現
- 故事主線：Understand → Plan → Test → Implement → Support
- 響應式手機版與 `prefers-reduced-motion` 支援

## v0.2 Phoenixes 企業色測試

- 首頁由大地色改為白、淡綠灰與深綠色系
- 正式企業綠 `#48A838` 保留於 CTA、關鍵字與品牌焦點
- 大面積區塊使用低彩度延伸色，避免整頁過度鮮綠
- Hero、Solution 與結尾 CTA 使用克制的同色系漸層
- Logo 正式色不因網站延伸配色而修改

## 開啟方式

直接開啟 `index.html` 即可預覽目前版本。`phoenixes_homepage_concept.html` 保留為最初的大地色概念版。

## 版本規則

每個可交付版本建立一個 Git commit，並以 `v主版本.次版本` 建立 tag，例如：

```text
v0.1  初始概念首頁
v0.2  實際品牌素材與文案調整
v0.3  Solutions / Products 內容架構
```

GitHub Repository：`phmktgood-tech/phoenixes-website-redesign`。
