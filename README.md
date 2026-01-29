## A. 公開作品（Public Projects）
### YouTube 影片摘要網頁
輸入 YouTube 連結，自動擷取字幕；若無字幕則使用 Whisper 轉錄，最後生成重點摘要。

**Tech Stack**
- **Backend:** Django 5.2, PostgreSQL, background jobs (threading)
- **Frontend:** Bootstrap 5, Vanilla JS
- **AI/Tools:** OpenAI GPT & Whisper, YouTube Transcript API, yt-dlp

**Highlights**
- 字幕優先：YouTube 字幕 → 無字幕 fallback 到 Whisper
- GPT 自動生成摘要 + 中英雙語輸出（自動語言辨識）
- 6 步驟即時進度顯示
- 支援 TXT 匯出、手機/電腦皆可用

**Repo:** https://github.com/daihuajiang/ytsummary  
<img src="https://github.com/daihuajiang/ytsummary/raw/main/screenshots/homepage.png" width="760" />


## B. 公司專案重點（NDA）
> 因保密與公司政策，程式碼與畫面無法公開；面試可口頭說明架構設計與取捨。

- **PDA 撿貨/包貨系統** — 日完成量 400 → 600（+50%）。負責流程設計、效能與操作體驗優化。  
  `Django` · `HTML` · `jQuery/JavaScript` · `CSS` · `Bootstrap` · `PDA Workflow`

- **儀錶板** — 建立統一頁面呈現每日 KPI，降低人工彙整成本。  
  `Django` · `HTML` · `jQuery/JavaScript` · `CSS` · `Bootstrap`

- **Django 3 → 5 升級** — 後台讀取時間減少 10–20%，降低維護風險。  
  `Django` · `Python` · `Upgrade/Migration` · `Docker`

- **MariaDB → PostgreSQL 遷移** — 複雜查詢頁面效能提升 ~20%。  
  `SQL` · `PostgreSQL` · `Data Migration` · `Docker`


## C. 研究 / 比賽 / 學校專案
- **書法風格文字生成（GAN）** — 在 zi2zi-pytorch 架構上加入 bottleneck Cross-Attention + skeleton 輔助輸入，提升複雜筆畫的生成完整度。  
  `PyTorch` · `GAN` · `U-Net` · `Attention` · `Image-to-Image Translation`  
  **Repo:** https://github.com/daihuajiang/fontgan  
  <img src="https://github.com/daihuajiang/fontgan/raw/main/img/architecture.png" width="760" />

- **智慧型紅綠燈（育秀盃佳作）** — 以 SUMO 模擬路口車流，結合 YOLOv7 車流觀測與 DQN 決策控制動態調整號誌，目標降低平均等待時間。  
  `Python` · `YOLOv7` · `DQN (RL)` · `SUMO` · `OpenCV`  
  **Repo:** https://github.com/daihuajiang/ysedaward_20th_SA204546  
  <img src="http://img.youtube.com/vi/JgcGpmFGeW8/0.jpg" width="560" />
