# 嗨 👋（GitHub 第一課）

這是 ShiFu 同事的 GitHub 入門練習 repo。目標：**讓你第一次成功把一個 GitHub repo 下載到自己電腦上、打開來看內容**。

---

## 你會學到什麼

1. 什麼是 GitHub repo（簡單來說：一個放在雲端、可以被多人協作的資料夾）
2. 三種下載 repo 的方法（選一種你最順手的）
3. 下載後怎麼打開來看內容

---

## 方法 1：直接下載 ZIP（最簡單，0 安裝）

適合：完全新手、只想看內容、不打算更新

1. 打開這個頁面：<https://github.com/shifu-tw/hi>
2. 點右上角綠色的 **`<> Code`** 按鈕
3. 點最下面的 **Download ZIP**
4. 解壓縮 → 用 Finder 或編輯器打開

> 缺點：之後 repo 有更新，你要再下載一次新的 ZIP。

---

## 方法 2：GitHub Desktop（推薦給多數人）

適合：想方便地同步最新內容、不想用命令列

1. 下載 GitHub Desktop：<https://desktop.github.com/>
2. 安裝、用你的 GitHub 帳號登入
3. 在這個 repo 頁面點 **`<> Code`** → **Open with GitHub Desktop**
4. 選一個資料夾位置（建議 `~/Documents/GitHub/`）→ Clone
5. 之後 repo 有更新，按 **Fetch origin** → **Pull origin** 就會同步最新內容

---

## 方法 3：命令列 `git clone`（給工程師）

適合：已經會用 terminal、想最快

```bash
# 切到你想放 repo 的目錄
cd ~/Documents

# clone 下來
git clone https://github.com/shifu-tw/hi.git

# 進去看看
cd hi
ls -la
```

之後想更新：

```bash
cd ~/Documents/hi
git pull
```

---

## 下載完，下一步做什麼？

1. 用 **VS Code**、**Cursor** 或任何編輯器打開 `hi/` 資料夾
2. 點開 `README.md`（就是你現在看的這份）和 `hello.md`
3. 試著改一個字、存檔，看看有什麼變化
4. 完成！你已經學會 GitHub 的第一步 🎉

---

## 練習任務

- [ ] 用上面三種方法之一，把這個 repo 下載到你的電腦
- [ ] 打開 `hello.md`，看看裡面寫了什麼
- [ ] （加分）打開 `CLAUDE.md`，那是寫給 AI agent 看的專案說明

---

## 名詞小辭典

| 詞 | 是什麼 |
|----|--------|
| **repo** | repository 的簡稱，雲端上的一個專案資料夾 |
| **clone** | 把雲端 repo 整份複製到你的電腦 |
| **commit** | 記錄一次「我改了什麼」的快照 |
| **push** | 把你電腦上的修改上傳到雲端 |
| **pull** | 把雲端最新的修改同步下來到你的電腦 |
| **branch** | 分支，可以同時有多條不同版本的開發線 |

> 第一次只要會 **clone** 和 **pull** 就夠了，其他之後再學。
