## Tables  
已上線功能目前使用到兩張資料表，分別是:  
1. Users - user 相關資料  
2. Records - 打卡記錄相關資料  
>  Status - 打卡狀態(現階段只直接放後端公司設定檔案中，未放入資料庫) 

### Users 欄位說明  
| DB  | 欄位       | 內容                  | 資料型別     |
| --- | ---------- | --------------------- | ------------ |
| PK  | id         | id                    | String(UUID) |
|     | account    | 帳號                  | String       |
|     | password   | 密碼                  | String       |
|     | name       | 使用者真實姓名        | String       |
|     | email      | email                 | String       |
|     | errorTimes | 登入密碼連續錯誤次數  | Tinyint      |
|     | isAdmin    | 判斷是一般員工還是 HR | Boolean      |
|     | createdAt  | 資料建立時間          | Timestamp    |
|     | updatedAt  | 資料更新時間          | Timestamp    |

***  

1. `id` 欄位選擇使用 UUID 是為了產生比較複雜的 `id` 值，除了不容易發生重複外，當 `id` 值暴露到 client 端時，也不容易被馬上記住。因為後端資料操作多數需要用到 `userId` 確認身分，因此改成較複雜的 `id` 形式多層保護。  
2. `account`、`password` 用於登入，使用者可自行更改。  
   > 考慮到帳號鎖定機制， email 是公司的人都有機會拿到的資訊，不適合拿來當帳號使用，所以另設一個帳號欄位，這個欄位可以讓使用者隨時自由變更。  

3. `eamil` 可用於後續打卡狀態異常通知。  
4. 因為 `errorTimes` 可以直接判斷帳號是否上鎖，所以不另外設置 `isLocked` 欄位。

### Records 欄位說明  
| DB  | 欄位      | 內容                       | 資料型別     |
| --- | --------- | -------------------------- | ------------ |
| PK  | id        | id                         | Integer      |
| FK  | userId    | 這筆紀錄屬於哪個員工       | String(UUID) |
|     | date      | 打卡記錄日期               | DateOnly     |
|     | clockIn   | 上班卡時間                 | Timestamp    |
|     | clockOut  | 下班卡時間                 | Timestamp    |
|     | duration  | 上/下班時間間隔(單位:小時) | Integer      |
|     | status    | 打卡記錄狀態               | Tinyint      |
|     | createdAt | 資料建立時間               | Timestamp    |
|     | updatedAt | 資料更新時間               | Timestamp    |

***  

1. `date` 根據換日時間判斷。
2. `clockIn`、`clockOut` 使用 Timestamp 儲存絕對時間，可依不同時區用套件判斷打卡記錄日期。  

### Status 欄位說明  
放在[公司設定](https://github.com/ritachien/attendance-system-express/wiki/%E5%85%AC%E5%8F%B8%E8%A8%AD%E5%AE%9A)檔案中，沒有建入資料庫。目前的狀態種類很少，如果建入資料庫中進行資料連結，在每次變動 Record.status 欄位時都需要另外向資料庫請求 Status 資料。在目前的專案規模下，可以大幅度減少向 DB 發送請求的次數。  
