## 簡介函式編程
有許多程式語言都能夠用函式編程的方法來做開發，像是 Perl, C++, Java 8, C# 3.0 這些「非函式程式語言」，都一樣可以用函式編程的概念來開發。  

以 C# 來說，雖然 C# 是個物件導向的程式語言，但從 C# 3.0 開始增加了許多語言特性，可以用來支持函式編程開發，目前即將到來的 C# 7.0 也還在不斷加入一些函式語言的特性進來。  

所以除了標準的「函式語言」外 ( Haskell, Miranda, Concurrent Clean, … )，通常一個現代的程式語言 ( Apple Swift, Scala, Erlang, JavaScript, C#, F#, Java 8, … ) 都會多少帶入一些函式編程的語言特性，可以讓你自由選擇用物件導向編程或函式編程開發方法。

## JavaScript 函式編程
在 JavaScript 程式語言中，函式 ( functions ) 包含兩個非常重要的觀念：

1. 函式為一級物件 ( first-class object )
2. 函式提供了變數的作用域 ( scope )    

在函式程式語言中，通常函式本身就要跟其他物件一樣都視為「一等公民」( First-class )，剛好 JavaScript 就具備這樣的特性。

## 範例 JavaScript 函式
```
var search = function (pattern) {
  return function(str) {
    return str.search(pattern);
  };
}

var searchByWill = search(/Huang/);

searchByWill('Will Huang'); // 5
```
* 資料來源:  
[前端工程研究 : 理解函式編程核心概念與如何進行 JavaScript 函式編程](https://blog.miniasp.com/post/2016/12/10/Functional-Programming-in-JavaScript)