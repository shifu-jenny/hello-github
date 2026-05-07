---
project: hi
status: doing
owner: Leo
purpose: ShiFu 同事 GitHub 入門教學的 demo repo
---

# CLAUDE.md

## 這是什麼

`shifu-tw/hi` 是一個給 ShiFu 內部同事用的**教學 demo repo**。它不是產品、不是工具、也沒有任何程式碼會被執行。

它存在的唯一目的：讓第一次接觸 GitHub 的同事，**有一個真實、公開、可以下載的 repo 當練習對象**，順利完成「把一份雲端 repo clone 到自己電腦」這個動作。

## 內容組成

| 檔案 | 對象 | 用途 |
|------|------|------|
| `README.md` | 同事（人類） | 教學主檔，介紹 3 種下載方法 + 練習任務 |
| `hello.md` | 同事（人類） | 下載成功後第一份「打開來看」的範例檔 |
| `CLAUDE.md` | AI agent | 你正在看的這份，說明這個 repo 是什麼、不是什麼 |

## 給 AI agent 的注意事項

- **不要把這個 repo 當成需要功能開發的專案**。它沒有 build、沒有 test、沒有部署。
- 修改內容時保持「面向新手」的語氣：白話、避免術語堆疊、命令列指令一定附上下文。
- 不要加 emoji 滿版（README 標題的一個 👋 是刻意保留的歡迎用，其他位置克制使用）。
- 內容若擴充，優先補：截圖步驟、常見錯誤排除、各 OS（Mac / Windows）差異。

## 何時這個 repo 該被淘汰

當 ShiFu 內部有更完整的 onboarding 流程（例如 Notion 教學手冊、影片）取代它時，這個 repo 可以歸檔（轉 archived 而非刪除，保留歷史）。
