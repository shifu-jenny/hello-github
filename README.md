# Hello, GitHub! 👋

這是 ShiFu 同事的 GitHub 入門練習 repo。**人和 AI Agent 都讀同一份內容**——你看的這份 README、和 Cursor／Claude Code 進這個專案時讀的，是同一個檔案。

---

## 為什麼這份教學長這樣

過去學 GitHub 要記一堆指令（`git clone`、`git pull`、`cd`...），但我們現在做事的方式變了：

> **你不用自己打指令，跟你的 AI Agent 說人話就好。**

所以這份教學的重點不是教你怎麼打指令，而是教你：
1. 怎麼**請你的 Agent** 幫你下載一個 repo
2. 下載完之後，**跟 Agent 說什麼** 可以開始工作
3. 為什麼專案裡都會有一份 `CLAUDE.md`（給 Agent 看的說明書）

---

## 你會用的 Agent 工具

ShiFu 同事最常用的有三種，挑你裝過的就好：

| 工具 | 你會在哪裡跟它說話 |
|------|---------------------|
| **Claude Code** | 終端機（Terminal）裡的對話框 |
| **Cursor** | 編輯器右側的 Chat 面板 |
| **Claude Desktop** | App 視窗裡的對話框 |

下面所有「跟 Agent 說」的範例，三種都通用。

---

## Step 1：請你的 Agent 把這個 repo 抓下來

打開你的 Agent，貼上這段話（記得改你想放的資料夾位置）：

> 幫我把 `https://github.com/shifu-tw/hello-github` 這個 GitHub repo 下載到我的 `~/Documents/` 裡，下載完打開這個資料夾。

Agent 會自己處理 `git clone`、選資料夾、確認下載成功。**你完全不用自己打指令。**

如果 Agent 問你「要放在哪裡？」、「需要建資料夾嗎？」之類的問題，跟它說 yes 或回答它就好。

> 💡 **完全沒有 Agent 的備案**：點這個頁面右上角綠色的 **`<> Code`** 按鈕 → **Download ZIP**，解壓縮即可。

---

## Step 2：請 Agent 帶你看一遍這個 repo

下載完後，跟 Agent 說：

> 我現在在 hello-github 這個資料夾裡，幫我看一下裡面有什麼，並用一段話告訴我這個專案在做什麼。

Agent 應該會：
- 列出三個檔案：`README.md`、`CLAUDE.md`、`hello.md`
- 摘要每個檔案的用途
- 因為它讀過 `CLAUDE.md`（這是專門寫給它看的），它會知道這是教學 demo，會用親切的語氣帶你

---

## Step 3：做你的第一次「修改」

跟 Agent 說：

> 幫我打開 hello.md，在「簽到區」下面加一行：「我是 OOO，今天 2026-XX-XX 完成了 GitHub 第一課」。然後存檔。

存檔之後，你已經完成了一次「修改檔案」。在傳統 Git 流程裡，下一步會是 commit、push，但我們今天不做這件事——**先學會「下載 + 編輯」就夠了**，下次再學「把改動傳回雲端」。

---

## Step 4（選做）：問 Agent 任何你不懂的事

這個 repo 是公開的、簡單的，是個很安全的問問題練習場。試著問：

> - 「`CLAUDE.md` 是什麼？跟 `README.md` 有什麼不一樣？」
> - 「為什麼我下載下來的資料夾裡有一個 `.git` 隱藏目錄？」
> - 「如果我之後想拿這個 repo 的最新版本，要怎麼做？」

把 Agent 當老師問就好，它會用你的程度回答你。

---

## 核心觀念：CLAUDE.md 是什麼

很多 GitHub 專案都會有一份 `CLAUDE.md`（或 `AGENTS.md`、`.cursorrules`）。它們扮演同一個角色：

> **給 AI Agent 讀的「使用說明書」——告訴它這個專案是什麼、要遵守什麼規則、不該動什麼東西。**

ShiFu 內部主要用 Claude Code，所以我們寫 `CLAUDE.md`。如果你之後看到別的 repo 有 `AGENTS.md` 或 `.cursorrules`，它們做的事是一樣的，只是給不同工具看。

**人類也可以讀 CLAUDE.md**——而且建議讀，因為它通常會把專案的規則、慣例、注意事項講得最清楚。

---

## 你已經學會的事

跟著做完上面四步，你已經會：

- ✅ 請 Agent 幫你下載 GitHub repo
- ✅ 請 Agent 介紹一個專案在做什麼
- ✅ 請 Agent 幫你修改檔案
- ✅ 知道 `CLAUDE.md` 是給 AI 看的說明書

恭喜，第一課畢業 🎉。下一課我們會學「把改動傳回 GitHub」（commit + push），但**那是下次的事**。

---

## 名詞小辭典

| 詞 | 是什麼 |
|----|--------|
| **repo** | 雲端上一個會記錄歷史的資料夾 |
| **clone** | 把 repo 整份下載到自己電腦 |
| **commit** | 「我改了什麼」的一張快照（下一課會教） |
| **push** | 把你電腦上的修改傳回雲端（下一課會教） |
| **CLAUDE.md** | 寫給 AI Agent 看的專案說明書 |
