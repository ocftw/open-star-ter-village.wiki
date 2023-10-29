# 網站架構

[開源星手村網站](https://openstartervillage.ocf.tw/)是由Decap CMS (Netlify CMS)編輯後經由nextjs生成。同時支援i18n，目前支援語系為zh-tw與en，預設語系為zh-tw。

網站由下面幾個頁面組成

- [首頁](https://openstartervillage.ocf.tw/)
- <del>[活動頁](https://openstartervillage.ocf.tw/campaign/)</del> （已併入資源頁）
- [卡片頁](https://openstartervillage.ocf.tw/cards/)
- [資源頁](https://openstartervillage.ocf.tw/resource/)
- [後台管理頁](https://openstartervillage.ocf.tw/admin/)

## 編輯頁面

目前頁面可以在後台管理頁對所有內容進行修改，如要增加頁面，目前仍還需要手動在`pages/`資料夾中新增對應的頁面名稱與使用`contentmapper`產出頁面。

> 如果無法登入後台管理，請洽專案管理員 claire@ocf.tw 或 @ben196888

### 介面基本介紹

1. 選擇編輯語言

![未命名設計](https://github.com/ocftw/open-star-ter-village/assets/147190855/301262de-03de-4151-a5b2-80b57e60fe7f)

2. 預覽選項

   - (1) 同步編輯其他語言 / 預覽網站畫面
   - (2) 開啟 / 關閉網站預覽畫面
   - (3) 開啟 / 關閉左右側同步滾動

![1 (1)](https://github.com/ocftw/open-star-ter-village/assets/147190855/bf800d3f-5b26-45ec-8344-d367b8412981)

3. 選擇儲存後的狀態（按下 Save 才會保留變更！）

![桌遊網站編輯教學](https://github.com/ocftw/open-star-ter-village/assets/147190855/c29be6a4-43a8-4691-b540-2be9793a61fe)

### 首頁 / 資源頁 / 卡片頁引導文字

1. 新增 / 更改首頁內容
   - (1) 新增首頁區塊
   - (2) 展開區塊內容
   - (3) 拖曳變更區塊順序
   - (4) 刪除區塊

![桌遊網站編輯教學 (1)](https://github.com/ocftw/open-star-ter-village/assets/147190855/65da83f9-1695-468e-afd9-b42e548785cc)

### 卡片頁卡片內容

#### 增加/修改卡片

1. 在Cards collection panel 下選擇要修改的卡片或是點選 New Card
   <img width="1840" alt="Screenshot 2023-07-15 at 21 36 22" src="https://github.com/ocftw/open-star-ter-village/assets/1487883/9c42de48-39fa-4dce-8e03-bc07db73472e">

2. 編輯標題與簡述(Title & Description)
3. 選擇卡片種類。專案卡選`專案`、人力卡選`人力`、事件卡選`事件`。
   <img width="1840" alt="Screenshot 2023-07-15 at 21 09 20" src="https://github.com/ocftw/open-star-ter-village/assets/1487883/ce9fc043-e06d-423f-a5a1-8090e8ddf4f9">
4. 增加卡片的標籤（可多選）。開放政府專案即加上`開放政府`、基礎專案卡即加上`基礎`、專案需求有公務員即加上`公務員`、專案需求有工程師即加上`工程師`，以此類推。
   <img width="1840" alt="Screenshot 2023-07-15 at 21 10 00" src="https://github.com/ocftw/open-star-ter-village/assets/1487883/bd155305-b9b7-4faf-b90c-e03b7f91e14a">
5. 編輯卡片內容。
   <img width="1840" alt="Screenshot 2023-07-15 at 21 19 18" src="https://github.com/ocftw/open-star-ter-village/assets/1487883/aaaf9fc1-09d2-45ee-89f7-2a6aa21c8eb3">

**注意：卡片內容中的參考連結，請用markdown中的list item條列！**

6. 點選左上角 Save 完成。確認完成後，將卡片切換到in review階段。
