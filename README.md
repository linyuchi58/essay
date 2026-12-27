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
