## CPU0的結構
* CPU0 = ALU+暫存器+控制單元
* ALU
採用二補數的方式進行整數運算。
具有加、減、乘、除、輯運算與旋轉移等功能。
ALU 可被想像成是CPU當中的小型處理器。
* 控制單元(Control Unit)
根據IR當中的運碼決定AL的類型。
控制資料的傳遞方向。
根據狀態暫存器的內,決定是否跳躍。 
## CPU0的架構圖
![1](https://cdn.discordapp.com/attachments/929086423397707846/987246952129368064/unknown.png)
## CPU0的暫存器
* R0 : 唯讀暫存器。R0的值永遠都是常數零。
* R1-R15 : 15個可存取暫存器
* R12 : 狀態暫存器(Staus Word,SW)
* R13 : 堆疊暫存器(Stack Pointer Register,SP)
* R14 : 連結暫存器(Link Register,LR)
* R15 : 程式計數器(Program Counter,PC)
## CPU0的指令集
* 載入儲存  
![1](https://cdn.discordapp.com/attachments/929086423397707846/987251766863216640/unknown.png)
* 運算指令  
![1](https://cdn.discordapp.com/attachments/929086423397707846/987251805249499156/unknown.png)  
* 跳躍指令  
![1](https://cdn.discordapp.com/attachments/929086423397707846/987251844910837760/unknown.png)  
* 堆疊指令  
![1](https://cdn.discordapp.com/attachments/929086423397707846/987251877035012156/unknown.png)  
* 資料來源:  
[系統程式 -- 第 2 章](https://www.slideshare.net/ccckmit/2-73472886) 