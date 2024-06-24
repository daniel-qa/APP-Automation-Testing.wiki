# adb

[#1](https://medium.com/@newpage0720/%E9%81%A0%E7%AB%AF%E6%8E%A7%E5%88%B6android%E6%89%8B%E6%A9%9F%E9%97%9C%E9%8D%B5-adb%E7%B0%A1%E4%BB%8B%E8%88%87%E5%B8%B8%E7%94%A8%E5%91%BD%E4%BB%A4-2365bbc2b67a)

* [知識](https://github.com/daniel-qa/APP-Automation-Testing/wiki/ADB%E7%9F%A5%E8%AD%98)

**adb(Android Debug Bridge)**指令是開發 **Android** 時常用到的工具，使用 adb 指令可對 android 裝置進行**除錯、測試、檔案處理、安裝/移除 apk** 等的操作，

* **查詢已連接的裝置**

```
adb devices
```
* 使用 **adb shell** 進入設備的 shell 環境後，可以使用基本的 Unix 命令來查看目錄內容。

```
adb shell ls -l
```

* 驗證應用安裝：

 使用 adb shell pm list packages 可以列出已安裝的應用程式包名，確認應用是否成功安裝到設備。


* 驗證日誌信息：

 用 **adb logcat** 監視和分析設備的系統日誌，以便調試應用程序或查找問題。


* 驗證文件操作：

 使用 **adb pull 和 adb push** 可以從設備上拉取文件或將文件推送到設備，確保文件操作正常。

```
adb push cindy.apk /system/app/
```


* 驗證應用啟動：

 使用 **adb shell am start** 命令確保能夠正確啟動指定的應用程式或 Activity。

這些指令和功能可以幫助開發者在開發和測試過程中有效地與 Android 設備進行交互和調試。



* **通過 USB 連接裝置**

```
adb usb
```


* **模擬鍵盤輸入** adb shell input

```
adb shell input text  "your_text_here"
```

只能輸入AscII碼的字元

* 查看手機 SDK 版本

adb shell getprop ro.build.version.sdk

* 查看手机sdk版本为28，而电脑安装的 platform-tools 是29，看来adb版本过高也不可以。

最后重新下载个28版本即可搞定。

* **查看adb server 狀態** 

```
adb nodaemon server
```

這個指令的主要作用是啟動 ADB 服務，但不會將其作為守護進程運行。這意味著 ADB 服務會在前台運行，可以**看到更多的診斷輸出**。
(但要先 kill Server, 再執行)

* **查看adb版本**

```
adb version
```

* **重啟 Server**

```
adb kill-server

adb start-server
```

* 取消指定IP address之設備的adb連結

adb disconnect <host>[:<port>] 

* 連接至指定IP address之設備

adb connect <host>[:<port>]     

* 在遠端shell執行命令     	

adb shell <command>        	       	


備註
1. 模擬器和真器同時只能有一個存在，不然會裝置會抓不到

如果在多台裝置的情況下，你必須加上 -s 選擇你要連接的裝置(選擇usb port的功能只有mac, ubuntu等OS提供)

adb -s "裝置所連接的usb port, id, 或ip位置" shell
