Welcome to the 7688duo_blockly wiki!  

9-18  
1.websocket成功內含，作為pythonCode的標準輸出管道，在blockly主畫面下方顯示  
2.增加i2c方塊  
3.設定預設數值  
  
9-17  
1.方塊整理一下分類  
2.改名字為MacroByte  
3.打算把WebSocket變成預設啟動的機制，然後作為控制信號的通道  
用來控制行程，例如「停止」  
本來想用「#」作為控制信號的傳遞  
後來發現Blockly內部已經拿來用作傳遞xml檔案的存檔  
凡是#之後的字串都會被當做xml檔名  
所以行程控制必須找另一條路  
4.改變外觀，將終端機放到下面  

5-5  
今天為止已經完成數位輸出入腳、PWM腳的block設計   
block完成後可立即上傳執行  
執行時可以回傳即時訊息到blockly畫面上動態顯示  

5-2  
今天將blockly的demo source動手術，把code的部份切出來  
並且根據source裡面的引用敘述，把相對應的檔案拷出來  
總共需要5MB的檔案才能開始運作blockly code demo  
這個demo展示blockly如何轉換成各種程式碼例如javascript python等  
我們需要的是python  
blockly轉換的python版本是python3，我從print這個指令去判斷的  
  
