# 小家庭分購 SplitBuy TW

大包裝拆份計價、自動結算、防浪費份數建議，一鍵傳 LINE 群。

## 📱 手機測試
https://t1ina2003.github.io/261212_SplitBuy_TW/

## 趨勢與稀缺證據
2025 年一至二人戶占 51.6% 首度過半（https://www.taiwannews.com.tw/news/6426758 ），一人宅占 32.6%。稀缺：量販大包裝不適合小家庭，分購靠 FB 社團/LINE 群人工記帳，誰付了沒付常搞混。

## 功能
純前端 MVP（HTML/CSS/JS 單檔），手機優先，資料存 localStorage，不需註冊、無後端、無 API key。打開上方連結即可互動測試，含範例資料。

## 三個 AI 分工
Antigravity (agy) 主導設計（提出食量防浪費拆單）；Claude 建議誰還沒付提醒（本版以付款標記實現）；Codex 建議取貨清單與結算摘要（本版以複製 LINE 結算文字實現）。
協調者（Muse）先做 Threads/Facebook/Dcard 與新聞趨勢研究，整理同一份 brief，以非互動模式呼叫 Claude Code（`claude -p`）、Codex CLI（`codex exec`）、Antigravity（`agy -p`），要求回傳：三方向核心功能、最推薦方向、差異化點子；再收斂實作。

## Gitflow
- `main`：穩定版，GitHub Pages 從此發布
- `develop`：整合分支
- `feature/mvp`：主要功能開發，完成後 merge 回 `develop`，再 merge 到 `main`

## 後續可發展
帳號與多人同步、即時資料串接、分享連結、推播提醒、變現模式驗證（訂閱／媒合／抽成）。
