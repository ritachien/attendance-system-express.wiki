## 設定檔案內容
```js
// company.config.js

// 自動取得目前西元年分
const year = dayjs().year()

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

目前這部分並未建入資料庫做管理，原因如下:  
1. 現階段專案規模只服務單家公司，如果建入資料庫管理，在更新關聯資料同時須不斷向資料庫發出請求，造成伺服器負擔。  
2. 設定檔中內容變動的機率不大，所以目前選用這種方式進行管理。  
