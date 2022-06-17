## 高階語言
核心為「語法理論」

* 利用生成規則，如BNF，EBNF等，描述程式的語法。  
* 根據生成規則撰寫剖析程式，轉換為語法樹。  
* 對語法樹進行「解譯」或「編譯」。  
<img src="https://cdn.discordapp.com/attachments/929086423397707846/987259621976723486/unknown.png">  

## 直譯器 VS 編譯器
* 利用程式解讀該語法樹,並根據節點類型執行對應的動作,稱為「直譯器」。
* 撰寫程式將語法樹轉換為組合語言(或目的碼),稱為「編譯器」。

## 物件導向語義
第一個物件導向語言是 SmallTalk，SmallTalk 80的物件導向概念成為後來許多語言競相模仿的對象，像是 C++, Java, C# 等都是將 C 語言擴充以支持物件導向與義的結果，物件導向語意主要是將資料與函數綁在一起，形成類別與物件結構。
## 邏輯式語義
由於目前大部分的語言都採用結構化的構造方式，因此，我們特別以一個截然不同的程式語言-Prolog說明語義構造可以是多麼的不同。
Prolog有三種基本的句型    
1. 事實 (Facts)   
2. 推論 (clause)   
3. 問題 (query)    

這三個基本句型又都以『謂詞』(predicate) 語法為基礎。
## 範例 7.1快速排序法的C語言程式
```
void quicksort(double a[], int left, int right) {
    int last = left, i;

    if (left >= right) return;

    swap(a,left,Random(left,right));
    for (i = left + 1; i <= right; i++)
        if (a[i] < a[left])
            swap(a,++last,i);
    swap(a,left,last);
    quicksort(a,left,last-1);
    quicksort(a,last+1,right);
}
void swap(double a[], int i, int j) {
    double tmp = a[i];
    a[i] = a[j];
    a[j] = tmp;
}
```
## 範例 7.2快速排序法的Prolog程式
```
quicksort([X|Xs],Ys) :-
  partition(Xs,X,Left,Right),
  quicksort(Left,Ls),
  quicksort(Right,Rs),
  append(Ls,[X|Rs],Ys).
quicksort([],[]).

partition([X|Xs],Y,[X|Ls],Rs) :-
  X <= Y, partition(Xs,Y,Ls,Rs).
partition([X|Xs],Y,Ls,[X|Rs]) :-
  X > Y, partition(Xs,Y,Ls,Rs).
partition([],Y,[],[]).

append([],Ys,Ys).
append([X|Xs],Ys,[X|Zs]) :- append(Xs,Ys,Zs).
```
* 資料來源 :   
[系統程式 -- 第 7 章](https://www.slideshare.net/ccckmit/7-73472909)    
[系統程式 -- 第 8 章](https://www.slideshare.net/ccckmit/8-73472916)    
[高階語言的語義理論 (Semantics)](http://ccckmit.wikidot.com/semantics)
