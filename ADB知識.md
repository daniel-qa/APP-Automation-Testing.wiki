# ADB知識

## 基本知識-ADB的Client端與Server端

**ADB分電腦上的adb client** 和 **adb server**，以及 **Android手機(虛擬機或實體機)上的adb daemon(adbd)**。

**client端**: **在電腦上，就是shell命令，負責發送adb指令給adb server**，發送指令時，會先檢測電腦上有沒有啟動Server，如果沒有Server，則自動啟動一個Server，然後將指令發送到Server，但不會關心指令發送過去以後會怎樣。

**server端**:**在電腦上，預設是5037 port，負責管理(循環監聽)adb client 端與 daemon端之間的連接狀況與訊息傳輸**，會依偵測的每個設備狀況，**顯示offline、online、bootloader或recovery狀態**，例如offline是Server發現了一個設備，但是不能成功連接到Daemon。

**daemon端**:**在Android手機的上，預設是5555–5585 port，負責接收與執行adb命令**

![](https://github.com/daniel-qa/APP-Automation-Testing/blob/master/PIC/ADB_%E8%A3%9D%E7%BD%AE%E6%9E%B6%E6%A7%8B.webp)