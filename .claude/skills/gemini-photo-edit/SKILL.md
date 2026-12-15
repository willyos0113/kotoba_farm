---
name: gemini-photo-edit
description: 用 Gemini（Nano Banana）加工 output/posts/ 的照片：去除路人、調整光線與色調。使用者要修圖、去路人、調亮、修色偏時使用。
---

# 照片加工（Gemini）

媒體放在 Google Drive（`My Drive/日本語学習/kotoba_farm_media/posts/<主題>/{photos,materials}/`），不在 repo 裡，也不依賴本機的 Drive 掛載。流程是：用 Drive MCP 把原圖拉到本機暫存區 → 加工 → 使用者確認後自己傳回 Drive。

- 本機暫存區：`tmp/photo-edit/<主題>/`（`tmp/` 已在 `.gitignore`）。下面流程裡的 `photos/`、`materials/` 在本機都指這裡的同名子資料夾，Drive 端的位置由 `output/posts/media.md` 查。
- **Drive 連接器對這些照片等於唯讀**：連接器只能改動它自己建立的檔案，使用者上傳的照片 `canEdit` 為 false，不能改名、搬移、覆蓋，所以加工結果要由使用者在 Drive 上傳。
- 找檔案時查詢要限定在 `kotoba_farm_media` 底下（`'1RXuaeA1I2r-Jz5upu_9WVq0wBkFHaM6K' in ancestors and …`），細節見 `AGENTS.md` 的 `output/posts/` 一節。

腳本：`scripts/gemini_edit.py`，用專案根目錄 `.venv/` 裡的 Python 執行。下面的 `<PY>` 依系統換成：

| 系統 | `<PY>` | 沒有 `.venv` 時先建立 |
| --- | --- | --- |
| macOS／Linux | `.venv/bin/python` | `python3 -m venv .venv && .venv/bin/python -m pip install -r scripts/requirements.txt` |
| Windows | `.venv\Scripts\python.exe` | `py -m venv .venv` 然後 `.venv\Scripts\python.exe -m pip install -r scripts\requirements.txt` |

Windows 的 `python` 指令可能只是 Microsoft Store 的捷徑（沒裝 Python 時會跳出商店），建立 venv 請用 `py`，或先裝好 Python。

適用範圍只有**去路人**和**調光**。改菜色、招牌／菜單上的字、人物的臉都不交給 AI。簡單的裁切、亮度調整用 Pillow 就好，不必送 AI。

## 流程

1. **把原圖拉到本機**：用 Drive MCP 的 `search_files` 找到檔案 ID（主題資料夾對應見 `output/posts/media.md`），`download_file_content` 取得 base64（不要用 `read_file_content`，它對圖片只回傳辨識出的文字，不是圖片），解碼存成 `tmp/photo-edit/<主題>/materials/NN名稱.副檔名`（檔名維持 Drive 上的原名）。
   - 圖片動輒數 MB，base64 會經過我的 context，可能過大或被截斷。如果 MCP 拉不下來，就請使用者從 Drive 網頁下載，放進 `tmp/photo-edit/<主題>/materials/`。
   - Drive 上的原圖不動，這份本機複本就是「原圖留著」。
2. **加工**，輸出到 `materials/`，檔名加英文後綴：`_nopeople`（去路人）、`_relit`（調光），兩者都做就 `_nopeople_relit`。例：`01ノッチ店内_nopeople.jpeg`
   ```
   <PY> scripts/gemini_edit.py <入力> <出力> --preset remove-people
   <PY> scripts/gemini_edit.py <入力> <出力> --preset relight
   <PY> scripts/gemini_edit.py <入力> <出力> "Remove only the man in the red jacket on the left"
   ```
   - 自由指示用英文，寫得越具體越好（哪個人、哪個位置）。可以跟 `--preset` 併用。
   - 輸出的副檔名要和原檔一致（`.jpg`／`.jpeg`），腳本會自動轉檔，不用 PNG。
   - 腳本不會覆蓋輸入；輸出已存在時要加 `--force`。
3. **請使用者並排檢查**原圖和結果（改到不該改的地方就重跑或放棄）。我只能先描述看到的差異，不能代替使用者判斷有沒有被改壞。
4. 使用者確認後，才複製到本機 `photos/NN名稱.副檔名`（沿用 posts-format 的命名，不含後綴），並請使用者把它和需要留存的 `materials/` 加工檔上傳到 Drive 對應主題資料夾。上傳完成前，本機 `tmp/` 不要清掉。
5. 在該主題 `plan.md` 的 `## 画像リスト` 備考寫：`materials/○○ を Gemini で編集（通行人除去／調光）。指示：…`。

## 注意

- **照片會上傳到外部服務**：`scripts/gemini_edit.py` 會把原圖送到 Google 的 Gemini API（`generativelanguage.googleapis.com`）。照片裡常有路人的臉，執行前要先讓使用者知道，也請使用者確認自己的 API 方案對上傳內容的資料使用條款。不想送出去的照片，改用 Pillow 做簡單處理，或手動修圖。
- `GEMINI_API_KEY` 要自己設在環境變數裡（到 Google AI Studio 申請；macOS／Linux 寫進 shell 設定檔，Windows 設使用者環境變數），不要把 key 寫進任何檔案或 commit。沒設的話腳本會讀不到 key 而失敗，請使用者先設好。
- 模型預設 `gemini-2.5-flash-image`，要換就設 `GEMINI_IMAGE_MODEL`。
- Gemini 輸出的解析度可能和原圖不同，用在 Discord／Instagram 前確認尺寸。
