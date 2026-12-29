# 全班作文批改助教

阿集電腦教室製作。拍下全班的手寫作文，或貼上文字稿，自動辨識、分到每位學生，並產生評語、成績表與 Word 檔，也能連同紅筆批改印在稿紙上。支援國語作文、英文作文，以及圖文並茂的國語學習單。

**開始使用：<https://linyuchi58.github.io/essay/>**

- 兩種批改方式：貼上自己的 [Gemini 金鑰](https://aistudio.google.com/apikey) 自動完成，或搭配 Gemini、ChatGPT 網頁版複製貼上，不用金鑰。
- 金鑰、照片與評語都存在老師自己的瀏覽器。
- 作文內容會送到您選用的 AI 服務。請先遮住照片上的學生姓名。
- AI 的辨識與評語可能有誤，請老師核對後再發給學生。

請不要把學生作文、名單或評語上傳到這個 repository。

## 第三方資料

批改閱讀心得、筆記和心智圖時，可以放入課文或書頁當對照資料。AI 先整理出重點清單，老師看過後，再依清單比對每位學生寫到和寫錯的內容。直接開啟閱讀作業設定：https://linyuchi58.github.io/essay/?m=read

讀不出來的照片和不完整的作品可以隨時移除，移除後不會影響批改、成績表和教學素材，需要時也能放回。

批改完成後，可以直接產生講評投影片（可全螢幕播放或下載 PowerPoint）、每位學生的錯字練習單、班級作品集、佳句展示卡，以及列出每位學生特色的優點海報（可以拼貼列印，也可以在大螢幕展示）。這些都在瀏覽器裡完成，不會送出資料。另外可以整理佳句和提示詞，由老師自行上傳到 Gemini Notebook（原 NotebookLM）製作班級觀摩影片。

注音讀音資料 `zhuyin-data2.js` 由[新酷音 libchewing-data](https://github.com/chewing/libchewing-data)（LGPL-2.1-or-later）、[小麥注音](https://github.com/openvanilla/McBopomofo)（MIT）、[ButTaiwan/bpmfvs](https://github.com/ButTaiwan/bpmfvs)（Apache-2.0、MIT）整理而成，並用 [g2pM](https://github.com/kakaobrain/g2pM) 句庫（Apache-2.0）訓練破音字判斷。授權全文見 `COPYING-LGPL-2.1.txt` 和 `THIRD-PARTY-LICENSES.txt`。`zhuyin-data.js` 供舊版備份檔使用。

## 專案和存放資料夾

- 每份作業是一個獨立的專案。在「全部專案」放入檔案或按「新增專案」就會建立，可以重新命名、刪除，也可以在不同分頁同時處理不同專案。
- 專案存在瀏覽器裡。用電腦版 Chrome 或 Edge 時，可以替每個專案指定存放資料夾：成果直接存進「成果」，進度和照片也會備份一份。
- 換電腦時，在「全部專案」按「從資料夾開啟專案」，選那個資料夾就能接著做。資料夾裡有學生的照片和姓名，請妥善保管。
- 網址結尾 `#home` 是全部專案，`#new` 是新專案。

## 整批處理和自動化

網頁版模式的分組表格可以整批匯出和匯入，也適合交給 AI 瀏覽器代理操作：

- 「下載全部組別提示詞（JSON）」下載 `prompts.json`，內容是陣列，每組有 `groupNo`、`batch`、`kind`（`ocr` 謄錄、`join` 核對前後頁、`head` 補讀抬頭、`grade` 批改、`src` 對照資料）、`photoCount` 或 `studentCount`、`prompt`、`filenames`。
- 「下載全部圖片（ZIP）」下載 `images.zip`，檔名和 `filenames` 相同，例如 `G1_P1_R_rp3alw.jpg`。
- 「匯入回答檔（JSON）」（`#wimp`）一次可以選多個 `.json` 或 `.txt`。單一檔案可以是一組回答、陣列 `[回答, 回答]`，或 `{"1": 回答, "2": 回答}`。
- 也可以把回答填進 `.wreply` 文字框，離開文字框或按同一組的「讀取回答」就會送出。
- 謄錄全部收齊後，會產生批改的組別。如果勾選「自動用 AI 核對前後頁的銜接」，而且有些頁沒寫姓名，會先出現一組 `join`（只有文字），收回後才進到批改。每進到下一個階段，都需要再下載一次提示詞。
- 有些作品沒讀到姓名、座號或題目時，「核對分組」會出現「補讀…」按鈕（選做），按下後才會有 `head` 組別，要附圖片，回答格式是 `heads`。
- 批改完成後，「一鍵打包下載全部成果（ZIP）」會把評語、成績表和各種教材一次存檔。
