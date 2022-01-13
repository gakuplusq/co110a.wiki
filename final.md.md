## 如何讓電腦變快
>* 電腦的記憶體大多是用DRAM做出來的，容量也比較大
>* 而nand2tertris電腦的記憶體是用暫存器做的，電腦會很貴

>* 將波紋進位加法器改成前瞻進位加法器
### 波紋加法器
在執行加法運算時必須等上一級的進位輸出產生後才能繼續運算下去
![波紋加法器](https://github.com/gakuplusq/co110a/blob/master/RCA.png)
### 前瞻加法器
經兩個邏輯閘延遲即可得到所有的iC，再經三個邏輯閘延遲可得到iS進而得到運算結果。
![前瞻加法器](https://github.com/gakuplusq/co110a/blob/master/CLA.png)
>* 在電路中加入乘法器或除法器

>* 電路中加入浮點數


## 參考資料 
1. [如何設計電腦 -- 還有讓電腦變快的那些方法](https://www.slideshare.net/ccckmit/ss-85466673)
2. [加法器](https://zh.wikipedia.org/wiki/%E5%8A%A0%E6%B3%95%E5%99%A8)
3. [前瞻加法器(CLA)設計之數位乘法器](http://nfudee.nfu.edu.tw/ezfiles/43/1043/img/326/dc7.pdf)\

## 心得報告
對於現代人而言，電腦已成為了深活中不可或缺的一部分，許多人使用電腦的原因也是因他強大的運算能力，所以提升電腦的效能與速度也成了許多人所重視的問題；我根據這學期所學到的知識