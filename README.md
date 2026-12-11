# PoyuChang — 張博喻的 Blog（GitHub Pages 靜態版）

這是可以直接部署到 GitHub Pages 的靜態網站，不用 Render、不用伺服器。

## 部署方法（你自己操作）

1. 在 GitHub 新建一個 repo，名稱取 **PoyuChang**（網址就會是 `https://james941022.github.io/PoyuChang/`）
2. 把這個資料夾裡的全部檔案上傳到 repo 的 `main` 分支根目錄（`index.html` 要在最外層，`assets/` 在旁邊）
3. 到 repo 的 Settings → Pages → Build and deployment → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/(root)`，按 Save
4. 等 1 分鐘左右，開啟 https://james941022.github.io/PoyuChang/

注意：不要把這些檔案推到原本 `zhang-bo-yu-de-blog` 那個 repo，那邊接著 Render，推上去會重新部署到 Render。

## 這個版本有什麼

- 標題是「張博喻的 Blog」，只有這句，沒有「開發專案 × 技術筆記」那句
- 動畫都留著（打字機、滑鼠、點擊煙火）
- 公告：「歡迎來到我的 Blog，這裡記錄著我開發的專案，目前只有一個，之後會再陸續增加！」
- 公告下面有留言信箱：james941022@gmail.com（文章留言區也改成寫信給我）
- 貢獻日曆、標籤卡、網站資訊卡都刪了
- 美化設置沒有字體大小了；介面語言是繁體中文 / English
- 頁尾沒有 FPS，只有時間
- 音樂 Love Is Blind 自動播放＋循環播放

## 音樂為什麼要點一下才會播

瀏覽器（特別是 iPhone Safari）不准有聲音的音樂在你還沒碰過頁面之前就自己播，
這是瀏覽器規定，不是網站壞掉。打開頁面後點一下任何地方（或左下角 ♪），音樂就會開始，
之後一直循環。手機上 ♪ 按下去就是邊展開邊播放。

## 之後要加新文章

靜態版沒有後端，不能在網站上直接寫文章存進去。加文章的方法：
編輯 `~/workspace/blog-render/client/src/static-data.ts`，加一篇文章，
重新執行 `bun run build`，再把 `client/dist/` 的檔案重新上傳到 GitHub。
或直接叫 Winter 幫你加。
