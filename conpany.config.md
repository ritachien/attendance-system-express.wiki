## 設定檔案內容
```js
// company.config.js

// 自動取得目前西元年分
const year = moment().tz('Asia/Taipei').year()

// account would be locked by continuously password error
const loginErrorLimit = 5

// 最短上下班卡間隔時間，達成及改變 record 狀態
const minHour = 8

// record 狀態
const attendanceStatus = {
  error: 0,
  ok: 1,
}

// 換日時間 (hour - 24小時制)
const changeDayUntil = 5
```
*** 

目前這部分並未建入資料庫做管理，說明如下:  
### year
使用 `moment` 自動取得年分。  

### loginErrorLimit  
密碼連續錯誤上鎖次數，直接調整這個數字就可以變更所有帳戶狀態判定。另外，用這個數字就可以判斷帳戶狀態，不需另設一個欄位。  

### attendanceStatus  
如果把 `attendanceStatus` 建入資料庫管理，在更新關聯資料同時須不斷向資料庫發出請求。考慮現階段專案規模、 `attendanceStatus` 不是會經常變動的資料，直接在伺服器端處理可以減少請求次數。  

設定檔中內容變動的機率不大，所以目前選用這種方式進行管理。  
