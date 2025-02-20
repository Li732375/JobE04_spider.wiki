# 搜索列
## keyword
搜索關鍵字

資料型態：字串（string code）

# 搜索列下標籤
## label
標籤

資料型態：英數編碼（code）
||代碼|
|:-:|:-:|
|不用補班|wf11|

# 排序列
## order
排序依據

資料型態：數字代碼（int code）
||代碼（單選）||
|:-:|:-:|:-:|
|經驗|3|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/_new#asc)|
|學歷|4|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/_new#asc)|
|應徵人數|7|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/_new#asc)|
|薪資待遇|13|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/_new#asc)|
|符合度|15|
|最近更新|16|

## asc
排序方向

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|降冪 (大 -> 小)|0|
|升冪 (小 -> 大)|1|

# 所有篩選條件 - 工作要求
## ro
工作型態

資料型態：數字代碼（int code）
||代碼（單選）||
|:-:|:-:|:-|
|全部|0|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/_new#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/_new#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/_new#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/_new#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/_new#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/_new#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/_new#rostatus)、[manage](https://github.com/Li732375/job104_spider/wiki/_new#manage)|
|全職|1|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/_new#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/_new#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/_new#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/_new#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/_new#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/_new#wt)、[manage](https://github.com/Li732375/job104_spider/wiki/_new#manage)|
|兼職|2|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/_new#isnew)、[s9](https://github.com/Li732375/job104_spider/wiki/_new#s9)、[s5](https://github.com/Li732375/job104_spider/wiki/_new#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/_new#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/_new#rostatus)|
|高階|3|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/_new#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/_new#jobexp)（僅 5、10、99）、[manage](https://github.com/Li732375/job104_spider/wiki/_new#manage)|
|派遣|4|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/_new#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/_new#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/_new#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/_new#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/_new#s5)|

## isnew
職缺更新時間

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|本日最新|0|
|三日內|3|
|一週內|7|
|兩週內|14|
|一個月內|30|

## jobexp
工作經驗

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|1年以下|1|
|1-3年|3|
|3-5年|5|
|5-10年|10|
|10年以上|99|

## s9
出勤規則

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|日班|1|
|晚班|2|
|大夜班|4|
|假日班|8|

## wktm
週休二日

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|週休二日|1|

## s5
輪班

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|不須輪班|0|
|輪班|256|

## wt
工作性質

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|長期工讀|1|
|短期工讀|2|
|假日工讀|4|
|寒假工讀|8|
|暑假工讀|16|

## rostatus
是否為研發替代役 / 實習

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|研發替代役|16|
|實習工作|1024|

## manage
是否為管理職

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|管理職|9|

# 所有篩選條件 - 薪資待遇
## sr
薪資顯示型態

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|薪資面議|18|
|有寫薪資|99|

## sctp
薪資單位

資料型態：字串代碼（string code）
||代碼（單選）||
|:-:|:-:|:-|
|年|Y|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/_new#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/_new#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/_new#scmax)（選填）|
|月|M|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/_new#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/_new#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/_new#scmax)（選填）|
|日|D|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/_new#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/_new#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/_new#scmax)（選填）|
|時|H|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/_new#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/_new#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/_new#scmax)（選填）|

## scmin
最小薪資

資料型態：數字（int）
> 搭配 [scstrict](https://github.com/Li732375/job104_spider/wiki/_new#scstrict)

## scstrict
是否啟用嚴格搜索（未確定）

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|啟用嚴格搜索|1|

## scmax
最大薪資

資料型態：數字（int）

# 所有篩選條件 - 地點距離
## 參數名稱
作用或含意

資料型態：字串（string code）、數字代碼（int code）、字串代碼（string code）、英數編碼（code）
||代碼（單多選）|
|:-:|:-:|
|||

## 參數名稱
作用或含意

資料型態：字串（string code）、數字代碼（int code）、字串代碼（string code）、英數編碼（code）
||代碼（單多選）|
|:-:|:-:|
|||

## 參數名稱
作用或含意

資料型態：字串（string code）、數字代碼（int code）、字串代碼（string code）、英數編碼（code）
||代碼（單多選）|
|:-:|:-:|
|||

