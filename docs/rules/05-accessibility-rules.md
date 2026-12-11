# 05 無障礙規則

這份規定 kit、手冊、頁面編輯器（tceditor）和它發布的頁面要做到的無障礙程度。依據：W3C WCAG 2.2 AA。參考：數位發展部「網站無障礙規範」（以 WCAG 2.1 為基礎，A／AA／AAA 對應它的一級／二級／三級）。

規則編號 R-A-xx。「為什麼」欄裡的 x.x.x 都是 WCAG 2.2 的項目編號。

這份規則不是「符合」的宣告：本 repo 沒有送過正式檢測，也沒有自動的無障礙關卡（R-A-02）。

## 0. 目標與範圍

| 代號 | 範圍 | 目標 |
| --- | --- | --- |
| K | kit：`packages/tokens`、`heroui/styles/themes/tzuchi`、日後的 `packages/ui` | WCAG 2.2 AA |
| H | 手冊 `apps/docs` | WCAG 2.2 AA |
| P | 頁面編輯器發布給讀者的頁面（`tceditor/packages/blocks` 和發布頁的 layout） | WCAG 2.2 AA |
| E | 頁面編輯器的編輯介面（`tceditor/packages/core`、`tceditor/apps/showcase`） | WCAG 2.2 AA，分期做到：第 6 節的缺口補完前，新的修改不可以讓它更差 |

高於 AA 的要求（例如跟隨「減少動態效果」）是本 repo 自訂的，規則裡會寫明「高於 AA」。

| 編號 | 規則 | 為什麼 | 怎麼檢查 |
| --- | --- | --- | --- |
| R-A-01 | 〔目標〕K、H、P 以 WCAG 2.2 AA 為目標；E 也以 AA 為目標，第 6 節的已知缺口補完之前，修改 E 不可以新增違反 AA 的地方。規則、PR 和 commit 一律寫「WCAG 2.2 AA」，不寫「無障礙一級／二級」。 | kit 和讀者頁面是所有慈濟網站的基礎；目標寫明，大家檢查的才是同一件事。數位發展部規範的「一級／二級」和 `02-design-rules.md` 第 7 節的設計「第一級／第二級」同名，PR 的「屬於哪一級」會被看錯。 | 人工檢查，機器檢查尚未實作 |
| R-A-02 | 〔現行：Claude 從今天起必須遵守〕repo、手冊、PR 和 commit 不寫「符合 WCAG」「符合數位發展部規範」「取得無障礙標章」。要對外這樣說，由專案負責人決定，並經過正式的檢測。慈濟網站是否有適用那份規範的義務（例如接受政府委託或補助的網站），由專案負責人確認。 | 本 repo 沒有送檢過，也沒有自動的關卡，不能過度宣稱。 | 人工檢查 |

## 1. 視覺：對比、顏色、版面

| 編號 | 規則 | 為什麼 | 怎麼檢查 |
| --- | --- | --- | --- |
| R-A-10 | 〔部分：4.5:1 已是 R-D-14；已知的缺口見第 6 節〕文字和背景的對比至少 4.5:1。大字（24px 以上，或 18.66px 以上的粗體）WCAG 只要求 3:1，但本 repo 照 R-D-14 一律用 4.5:1。每個狀態下的文字都要算，包括 hover、focus、pressed；只有停用（disabled）的元件不算。placeholder 也算文字。 | 1.4.3。一條門檻比較好記；hover 的文字色是最常漏算的地方。 | Claude 照 R-D-14 的公式，淺色、深色各算一次，寫進 PR；機器檢查尚未實作 |
| R-A-11 | 〔目標〕非文字的對比：表單欄位的邊框、核取方塊和選項按鈕的框、開關和滑桿的軌道、焦點框、傳達意思的圖示，和相鄰的背景至少 3:1，淺色、深色都要。 | 1.4.11。看不出欄位的邊界或焦點框，低視力的讀者找不到要按哪裡。 | Claude 用 R-D-14 的公式算，寫進 PR；機器檢查尚未實作 |
| R-A-12 | 〔目標〕狀態和意思不可以只用顏色表示：錯誤、必填、選取、目前所在的頁面，都要另有文字、圖示、粗細或底線。夾在段落文字裡的連結要有底線，或和周圍文字的對比至少 3:1 並另有非顏色的提示。 | 1.4.1。色覺辨識障礙的讀者分不出只靠顏色的差別。 | 人工：灰階截圖看得出來；Storybook `@storybook/addon-a11y` 面板的 link-in-text-block 可以幫忙看 |
| R-A-13 | 〔目標〕放大與重排：瀏覽器縮放 200% 時文字不被切掉、不重疊；寬度 320 CSS px 時不需要水平捲動（資料表、拖放畫布這類需要二維版面的內容除外）。不鎖定直向或橫向。 | 1.4.4、1.4.10、1.3.4。低視力的讀者靠放大閱讀。 | 人工：瀏覽器縮放 200%、視窗 320px 寬各看一次（照 R-H-02 曾用的寬度量測，加上 320px）；機器檢查尚未實作 |
| R-A-14 | 〔目標〕文字間距：讀者把行高調到 1.5 倍、字距 0.12em、詞距 0.16em、段落間距 2 倍時，內容不被切掉。固定高度的容器不可以配 `white-space: nowrap` 把文字切掉。 | 1.4.12。有閱讀障礙的讀者會用工具調整間距。 | 人工：用瀏覽器注入這組 CSS 截圖看；機器檢查尚未實作 |
| R-A-15 | 〔目標〕滑鼠移上或取得焦點時才出現的內容（提示、下拉）：按 Esc 可以關閉、滑鼠可以移到它上面而不消失、不會自己計時消失。 | 1.4.13。放大的讀者要把滑鼠移過去才看得到。 | 人工：每個 Tooltip、Popover 的 story 檢查這三件事 |
| R-A-16 | 〔部分：HeroUI 一部分元件和手冊範本區域已處理〕自動播放、超過 5 秒的動態內容（例如輪播），要有暫停、停止或隱藏的控制。不可以有每秒閃爍超過 3 次的內容。另外是高於 AA 的要求：讀者設定「減少動態效果」時，關掉非必要的轉場和動畫（對應 2.3.3，AAA）；預設不自動播放（路線圖 R-011）。 | 2.2.2、2.3.1。前庭障礙和注意力障礙的讀者會受影響。 | 人工：在作業系統的「減少動態效果」下看一次；`git grep -n -e transition -e animation` 對照有沒有 `prefers-reduced-motion` |

## 2. 操作：鍵盤、焦點、指標

| 編號 | 規則 | 為什麼 | 怎麼檢查 |
| --- | --- | --- | --- |
| R-A-20 | 〔部分：R-C-14、R-C-15 已規定 kit；E 的缺口見第 6 節〕所有功能都能只用鍵盤完成（K、H、P、E 都一樣）。焦點不會被困住：Tab、Shift+Tab 或 Esc 一定能離開彈出層、富文字欄位和 iframe。單一字元的快捷鍵要可以關掉、重新設定，或只在取得焦點時有效。 | 2.1.1、2.1.2、2.1.4。用鍵盤、開關裝置或螢幕閱讀器的人不能用滑鼠。 | 人工：只用鍵盤走過一次（E 走「插入區塊 → 排序 → 編輯 → 刪除 → 發布」） |
| R-A-21 | 〔部分：慈濟主題和手冊有焦點框；已知的缺口見第 6 節〕焦點看得到；焦點框照 `DESIGN-LANGUAGE.md` 的 `--tc-focus-ring-width` 2px（焦點框的大小屬 2.4.13，AAA，是本 repo 自訂的），顏色對比照 R-A-11 算。焦點不被固定的頁首或頁尾整個蓋住；有固定頁首的頁面設 `scroll-padding-top`。對話框打開時焦點移進去，關閉後回到打開它的控制項；焦點順序和畫面的閱讀順序一致。 | 2.4.3、2.4.7、2.4.11。看不到焦點，就不知道按 Enter 會發生什麼事。 | 人工：淺色、深色各 Tab 一遍 |
| R-A-22 | 〔目標：E 的拖放今天只能用滑鼠，見第 6 節〕拖曳的動作要另有不用拖曳的做法（例如「上移／下移」按鈕、「插入到選取的位置」）。滑動或多指的手勢要另有按鈕。靠搖晃、傾斜裝置觸發的功能要另有按鈕，而且可以關掉。 | 2.5.7、2.5.1、2.5.4。手部不便的人做不到拖曳和手勢。 | 人工：不拖曳也能完成同一件事 |
| R-A-23 | 〔目標〕點擊目標至少 24×24 CSS px，或和相鄰的目標保持足夠的間距；建議觸控用 44px（2.5.5，AAA，非必要）。句子裡的連結和瀏覽器原生的控制項是例外。按下（down）時不執行動作，放開（up）時才執行，放開前移開可以取消。 | 2.5.8、2.5.2。手部不便和用手機的讀者容易按錯。 | 人工：用瀏覽器的開發者工具量；機器檢查尚未實作 |
| R-A-24 | 〔目標〕取得焦點和改變表單的值，都不可以自動換頁、開新視窗或送出；要按按鈕才送出。有時間限制的操作（例如登入逾時），要能延長、調整或關掉。 | 3.2.1、3.2.2、2.2.1。讀者用 Tab 或方向鍵瀏覽時，不能被意外帶走或趕時間。 | 人工 |
| R-A-25 | 〔部分：手冊用 Starlight 內建的 SkipLink〕有頁首導覽的頁面要有「跳到主要內容」連結和 `<main>` 地標。每頁都有說明內容的 `<title>`。導覽、說明或聯絡方式放在網站共用的 layout，每頁的位置和順序相同；同一個功能在每一頁用同一個名稱和圖示。P 的網站除了導覽，還要有另一種找到頁面的方式（搜尋、網站地圖或相關頁面的連結）。 | 2.4.1、2.4.2、2.4.5、3.2.3、3.2.4、3.2.6。讀者要能跳過重複的導覽，並在每頁同一個地方找到東西。 | 人工 |

## 3. 理解：名稱、語言、訊息

| 編號 | 規則 | 為什麼 | 怎麼檢查 |
| --- | --- | --- | --- |
| R-A-30 | 〔部分：R-C-16 已規定要有名稱；E 的缺口見第 6 節〕互動元素的名稱、角色和狀態都能被輔助科技讀到：切換鈕有 `aria-pressed`，展開的控制項有 `aria-expanded`，選取有 `aria-checked`／`aria-selected`，對話框有 `role="dialog"`（或原生 `<dialog>`）和名稱。看得到的文字要包含在名稱裡。 | 4.1.2、2.5.3。螢幕閱讀器只讀得到程式裡的名稱和狀態，讀不到 class。 | Storybook `addon-a11y` 面板（button-name、aria-* 規則）；人工用螢幕閱讀器聽一次 |
| R-A-31 | 〔部分：P 的圖片已做到〕圖片：有意思的圖片要有替代文字；裝飾圖用 `alt=""`；只有圖示的按鈕要有文字標籤；裝飾用的 SVG 設 `aria-hidden`。不用圖片呈現文字；文字圖要把文字完整寫進替代文字。日後新增影音區塊時：字幕是必填的欄位，有畫面才看得懂的內容要有口述影像或文字稿，直播要有字幕，不自動播放有聲音的內容。 | 1.1.1、1.4.5、1.2.1 到 1.2.5、1.4.2。看不到圖的讀者只能聽替代文字。 | P：tceditor spec 的 zod 驗證 `alt_required`〔現行〕；其他：`addon-a11y` 面板（image-alt、svg-img-alt） |
| R-A-32 | 〔部分：R-C-18 已規定介面文字用繁中；已知的缺口見第 6 節〕頁面的 `<html lang>` 用同一個值（用哪一個值，由專案負責人和工程決定）。內建的無障礙名稱（例如關閉、載入中、移除）也用繁體中文，不留英文預設值：react-aria 的元件在網站外層包 `I18nProvider` 指定繁中語系；HeroUI 寫死的 `aria-label` 不受它影響，要由使用的地方傳入 `aria-label`，或在 `heroui/` 做 `LOCAL CHANGE`（先問工程）。內文中的整段外文標上 `lang`。 | 3.1.1、3.1.2。標錯語言，螢幕閱讀器會用中文的語音念英文。 | 人工：`git grep -n 'aria-label="[A-Z]'` 找寫死的英文；`lang` 的機器檢查尚未實作 |
| R-A-33 | 〔部分：手冊範本區域已做到；E 的缺口見第 6 節〕動態出現的結果訊息（篩選的結果數、儲存或發布的結果、Toast、成功或錯誤的提示）用常駐的 `role="status"`（一般）或 `role="alert"`（緊急）宣告：容器先放好，只換裡面的文字，不在結果出來時才掛上容器。宣告的文字用繁中，不念出內部的 id。 | 4.1.3。看不到畫面的人不知道動作有沒有成功。 | 人工：用螢幕閱讀器操作一次，確認會念出結果 |
| R-A-34 | 〔目標〕表單：每個欄位有看得到的標籤，並用程式關聯（`<label for>` 或 `aria-labelledby`）。必填用文字或有文字替代的符號標示；格式和長度的限制寫在欄位說明，用 `aria-describedby` 關聯。收集讀者本人資料的欄位設 `autocomplete`（name、email、tel……）。 | 1.3.1、1.3.5、3.3.2。讀者要在送出前就知道要填什麼。 | `addon-a11y` 面板（label、autocomplete-valid）；人工 |
| R-A-35 | 〔目標：E 的缺口見第 6 節〕錯誤：用文字說明哪裡錯、怎麼修正（例如「必填，最多 40 字」，不寫「格式錯誤」）。出錯的欄位有 `aria-invalid="true"`，並用 `aria-describedby` 指向錯誤文字。 | 3.3.1、3.3.3。只有紅框，螢幕閱讀器和色覺障礙的讀者都不知道哪裡錯。 | 人工；每個表單元件有一個 invalid 的 story（R-C-36） |
| R-A-36 | 〔目標〕會造成財務、法律後果或覆寫資料的送出（捐款、報名、發布頁面），至少要有下面一種：送出前可以檢查並修改、可以撤銷，或要再確認一次。同一個流程裡已經填過的資料，自動帶入或可以選取。 | 3.3.4、3.3.7。誤按的代價很高。 | 人工 |
| R-A-37 | 〔目標：今天還沒有登入介面，要在做之前照這條〕登入不用需要抄寫文字或記憶的驗證；辨識物體的驗證碼在 AA 是允許的例外。密碼欄位允許貼上和密碼管理器（`autocomplete="username"`／`"current-password"`；一次性密碼用 `"one-time-code"`）。 | 3.3.8。有認知障礙的人做不到記憶或抄寫。 | 人工 |
| R-A-38 | 〔目標〕結構用正確的語意：標題用 h1 到 h6，並說明它下面的內容；清單用清單；表格有表頭。DOM 的順序就是閱讀順序，不用 CSS 的 `order` 或 `row-reverse` 改變有意思的順序。說明文字不只靠位置或形狀（不寫「點右邊的按鈕」）。另外是本 repo 的做法、不是 WCAG 的要求：一頁一個 h1、標題不跳級。 | 1.3.1、1.3.2、1.3.3、2.4.6。螢幕閱讀器的讀者靠結構瀏覽。 | `addon-a11y` 面板（heading-order、list）；P：tceditor 的 `plugin-heading-analyzer` 在編輯時提示（不是發布的關卡）；人工 |
| R-A-39 | 〔目標〕連結的文字本身（或加上它所在的句子、清單項目）就說得出會去哪裡；不只寫「點這裡」「更多」。同一頁有好幾個「閱讀更多」時，用 `aria-label` 或看不見的文字補上標題。 | 2.4.4。螢幕閱讀器的讀者常用連結清單瀏覽，只聽得到連結的文字。 | 人工；`addon-a11y` 面板（link-name） |

## 4. 檢查清單（每個 PR）

| 編號 | 規則 | 為什麼 | 怎麼檢查 |
| --- | --- | --- | --- |
| R-A-50 | 〔現行：Claude 從今天起必須遵守〕改到 K、H、P、E 的介面時，Claude 在 PR 的「檢查結果」寫：(1) 這次改到的文字和非文字的對比，淺色和深色的數字（R-A-10、R-A-11）；(2) 只用鍵盤走過一次，焦點看得到（R-A-20、R-A-21）；(3) 改到 K 或 tceditor 的區塊時，Storybook `addon-a11y` 面板有沒有新的違規；(4) 新增的名稱、狀態和訊息有沒有繁中的標籤（R-A-30、R-A-32、R-A-33）。照 R-S-50 直接改 `main` 時，寫在 commit 訊息的內文。第 6 節的已知缺口不擋其他 PR，但這次的修改不可以讓它更差。 | 今天沒有自動的無障礙關卡，這份清單就是唯一的關卡。 | 人工（PR 範本的「檢查結果」） |
| R-A-51 | 〔現行：Claude 從今天起必須遵守〕發現新的違規但這次不修時，Claude 在 PR 說明寫出位置（檔案和行號）和對應的 WCAG 項目，請共編者轉告負責的角色。Claude 不在第 6 節以外另外建清單；第 6 節只在專門處理無障礙的 PR 裡更新（修好一項就刪一項）。 | 問題要有人知道，但不在無關的 PR 裡順手修。 | 人工 |

## 5. 和其他規則的關係

- 對比的公式和寫法：R-D-14。
- 元件的狀態、鍵盤、標籤、繁中文字：R-C-14 到 R-C-18；完成條件：R-C-34、R-C-35。
- 手冊的頁首、範本對話框：R-H-02 到 R-H-04、R-H-17 到 R-H-19。
- 改到 `heroui/` 或 tceditor 的原始檔，照 `01-co-editing-sop.md` 第 4 節先問工程；改到 token 的值，要美編（設計）核可。

## 6. 已知缺口

2026-12-11 盤點時看到的缺口，依風險排列。修每一項都另外處理；改到 `heroui/`、tceditor 的，先問工程。行號是盤點當時的。

**高風險**

1. **非文字對比（R-A-11）**：輸入框的邊框 `--field-border` 是 `color.border.default` `#BDBDBD`，白底只有 1.88:1（`heroui/styles/themes/tzuchi/generate.mjs:71`；`packages/tokens/src/semantic/color.tokens.json:24`）；深色 3.20:1，合格。Slider 的軌道在淺色下也是 1.88:1（`heroui/styles/themes/tzuchi/gap-audit/README.md:199` 已記錄）。
2. **文字對比（R-A-10）**：
   - `color.text.muted` `#828282` 白底 3.84:1，在其他淺色表面 3.31 到 3.62；它經 `generate.mjs:50`、`:70` 變成 `--muted` 和 `--field-placeholder`（待決定 Q6）。
   - 白字在 `feedback.error` 上 4.32:1、在 `feedback.success` 上 4.37:1（`semantic/color.tokens.json:29-30`；`heroui/MAINTAINING.md:49-55` 已記錄）。
   - 連結 hover 時改用 `var(--focus)`（`heroui/styles/themes/tzuchi/components/link.css:43-49`），淺色 `#4F7BBE` 白底只有 4.28:1。
   - E：Puck 的 `grey-06` `#949494` 白底 3.03:1（`tceditor/packages/core/styles/color.css:77`），用在哪些文字還沒查。
3. **E 的鍵盤和拖曳（R-A-20、R-A-22）**：
   - 拖放只註冊了 PointerSensor（`tceditor/packages/core/lib/dnd/use-sensors.ts`）。
   - 元件抽屜的項目是沒有 `tabIndex` 的 `<div onMouseDown>`（`tceditor/packages/core/components/Drawer/index.tsx:46-52`），只用鍵盤無法插入區塊。
   - 插入和移動都只能拖放；ActionBar 沒有上移、下移（`tceditor/packages/core/components/DraggableComponent/index.tsx`）。
4. **E 的名稱、角色和對話框（R-A-30、R-A-21）**：Modal 沒有 `role="dialog"`、沒有 Esc、也沒有焦點管理（`tceditor/packages/core/components/Modal/index.tsx:27-37`）。切換鈕的狀態只放在 className，沒有 `aria-pressed`（`IconButton/IconButton.tsx`、`ActionBar/index.tsx:38-50`）。
5. **E 的狀態宣告（R-A-33）**：
   - 發布結果的 `role="status"` 在結果出來時才掛上（`tceditor/apps/showcase/lib/publish-check.tsx:119、140`），有些螢幕閱讀器可能不會念（推測，還沒實測）。
   - `DragDropContext/index.tsx:258-260` 沿用 `defaultPreset.plugins`，裡面的 Accessibility plugin 用 dnd-kit 預設的英文宣告，內容含 id（推測，還沒實測）。
   - demo 的發布沒有任何回饋（`tceditor/apps/demo/app/[...puckPath]/client.tsx:44-45`）。

**中風險**

6. **K 寫死的英文無障礙名稱（R-A-32）**：`heroui/react/src/components/close-button/close-button.tsx:31` 的 "Close"、`spinner/spinner.tsx:84` 的 "Loading"、`tag/tag.tsx:100` 的 "Remove tag"、`autocomplete/autocomplete.tsx:331` 的 "Clear selection"。
7. **E 的介面語言（R-A-32）**：介面字典全是英文（`tceditor/packages/core/lib/dictionary.ts`），showcase 沒有傳 `dictionary`。三處的 `lang` 不一致：手冊 `zh-TW`（`apps/docs/astro.config.mjs:99`）、showcase `zh-Hant`（`tceditor/apps/showcase/app/(editor)/layout.tsx:16`、`(public)/layout.tsx:10`）、demo `en`（`tceditor/apps/demo/app/layout.tsx:9`）。
8. **K 的 Alert 沒有 live region（R-A-33）**：`heroui/react/src/components/alert/alert.tsx:52` 只是一個 `div`。
9. **E 的表單錯誤（R-A-34、R-A-35）**：AutoField 沒有 `aria-invalid` 和 `aria-describedby`，也沒有標示必填和字數限制（`tceditor/packages/core/components/AutoField/FieldLabel.tsx:30-44`）。
10. **P 的頁面標題（R-A-25）**：demo 讀者頁的 `title` 是空字串（`tceditor/apps/demo/app/[...puckPath]/page.tsx:20-22`）。
11. **E 的發布（R-A-36）**：發布直接覆寫檔案，沒有確認也沒有歷史（`tceditor/apps/showcase/lib/activity-api.ts:120-130`）；有發布前的驗證，勉強算「檢查」這一種。
12. **H 的重排（R-A-13）**：凍結的 `<tc-navbar>` 手機版需要 406px（R-H-18 已列為已知問題）；手冊沒有量過 320px 寬。
13. **E 拿掉焦點框（R-A-21）**：`outline: none` 出現在 `RichTextEditor/styles.module.css:5`、`AutoField/styles.module.css:142`、`Drawer/styles.module.css:45`、`ExternalInput/styles.module.css:355`（都在 `tceditor/packages/core/components/`），有沒有替代的焦點樣式還沒查。
14. **K 的點擊目標（R-A-23）**：CloseButton 剛好 24px（`heroui/styles/components/close-button.css:5`）；慈濟主題的 SearchField 清除鈕只有 20px（`heroui/styles/themes/tzuchi/components/close-button.css:38-40`），只能靠 2.5.8 的間距例外，要實際量。
15. **K 的 Textarea 焦點（R-A-21、R-A-11）**：focus 是 3px 的淺色光暈，白底約 1.2:1，邊框的變化約 2.2:1（`heroui/styles/themes/tzuchi/gap-audit/textarea.md:55`）。

## 7. WCAG 2.2 A／AA 項目對照

| WCAG 2.2 項目 | 級 | 規則 |
| --- | --- | --- |
| 1.1.1 非文字內容 | A | R-A-31 |
| 1.2.1 到 1.2.3 預錄的音訊、視訊 | A | R-A-31（今天沒有影音區塊） |
| 1.2.4 直播字幕、1.2.5 口述影像 | AA | R-A-31（今天沒有影音區塊） |
| 1.3.1 資訊和關係 | A | R-A-34、R-A-38 |
| 1.3.2 有意義的順序、1.3.3 感官特徵 | A | R-A-38 |
| 1.3.4 方向 | AA | R-A-13 |
| 1.3.5 辨識輸入目的 | AA | R-A-34 |
| 1.4.1 色彩的使用 | A | R-A-12 |
| 1.4.2 音訊控制 | A | R-A-31 |
| 1.4.3 對比（最低） | AA | R-A-10、R-D-14 |
| 1.4.4 調整文字大小、1.4.10 重排 | AA | R-A-13 |
| 1.4.5 文字的影像 | AA | R-A-31 |
| 1.4.11 非文字的對比 | AA | R-A-11 |
| 1.4.12 文字間距 | AA | R-A-14 |
| 1.4.13 滑鼠移上或焦點時的內容 | AA | R-A-15 |
| 2.1.1 鍵盤、2.1.2 沒有鍵盤陷阱、2.1.4 字元快捷鍵 | A | R-A-20 |
| 2.2.1 可調整的時間限制 | A | R-A-24 |
| 2.2.2 暫停、停止、隱藏 | A | R-A-16 |
| 2.3.1 三次閃爍 | A | R-A-16 |
| 2.4.1 跳過區塊、2.4.2 頁面標題 | A | R-A-25 |
| 2.4.3 焦點順序 | A | R-A-21 |
| 2.4.4 連結目的（上下文） | A | R-A-39 |
| 2.4.5 多種方式 | AA | R-A-25 |
| 2.4.6 標題和標籤 | AA | R-A-38 |
| 2.4.7 焦點可見、2.4.11 焦點不被遮住（最低） | AA | R-A-21 |
| 2.5.1 指標手勢、2.5.4 動作觸發 | A | R-A-22 |
| 2.5.2 指標取消 | A | R-A-23 |
| 2.5.3 名稱包含標籤 | A | R-A-30 |
| 2.5.7 拖曳動作 | AA | R-A-22 |
| 2.5.8 目標大小（最低） | AA | R-A-23 |
| 3.1.1 頁面的語言 | A | R-A-32 |
| 3.1.2 部分內容的語言 | AA | R-A-32 |
| 3.2.1 取得焦點時、3.2.2 輸入時 | A | R-A-24 |
| 3.2.3 一致的導覽、3.2.4 一致的識別 | AA | R-A-25 |
| 3.2.6 一致的說明 | A | R-A-25 |
| 3.3.1 錯誤識別 | A | R-A-35 |
| 3.3.2 標籤或說明 | A | R-A-34 |
| 3.3.3 錯誤建議 | AA | R-A-35 |
| 3.3.4 防止錯誤（法律、財務、資料） | AA | R-A-36 |
| 3.3.7 重複輸入 | A | R-A-36 |
| 3.3.8 無障礙的驗證（最低） | AA | R-A-37 |
| 4.1.2 名稱、角色、值 | A | R-A-30 |
| 4.1.3 狀態訊息 | AA | R-A-33 |

4.1.1 剖析在 WCAG 2.2 已廢止，不列入。
