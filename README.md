# Laura 個人作品集網站：上線與維護手冊

> 這份手冊會顯示在 GitHub repo 的首頁，隨時打開都看得到。
> 版本：2026-12-23（中英雙語版）

---

## 先看這裡：三句話搞懂這個網站

1. **網站上所有的文字、照片、影片，都只在一個檔案裡改：`_data/content.yml`。** 中文和英文寫在同一個檔案裡，上下並排。
2. **照片放進 `images` 資料夾，影片放進 `videos` 資料夾。**
3. **改完按「Commit changes」存檔，1～3 分鐘後網站會自動更新。** 不用安裝任何軟體，全部在 GitHub 網頁上完成。

---

## 一、資料夾裡有什麼

| 檔案／資料夾 | 用途 | 你需要動它嗎？ |
|---|---|---|
| `_data/content.yml` | **網站的全部內容**（文字、照片檔名、影片、顯示或隱藏） | ✅ 常常改 |
| `images/` | 照片 | ✅ 換照片時 |
| `videos/` | 影片 | ✅ 換影片時 |
| `README.md` | 這份手冊 | 不用 |
| `index.html`、`en/index.html` | 中文頁、英文頁的入口（只有幾行設定） | ❌ 不用動 |
| `_layouts/home.html` | 網站版型（排版骨架，中英文共用） | ❌ 不用動 |
| `assets/style.css` | 顏色、字體、動畫 | ❌ 不用動 |
| `_includes/` | 版型用的小工具 | ❌ 不用動 |
| `_config.yml` | 網站基本設定 | ❌ 不用動 |

想改顏色、版面或加新的區塊，請找 Claude 幫忙，不要直接改 ❌ 的檔案。

---

## 二、第一次上線（只做一次，約 15 分鐘）

### 步驟 1：建立 repo
1. 登入 [github.com](https://github.com)。
2. 右上角「＋」→「New repository」。
3. **Repository name** 填 `laura-hr`（這會變成網址的一部分）。
4. 選 **Public**（免費帳號架網站需要公開）。
5. 其他選項都**不要勾**，按「Create repository」。

### 步驟 2：上傳檔案
1. 先把收到的 `site.zip` 在電腦上解壓縮。
2. 在剛建好的 repo 頁面，點「**uploading an existing file**」這個連結。
3. 打開解壓縮後的 `site` 資料夾，**全選裡面所有的檔案和資料夾**（不是拖 `site` 這個資料夾本身），一起拖進網頁的上傳框。
   - 要確認有拖到：`_data`、`_includes`、`assets`、`images`、`videos` 五個資料夾，以及 `index.html`、`_config.yml`、`README.md`。
   - 建議用 Chrome 或 Edge，才能直接拖資料夾。
4. 拉到最下面，按綠色的「**Commit changes**」。

### 步驟 3：開啟網站
1. 進 repo 上方的「**Settings**」→ 左邊選單的「**Pages**」。
2. **Source** 選「Deploy from a branch」。
3. **Branch** 選 `main`，旁邊選 `/ (root)`，按「**Save**」。
4. 等 1～3 分鐘，重新整理這一頁，上方會出現網址：
   `https://你的帳號.github.io/laura-hr/`
5. 打開網址，看到網站就完成了 🎉

---

## 三、日常更新：每個區塊怎麼改

### 共通步驟：怎麼編輯 content.yml
1. 打開 repo，點 `_data` 資料夾 → `content.yml`。
2. 點右上角的**鉛筆圖示**（Edit this file）。
3. 修改文字。
4. 按右上角綠色的「**Commit changes**」→ 再按一次「**Commit changes**」。
5. 1～3 分鐘後打開網站，按 `Ctrl + F5` 重新整理。

### 中英文怎麼改
有兩種語言的地方，都會有 `zh:`（中文）和 `en:`（英文）兩份：
```yaml
    title: {zh: 門市銷售培訓與認證, en: Retail Sales Training & Certification}
```
或寫成上下兩行：
```yaml
    sub:
      zh: 涵蓋近 100 間門市｜新人訓練推薦度提升 9～14 個百分點
      en: Nearly 100 stores | New-hire training recommendation up 9–14 percentage points
```
- 中文頁是網站首頁；英文頁是網址後面加 `/en/`。上方的「🌐 語言」選單可以切換。
- 改中文時記得順手改英文，兩邊才會一致。
- 寫在 `{ }` 裡的文字如果有**半形逗號 ,**，要用雙引號把那段包起來，例如 `en: "TOEIC 940, GEPT Elementary"`。

### 網站區塊 ↔ content.yml 對照表

| 網站上看到的 | content.yml 裡的位置 | 照片 |
|---|---|---|
| 上方選單、按鈕上的小字 | `ui:` | — |
| 分享到 LINE／FB 的預覽圖 | `site: share_image:` | `og.jpg` |
| ① 開場動畫（角色捧筆電） | `opening:` | `hero-avatar.jpg` |
| ① 開場動畫關閉時的風景封面 | `cover_photo:` | `landscape.jpg` |
| ② 大標題、自我介紹 | `intro:` | `portrait.jpg` |
| ② 適合職位（標題下方小標籤） | `intro: roles:` | — |
| ③ 5 個精選專案 | `projects:` | 見下方照片清單 |
| ④ 工作之外（深色區塊：剪輯時間軸＋知識庫） | `beyond_section:`、`beyond:`、`beyond_projects:` | `podcast.jpg`、`travel-1.jpg`、`kb-demo*.jpg` |
| ⑤ 經歷、學歷、工具 | `experience:`、`education:`、`tools:` | — |
| ⑥ 聯絡 | `contact:` | — |

### 1. 開場動畫（角色捧筆電 → 往下滑鑽進螢幕）
- 目前已開啟（`show: true`），角色圖是 `hero-avatar.jpg`。改成 `show: false` 會改顯示風景封面照。
- 換新的角色圖時：
  1. 圖片命名為 `hero-avatar.jpg`，上傳到 `images` 資料夾。
  2. 把圖傳給 Claude，請它量「筆電螢幕在圖裡的位置」，把結果填進 `screen_x`、`screen_y`、`screen_w`、`screen_h`。
  3. 新圖的底色和舊圖不同時，請 Claude 改 `assets/style.css` 裡的 `--opbg`，畫面才不會出現色塊邊框。
- 滑到底時螢幕沒有蓋滿整個畫面，就把 `zoom` 調大（例如 6 → 8）。
- 筆電螢幕上顯示的字在 `screen_text`。
- 角色圖的生成提示詞（貼到 ChatGPT，並附上一張你的正面照）：
```
Turn the person in this photo into a 3D animated character in a soft Pixar-like style.
Front view, upper body, centered, looking at the camera with a calm friendly expression.
They are holding an open pastel pink laptop with both hands at chest height,
the laptop screen facing the viewer and fully visible, screen area plain light gray.
Plain warm off-white background (#f8f6f1), soft studio lighting, high detail, 4:3 landscape, 2400px wide.
```
  重點：筆電螢幕要**正對鏡頭、完整可見、純色**，網站才能把字疊上去。

### 2. 自我介紹（逐字亮起）
- `intro: text:` 的文字會隨著往下滑，一個字一個字亮起來。建議中文 80～150 字。
- 用 `**兩個星號**` 包起來的字會變成斜體強調字。
- 想在句子中間插小圖示：把去背 PNG 上傳到 `images/icons/`（例如 `laptop.png`），在文字裡寫 `[[laptop]]`。

### 3. 精選專案
- 每張卡片只露出：大圖（`photo`）、大標題（`title`）、小字（`sub`）。
- 點開才看到：3 個亮點（`points`）、塔羅牌照片（`gallery`）、影片（`video`，只有專案 3 有）。
- 每張卡片展開後最下面那句「歡迎來信聊聊」在 `projects_section: more_text:`。
- `badge:`＝點開後的大字標語，用「｜」分成大字和小字（例如 `100%｜線上新人訓練學員推薦`）。不需要就寫 `""`。
- `quotes:`＝點開後的回饋引言卡片，每則有 `text`（引言）和 `who`（署名）。只放去識別過的句子，不寫姓名、梯次、人數。
- `gallery: []`＝這張卡片不放塔羅牌照片。

### 3-1. 工作之外（深色區塊）
- `beyond:` 是剪輯時間軸，每一站是「大標＋說明」，影片放在正下方。`video`＝影片檔、`image`＝影片封面（16:9）；兩個都寫 `""` 就只顯示文字（例如講師宣傳片）。
- 想加第 4 支影片：複製一整站（從 `- title:` 到 `video:`），貼在最後再改內容，影片放進 `videos` 資料夾。
- `beyond_section: tools:` 是「使用工具」標籤。
- `beyond_projects:` 是下方的作品卡片（目前是個人知識庫 demo），寫法和精選專案一樣。

### 4. 換照片
1. 準備照片，**用英文小寫和連字號命名**，例如 `training-1.jpg`（不要用中文檔名、不要有空格）。
2. 進 repo 的 `images` 資料夾 →「**Add file**」→「**Upload files**」→ 拖進照片 →「**Commit changes**」。
3. 檔名和 content.yml 裡寫的一樣，網站就會自動換上；**同名上傳會直接覆蓋舊照片**。
4. 照片建議寬度 1600px 以內、每張 500KB 以內，網站開起來比較快。
5. 照片還沒上傳的地方，卡片會顯示墨綠色封面和編號、塔羅牌會顯示牌面圖案，不會破圖。照片一上傳就會自動蓋上去。
6. 試用期的關鍵架構圖（`probation.jpg`）、個人知識庫的畫面（`kb-demo*.jpg`）是 Claude 畫的，不含任何內部資料。
7. 有其他人或公司資訊的照片，先傳給 Claude 用可愛貼紙遮住再上傳（原檔不要進 repo）。

| 用途 | 比例 | 建議尺寸 |
|---|---|---|
| 專案卡片大圖（`photo`） | 橫式 4:3 | 1600 × 1200 |
| 塔羅牌照片（`gallery`） | 直式 2:3 | 800 × 1200 |
| 大頭照 | 直式 4:5 | 800 × 1000 |
| 風景封面 | 橫式 | 寬 2000 |
| 開場角色圖 | 橫式 4:3 | 1448 × 1086 以上 |
| 工作之外影片封面 | 橫式 16:9 | 1280 × 720 |

### 5. 換影片
- 專案 3 的影片：`video: videos/video1.mp4`，封面 `video_poster`。
- 工作之外的影片：`videos/podcast.mp4`、`videos/travel-1.mp4`。
- GitHub 網頁上傳單檔上限 25MB。影片太大先傳給 Claude 壓縮（轉成 H.264 MP4，Windows 的 Chrome 才播得出來）。
- 影片超過 100MB，或想放 YouTube：把影片 ID 貼在 `youtube: ""` 的引號裡，網站就改播 YouTube。

### 6. 新增、刪除、隱藏、調整順序
- **新增**：複製一整筆（從 `- show: true` 到下一個 `- show:` 之前），貼在想要的位置再改內容。
- **刪除**：把那一整筆刪掉。
- **隱藏**：`show: true` 改成 `show: false`，之後想放回來再改成 `true`。
- **調整順序**：整筆剪下、貼到新位置。專案編號 01、02… 會自動重排。

### 7. 標示「待補」
寫成【待補…】【請確認…】【待確認…】【可補…】【取自…】的文字會變紅字。上線前記得全部補完或刪掉。

### 8. 換聯絡信箱
改 `site: email:`。網站上所有「contact me」按鈕都會寄到這個信箱，畫面上不會顯示信箱文字。

---

### 9. 字體
- 內文和標題用思源宋體。網站自帶一份只含目前用到的字的字型檔（`assets/fonts/laura-serif.woff2`），手機也看得到。
- 之後新增的文字如果有新的字，會自動改用 Google 字型顯示，不會缺字；想讓新字也用自帶字型，請 Claude 重新產生這個檔案。
- 標題預留了「02流線形」，把字體檔交給 Claude 就能換上。

---

## 四、content.yml 的三條格式規則

| 規則 | ✅ 正確 | ❌ 錯誤 |
|---|---|---|
| 冒號後面要空一格 | `title: 教育訓練` | `title:教育訓練` |
| 縮排用空格，不要動 | 和上下同一層對齊 | 多一格或少一格 |
| 清單用「減號＋空格」開頭 | `- 主導營業端訓練` | `-主導營業端訓練` |

**特殊情況：** 如果文字是用 `[`、`{`、`*`、`#`、`@`、`%`、`!`、`&` 這些符號**開頭**，或文字中間有「英文冒號＋空格」（例如 `Note: xxx`），請用英文雙引號把整段包起來：
```yaml
text: "Note: 這段文字有英文冒號"
```
中文的全形冒號「：」不受影響，可以照常使用。

---

## 五、出問題怎麼辦

### 存檔後網站沒有更新
1. 等 3 分鐘，按 `Ctrl + F5` 強制重新整理。
2. 進 repo 上方的「**Actions**」分頁看最新一筆：
   - 🟡 黃點：還在處理，再等一下
   - ✅ 綠勾：成功，重新整理網站就好
   - ❌ 紅叉：content.yml 格式有錯，看下一段

### 出現紅叉（格式錯誤）
1. 點進紅叉那一筆，錯誤訊息通常會寫出**第幾行**（line）。
2. 回到 content.yml 看那一行附近：是不是冒號後沒空格、縮排跑掉、少了減號？
3. 改好再存檔一次。修好之前，網站會維持上一個正常的版本，不會壞掉。

### 改壞了，想回到之前的版本
1. 打開 `content.yml`，按右上角的「**History**」（時鐘圖示）。
2. 找到改壞之前的那一筆，點進去，複製當時的完整內容。
3. 回到 content.yml 編輯，全選貼上，存檔。

---

## 六、上傳前的隱私檢查清單

repo 和網站都是**公開**的，每次上傳前看一下：

- [ ] 沒有公司內部的課程名稱、期數、會議名稱、系統名稱
- [ ] 沒有合作學校名稱、學員或同事的姓名
- [ ] 沒有薪資、預算、人事成本、內部報表的原始數字
- [ ] 照片和影片裡沒有學員的臉、學校 Logo、公司招牌或制服 Logo
- [ ] 沒有中文姓名、電話、住址
- [ ] 原始素材（Word 檔、年度計畫簡報）**絕對不要上傳到這個 repo**，留在自己的電腦或私人雲端
- [ ] 個人知識庫只放示意畫面，**不要放真實網址、名稱或截圖**

---

## 七、更新紀錄

| 日期 | 內容 |
|---|---|
| 2026-12-21 | 第一版：網站改成「content.yml＋版型」結構，可以不改程式碼更新內容 |
| 2026-12-22 | 新增塔羅牌照片展開（gallery）；紅字只標待補類提醒；修正手機版大頭照太小 |
| 2026-12-24 | v3：大標改「培訓規劃 × 招募任用 × 專案執行」、弱化數據分析；內文改思源宋體（標題預留流線形）；開場動畫啟用；新增「工作之外」剪輯時間軸，個人知識庫移入；學員回饋＋100% 推薦、店長回饋；適合職位；照片換成貼紙遮蔽版；試用期改放關鍵架構圖；分享預覽圖、favicon；拿掉照會示意圖與重複編號 |
| 2026-12-23 | 改版：中英雙語＋語言選單；精簡成 5 個區塊（開場動畫、自我介紹、6 個精選專案、經歷與學歷、聯絡）；專案卡片只露出照片和標題，點開看亮點；個人知識庫改成示意畫面 |
