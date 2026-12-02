# 單字本

收錄學過的英文單字，用三種方式出題：中 → 英、英 → 中（四選一）、聽寫。點一下單字就會念出來。

- 網頁：開啟 GitHub Pages 之後是 `https://<帳號>.github.io/<repo>/`
- 資料：單字存在這個 repo 的 `words.json`，一行一個字，每次存檔是一個 commit
- iPhone：用 Safari 打開網頁 →「分享」→「加入主畫面」

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 整個 app（畫面、出題、發音、和 GitHub 同步） |
| `words.json` | 單字資料，由 app 自動更新 |
| `manifest.webmanifest`、`icon-*.png` | 加入主畫面時的名稱和圖示 |

## 同步設定

app 透過 GitHub API 寫入 `words.json`，所以每台裝置要在「同步」頁貼一次 fine-grained token：

1. 到 <https://github.com/settings/personal-access-tokens/new>
2. Repository access：Only select repositories → 只選這個 repo
3. Repository permissions → Contents：Read and write（其他都不用開）

token 只存在該裝置的瀏覽器，**不會**也不該 commit 進 repo。
