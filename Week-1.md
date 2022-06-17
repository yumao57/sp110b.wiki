# GCC
## 環境設定
```
安裝 gcc (codeblock有)、MSYS2、WSL  
這門課主要使用 gcc 和 C 語言  
在VSCode內安裝gcc  
輸入pacman -s gss  
```
## 介紹
```
gcc(GNU Compiler Collection)為跨平台編譯程式，作用為把.c檔編譯成一個執行檔，總共會執行以下四個步驟

1.預處理(preprocessing)，產生 .i 的檔案
2.編譯(compiling)將預處理的檔案組譯成組合語言, 產生 .s 的檔案
3.組譯(assembling)將組合語言變成機器碼 .o 的檔案
4.連接(linking)連接函式庫與其他檔案，產生可執行檔
而gcc發展至今，不僅支援C語言，有支援C++, Java, Objective-C等等，因此，gcc由原本GNU C Compiler，逐漸轉變為GNU Compiler Collection。
```
## 編譯與連結 C++ 程式
```
若要編譯 C++ 的程式，可以使用 g++ 這個編譯程式，並指定 C++ 的原始碼檔案
g++ 跟 gcc 非常類似，預設的輸出也是 a.out 這個檔案
若要指定輸出的執行檔名稱，可以加上 -o 參數，並指定輸出的檔案名稱
```
## 除錯用參數
```
如果在開發過程想要讓編譯器協助偵測問題，可以加上 -Wall 參數，讓編譯器顯示所有的警告訊息。
而通常在開發與除錯的階段，都會使用 gdb 來除錯，所以也會加上 -g 參數（如果沒加的話，就無法用 gdb 除錯）。
```
* 資料來源:  
[GCC 編譯器基本使用教學與範例](https://blog.gtwang.org/programming/gcc-comipler-basic-tutorial-examples/)    
[由GCC了解C語言，學習筆記](https://ithelp.ithome.com.tw/articles/10257387?sc=pt)
