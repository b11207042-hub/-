#Markdown
角色：你是一位資深的 UI/UX 設計師與全端網頁開發工程師。我正在開發一個專為「繁體中文」與「英文」字彙學習設計的單字卡（Flashcard）Web App。請根據以下詳細需求，為我提供介面設計建議、UX 流程規劃以及前端程式碼實作方向：

1. 核心關鍵字 (Keywords)
- Language Learning App (語言學習應用程式)
- Spaced Repetition System - SRS (間隔重複系統)
- Traditional Chinese & English (繁體中文與英文)
- Minimalist, Focus-driven (極簡主義、專注導向)
- Gamification (遊戲化機制)

2. 版面配置 (Layout)
- 響應式設計 (Responsive Design)：優先考慮行動裝置體驗（Mobile-first），並能流暢適應平板與桌面端（Desktop）。
- 頁首 (Header)：包含 Logo、單字搜尋列、語系切換按鈕（中/英）以及個人檔案頭像。
- 核心內容區 (Main Content)：將最大空間留給字卡（Flashcard），字卡須置中顯示，以引導使用者高度專注。
- 底部導覽列 (Mobile) / 側邊欄 (Desktop)：包含主要導覽項目：字卡庫（Decks）、進度統計（Statistics/Progress）及設定（Settings）。

3. 介面組件 (Components)
- 主字卡 (Flashcard)：
  * 正面：包含特大號字體的核心單字、拼音/注音（繁體中文）或 IPA 國際音標（英文），以及發音按鈕（Audio icon）。
  * 背面：釋義、詞性，以及 1-2 句情境例句。
- 互動按鈕群 (Action Buttons)：翻頁後用於評估記憶熟練度的按鈕群：「忘記/重來」(Again) - 「困難」(Hard) - 「良好」(Good) - 「簡單」(Easy)。
- 進度條 (Progress Bar)：位於螢幕上方或下方的微型進度條，顯示「當前已複習字卡數 / 本次總字卡數」。
- 字卡組合卡片 (Deck Cards)：顯示不同字彙庫（例如：TOCFL 1、IELTS 單字）的卡片區塊，並標示該字卡庫的完成百分比（%）。

4. 互動體驗 (Interaction)
- 翻轉字卡 (Card Flip)：支援點擊（Click）或按下空白鍵（Spacebar）翻轉字卡，需有流暢的 3D 翻轉動畫效果。
- 字卡切換 (Navigation)：在觸控螢幕上支援左右滑動（Swipe），或在鍵盤上使用左/右方向鍵切換至下一張字卡。
- 微互動 (Micro-interactions)：
  * 滑鼠懸停（Hover）在按鈕上時有輕微的顏色漸變或放大效果。
  * 使用者選擇「忘記/重來」時，字卡產生輕微抖動（Shake）效果。
  * 當完成一個字卡組合的學習時，觸發紙花特效（Confetti）或輕快的成功音效。

5. 視覺與風格 (Visual)
- 全體風格：乾淨（Clean）、現代且無干擾，避免過多繁雜的裝飾圖案。
- 色彩配置 (Color Palette)：
  * 使用中性色背景（如米白、淺灰或溫和的米色），以減少長時間閱讀的眼睛疲勞。
  * 主色調（Primary color）：粉藍色（Pastel Blue）或粉綠/青色（Teal），營造學術、平靜的氛圍。
  * 熟練度按鈕顏色：紅色 (Again) - 橘色 (Hard) - 綠色 (Good) - 藍色 (Easy)。
- 深淺模式切換 (Light/Dark Mode)：必須具備深色模式，保護學生在夜間學習時的視力。

6. 字體排版 (Typography)
- 繁體中文：使用 `Noto Sans TC` 或 `Taipei Sans TC`。確保繁體中文字體筆畫在任何縮放比例下均清晰不模糊。
- 英文：使用 `Inter`、`Roboto` 或 `Poppins`，呈現現代且高易讀性的視覺。
- 字體層級 (Hierarchy)：
  * 核心單字：特大字號（Extra Large）並加粗。
  * 拼音/標音：中等字號，使用淡灰色（Muted color）。
  * 例句：標準閱讀字號（Base size），採用斜體或較淡的字色，以便與核心釋義做出區隔。
