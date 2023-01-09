## dependencies  

### bcryptjs  
用來處理 user 密碼加密。在密碼存入資料庫前先行機密，這樣即使資料庫被入侵，也看不出原本的密碼究竟是什麼，可以多資料多一層保護。  

### cors  
在前後端分離的情況下，因為 domain 不同，使用 cors 進行設定可以成功進行串接並設定一些安全限制。  

### geolocation-utils  
用來計算兩個地點(經緯度)的距離，不需另外串接 Google Map API(Distance Matrix Service) 來計算。  

### jsonwebtoken  
用來產生身分驗證用的 Token，並在前端串接 API 時進行 Token 驗證、確認登入狀態及身分。前端必須在需要身分驗證的路由請求的 Request Headers 裡加上 Authenticated: `Bearer <Token>` 。  

### moment  
用來處理時間、時區判定及計算。  

### swagger-ui-express
根據設定產出互動式的 API 說明文件。  

### mysql2 & sequelize  
用來操作 MySQL 資料庫。  

## devDependencies  
### dotenv  
紀錄環境變數。  

### husky  
Node.js 的 Git Hooks 工具，在 Git hooks 觸發時就會執行對應的指令。在這個專案裡用來強迫 commit 前執行 lint 檢查 coding style 和一些可能的錯誤。   

## Others  
### crypto  
* 使用 NodeJS 內建的 `crypto` 來新增 UUID 給 userId 使用，讓 userId 複雜化。後端多數路由都有用 userId 來判定是否有權操作資料，如果在前端路由或其他地方暴露，使用 UUID 會比序號更不容易記住。即使有人看到電腦螢幕也減少被記住的風險。  
* 用在產生隨機 QRcode 字串。
