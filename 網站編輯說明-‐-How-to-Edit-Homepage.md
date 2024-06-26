# 網站架構

[開源星手村網站](https://openstartervillage.ocf.tw/)使用 Decap CMS（前 Netlify CMS）進行編輯，並透過 Next.js 生成。該網站同時支援多語言（i18n），目前支援的語言有繁體中文（zh-tw）和英文（en），預設語言為繁體中文（zh-tw）。

## 主要頁面

網站包含以下主要頁面：

- [首頁](https://openstartervillage.ocf.tw/)
- [卡片頁](https://openstartervillage.ocf.tw/cards/)
- [資源頁](https://openstartervillage.ocf.tw/resource/)
- [後台管理頁](https://openstartervillage.ocf.tw/admin/)

## 編輯頁面

您可以在後台管理頁面對所有內容進行修改。若需要新增頁面，目前仍需要手動在 `pages/` 資料夾中新增對應的頁面名稱，然後使用 `contentmapper` 產生該頁面。

> 如果您無法登入後台管理，請聯絡專案管理員 Claire（claire@ocf.tw）或 Ben（[@ben196888](https://github.com/ben196888)）。

## 介面基本介紹

1. 選擇編輯語言

![編輯語言選項](https://github.com/ocftw/open-star-ter-village/assets/147190855/301262de-03de-4151-a5b2-80b57e60fe7f)

2. 預覽選項

   - (1) 同步編輯其他語言或預覽網站畫面
   - (2) 開啟或關閉網站預覽畫面
   - (3) 開啟或關閉左右側同步滾動

![預覽選項](https://github.com/ocftw/open-star-ter-village/assets/147190855/bf800d3f-5b26-45ec-8344-d367b8412981)

3. 選擇儲存後的狀態（按下 Save 才會保留變更！）

![儲存狀態選項](https://github.com/ocftw/open-star-ter-village/assets/147190855/c29be6a4-43a8-4691-b540-2be9793a61fe)

內容編輯審核發布流程

```mermaid
stateDiagram-v2
    [*] --> 新增
    新增 --> 草稿
    草稿 --> 正在審核
    草稿 --> 刪除未發布的變更
    正在審核 --> 草稿
    正在審核 --> 預備發布
    正在審核 --> 刪除未發布的變更
    預備發布 --> 正在審核
    預備發布 --> 發布
    預備發布 --> 刪除未發布的變更
    發布 --> [*]
```

## 首頁、資源頁和卡片頁（卡片區塊和引導文字）

1. 新增或更改首頁內容：

   - (1) 新增首頁區塊
   - (2) 展開區塊內容
   - (3) 拖曳以變更區塊順序
   - (4) 刪除區塊

![新增或更改首頁內容](https://github.com/ocftw/open-star-ter-village/assets/147190855/65da83f9-1695-468e-afd9-b42e548785cc)

### 區塊類型

區塊分為標題類和內容類兩大類。每頁只能包含一個標題類區塊，但可以包含多個內容類區塊。不同區塊的組合方式能呈現不同的內容。

#### 標題類

- Hero Image 標題（`layout - banner`）

![Hero Image 標題](https://github.com/ocftw/open-star-ter-village/assets/1487883/20297605-44db-4d0c-b877-69e0c03b3d44)

- Headline 標題（`layout - headline`）

![Headline 標題](https://github.com/ocftw/open-star-ter-village/assets/1487883/2e7ac04d-1184-41af-8304-487950c882a1)

#### 內容類

- 圖文區塊（

`layout - image & text`）

![圖文區塊](https://github.com/ocftw/open-star-ter-village/assets/1487883/83e3c289-062b-4507-8c16-2eb833c09d0e)

- 單欄式區塊（`layout - section` + `1 column`）

![單欄式區塊](https://github.com/ocftw/open-star-ter-village/assets/1487883/ab1d8dda-3132-48c9-a4fc-28697b705442)

- 雙欄式區塊（`layout - section` + `2 columns`）

![雙欄式區塊](https://github.com/ocftw/open-star-ter-village/assets/1487883/159f49da-0ec8-43d3-8b4f-a9869a481a9b)

- 三欄式區塊（`layout - section` + `3 columns`）

![三欄式區塊](https://github.com/ocftw/open-star-ter-village/assets/1487883/924ba83f-a784-42b0-b7bf-91792c6bdaa2)

- 卡片區塊（`layout - cards`）

卡片區塊可以透過選擇卡片類型（`Card Type`）和卡片標籤（`Card Tags`）來顯示相關的卡片。

![卡片區塊](https://github.com/ocftw/open-star-ter-village/assets/1487883/efb277be-9a8c-460f-a8db-181d229c5c4c)

## 卡片頁卡片內容

### 增加或修改卡片
1. 在 Cards collection panel 下選擇要修改的卡片或點選 "New Card"

 <img width="1552" alt="截圖 2024-06-26 下午12 05 18" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/7c09d136-a080-4eb7-8d4d-47b240ac4de1">

2. 編輯標題和簡述（Title & Description）

<img width="1552" alt="截圖 2024-06-26 下午12 46 11" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/67a2665e-2f7e-43e8-a51c-7683c727ad09">

3. 選擇卡片種類。專案卡選擇 "專案"、人力卡選擇 "人力"、事件卡選擇 "事件"

<img width="1552" alt="截圖 2024-06-26 下午12 26 27" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/a997f321-62a5-487f-9e58-6910f0f39691">

4. 增加卡片的標籤（可多選）。開放政府專案可加上 "開放政府"、基礎專案卡可加上 "基礎"、專案需求有公務員可加上 "公務員"、專案需求有工程師可加上 "工程師"，以此類推。

<img width="1552" alt="截圖 2024-06-26 下午12 29 11" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/8f8cb30c-8603-40f7-8c6e-1b4e40b2f6a9">

5. 編輯卡片內容。

<img width="1552" alt="截圖 2024-06-26 下午12 31 44" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/0225cd13-1c11-4ad4-8476-f60486f4a13f">

**注意：卡片內容中的參考連結請使用 Markdown 中的 list item 進行條列！**

6. 點選左上角的 "Save" 完成。確認完成後，將卡片切換到 "in review" 階段。

<img width="1552" alt="截圖 2024-06-26 下午12 41 58" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/9c380a9a-28b5-4e4e-b3f2-b913d42fd84d">
<img width="1552" alt="截圖 2024-06-26 下午12 42 25" src="https://github.com/ocftw/open-star-ter-village/assets/147190855/8b1b19a8-45e1-47c2-8732-8cb00982818a">

