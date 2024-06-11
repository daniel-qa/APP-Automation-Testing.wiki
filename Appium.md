# Appium  [#](https://www.browserstack.com/guide/appium-tutorial-for-testing)


## Appium框架的架構

Appium 是一個**在 Node.js 平台上編寫的 HTTP 伺服器**，其設定包括 **REST（表述性狀態傳輸）API** 並實作[Selenium WebDriver](https://www.browserstack.com/guide/selenium-webdriver-tutorial)。它工作在客戶端/伺服器架構上。 Appium 允許使用可用的 WebDriver 用戶端來觸發測試。

**REST API** 執行下列操作：

接收來自客戶端的連接

聽從指揮

在行動裝置上執行指令

將命令執行狀態作為 **HTTP 回應**傳回給客戶端

![](https://browserstack.wpenginepowered.com/wp-content/uploads/2022/12/Architecture-of-the-Appium-Framework-e1687765893395-700x427.png)


![](https://browserstack.wpenginepowered.com/wp-content/uploads/2022/12/How-does-Appium-work-for-Android-e1687765949877-640x230.png)