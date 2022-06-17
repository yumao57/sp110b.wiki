## 編譯器的六大階段
1. 詞彙掃描 (Scan或Analysis)  
將整個程式分成一個一個的基本詞彙 (token)
2. 語法剖析 (Parsing或Syntax Analysis)  
剖析器利用語法規則進行比對,以逐步建立語法樹
3. 語意分析 (Semantic Analysis)  
為語法樹加註節點型態,並檢查型態是否相容,然後輸出語意樹
4. 中間碼產生 (Pcode Generator)   
語意樹被轉換成中間碼
5. 最佳化 (Optimization)  
考慮暫存器的配置問題,降低指令數量,增加效率
6. 組合語言產生 (Assembly Code Generator)  
將中間碼轉換為組合語言輸出  
![1](https://cdn.discordapp.com/attachments/929086423397707846/987266324659068958/unknown.png)

* 資料來源:  
[系統程式 -- 第 8 章 編譯器](https://www.slideshare.net/ccckmit/8-128033149)