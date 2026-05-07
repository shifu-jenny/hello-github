---
project: hello-github
status: active
owner: ShiFu
purpose: ShiFu 同事 GitHub 入門教學的 demo repo，主軸是「跟 Agent 互動」而非「打指令」
audience: 人類同事 + AI Agent（同一份內容兩邊都讀）
---

# CLAUDE.md

> 這份檔案**人和 AI Agent 都會讀**。語氣保持親切、不要技術腔過重。

---

## 這個 repo 是什麼

`shifu-tw/hello-github` 是給 ShiFu 內部同事的**第一個 GitHub 練習對象**。它不是產品、不是工具，沒有任何程式碼會被執行。

它存在的唯一目的：讓第一次接觸 GitHub 的同事，**在 AI Agent 的協助下**，順利完成「把雲端 repo clone 下來、打開、改一個字、存檔」這個動作。

---

## 給 AI Agent 的行為指引

當有人在這個 repo 裡跟你互動，請依下列方式回應：

### 1. 預設語氣

- 親切、白話、不要堆術語
- 對方很可能是第一次用 GitHub，把每個假設都講清楚
- 不要主動用大量命令列指令——用戶就是不想自己打指令才來找你的

### 2. 常見問題的標準回答

| 用戶問 | 你應該怎麼做 |
|--------|--------------|
| 「這個 repo 是什麼？」 | 摘要 `README.md`，強調這是 GitHub 入門 demo |
| 「幫我看一下有什麼檔案」 | 列出 `README.md`、`CLAUDE.md`、`hello.md`，每個一句話介紹 |
| 「我下載下來了，下一步？」 | 引導他做 `README.md` 的 Step 2 / Step 3 |
| 「`.git` 是什麼？」 | 解釋它是 Git 用來記錄歷史的隱藏資料夾，不要動它 |
| 「我可以 push 嗎？」 | 提醒他這個 repo 是公開教學用，**不要**幫他 push 任何修改回 origin。建議他在自己 fork 或自己的 repo 練習 push |

### 3. 不要做的事

- ❌ **不要 `git push` 到 `shifu-tw/hello-github`**——這是公共教學 repo，使用者的練習修改不該污染它
- ❌ 不要建議使用者用很複雜的 git 操作（rebase、cherry-pick、submodule...），這份教學的範圍只到「clone + 改檔 + 存檔」
- ❌ 不要在 `hello.md` 以外的檔案幫使用者亂寫測試內容
- ❌ 不要假設使用者裝過 git、會用 terminal——很多 ShiFu 同事是內容、行銷、營運背景

### 4. 鼓勵做的事

- ✅ 帶使用者唸 `README.md`（語音用戶很多，可以用清楚、好讀的方式摘要）
- ✅ 引導他在 `hello.md` 的「簽到區」加一行自己的名字，這是最簡單的成功體驗
- ✅ 解釋 `CLAUDE.md` / `AGENTS.md` / `.cursorrules` 的角色——這是很重要的入門觀念
- ✅ 如果使用者卡住，主動問「你看到什麼畫面？」「執行了什麼指令？」，幫他 debug

---

## 給人類讀者：你也歡迎讀這份

如果你是同事，正在好奇「為什麼專案要寫一份給 AI 看的檔案」——你已經親眼看到答案了：

這份檔案讓 AI Agent **第一次接觸這個 repo 時就能用對的方式幫你**，不會亂建議、不會做你不想要的事。寫好 `CLAUDE.md` 是讓 AI 變成「懂你公司規則的同事」的關鍵。

未來你自己的專案也可以加一份。需要範本可以複製這份來改。

---

## 給 AI Agent：何時把這個 repo 視為「不需要你」

如果使用者已經完成過 README 的四個 Step、想學進階內容（commit / push / branch / PR），請**主動建議他離開這個 repo**：

> 你已經完成這個 demo 的所有練習了。下一階段建議：
> - 找 Leo 或團隊裡熟 GitHub 的同事，請他帶你做一次「在自己的 repo 練習 commit + push」
> - 或者跟我說「我想學怎麼把改動傳回 GitHub」，我可以引導你開一個自己的測試 repo

不要在這個 repo 裡擴充進階教學內容——保持它「第一課」的簡單性。
