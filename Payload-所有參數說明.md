# 操作說明

網址 `https://www.104.com.tw/jobs/search/api/jobs?` 後開始追加需要的參數

若參數一個以上則以 '&' 分隔

`https://www.104.com.tw/jobs/search/api/jobs?jobsource=index_s&mode=s&page=1&pagesize=20`

部分參數可以多選，在數量限制下以 ',' (URL encode 為 %2) 連接

`https://www.104.com.tw/jobs/search/api/jobs?jobsource=afternewyear&label=wf11%2Cwf12&mode=s&page=1&pagesize=20&searchJobs=1`

> 留意參數數量上限！

# 參數範例格式
```
## 參數名稱
作用或含意

資料型態：字串（string） / 字串代碼（string code） / 數字代碼（int code） / 數字（int） / 英數編碼（code）
||代碼（單 / 多選）|
|:-:|:-:|
|||
```

***

# 基本參數
## isJobList
作用或含意不明。

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|不明狀態含義|1|

## jobsource
主題專區

資料型態：字串代碼（string code）

||代碼（單選）|
|:-:|:-:|
|首頁直接搜尋|index_s|
|選取標籤後|afternewyear|
|找工作|tab_cs_to_job|
|找公司|tab_job_to_cs|
|熱門職缺|index_hot_c|
|搜尋欄結果|joblist_search|
|新鮮人專區|freshman_sug|

> 預設就使用 index_s or joblist_search 吧！

## mode
每批職缺顯示樣式

資料型態：字串代碼（string code）
||代碼（單選）|示意圖|
|:-:|:-:|:-:|
|摘要（summary）|s|![摘要模式介面圖](https://github.com/Li732375/Job104_spider/blob/main/images/summary_mode.png)|
|列表（list）|l|![列表模式介面圖](https://github.com/Li732375/Job104_spider/blob/main/images/list_mode.png)|

## page
該批資料當前頁數

資料型態：數字（int）

> 網頁限制數量不超過 150

## pagesize
每頁顯示職缺筆數（實際顯示數量會再 +2），預設為 20

資料型態：數字（int）

## searchJobs
作用或含意不明。

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|不明狀態含義|1|

***

# 搜索列
## keyword
搜索關鍵字

資料型態：字串（string）

## area
職位地區

資料型態：數字代碼（int code）

> 網頁限制數量不超過 10

> 篇幅較大，洽右側 [area](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E5%9C%B0%E5%8D%80%EF%BC%88area%EF%BC%89)

## jobcat
職務類別

資料型態：數字代碼（int code）

> 網頁限制數量不超過 5

> 篇幅較大，洽右側 [jobcat](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E8%81%B7%E5%8B%99%E9%A1%9E%E5%88%A5%EF%BC%88jobcat%EF%BC%89)

可以單用，直接指定有包含該職務類別的職缺

例如要尋找 **門市／店員／專櫃人員**：
`https://www.104.com.tw/jobs/search/api/jobs?jobcat=2005002004&pagesize=20`

預設僅第一頁，若要在往下則需要搭配頁數 [page](https://github.com/Li732375/job104_spider/wiki/Payload-%E6%89%80%E6%9C%89%E5%8F%83%E6%95%B8%E8%AA%AA%E6%98%8E#page)

# 搜索列下標籤
## label
福利標籤

資料型態：英數編碼（code）
||代碼（多選）||
|:-:|:-:|-:|
|年終獎金|wf1|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|節日獎金/贈品|wf2|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|員工旅遊|wf3|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|分紅配股|wf4|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|津貼/補助|wf7|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|彈性上下班|wf8|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|健康檢查|wf9|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|團體保險|wf10|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|不用補班|wf11|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|優於勞基法特休|wf12|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|不扣薪病/事假|wf13|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|生日假|wf14|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|新人假|wf15|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|員工宿舍|wf16|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|交通補助|wf17|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|停車位|wf18|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|交通車|wf19|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|租方補助|wf20|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|托嬰中心|wf21|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|帶寵物上班|wf22|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|子女教育獎助學金|wf23|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|家庭照顧假|wf24|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|家庭日|wf25|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|免費下午茶|wf26|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|員工餐廳|wf27|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|員工優惠|wf28|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|部門聚餐|wf29|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|社團活動|wf30|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|進修補助|wf31|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|專業證照獎金|wf32|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|外語學習補助|wf33|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|健身器材|wf34|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|生活工作諮詢|wf35|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|員工紓壓按摩|wf36|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|

# 排序列
## order
排序依據

資料型態：數字代碼（int code）
||代碼（單選）||
|:-:|:-:|:-:|
|經驗|3|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|學歷|4|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|應徵人數|7|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|薪資待遇|13|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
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
|全部|0|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|全職|1|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|兼職|2|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)|
|高階|3|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)（僅 5、10、99）、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|派遣|4|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)|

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
|不拘 / 1年以下|1|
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
工讀時段

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|長期工讀|1|
|短期工讀|2|
|假日工讀|4|
|寒假工讀|8|
|暑假工讀|16|

## rostatus
身分類型

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|研發替代役|16|
|外籍人士|32|
|實習工作|1024|
|二度就業|2048|
|中高齡(55~64歲)|4096|
|高齡(65歲以上)|8192|
|更生人|16384|
|中壯齡(45~54歲)|32768|
|僑生|65536|
|新住民|131072|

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
|年|Y|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|月|M|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|日|D|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|時|H|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|

## scmin
最小薪資

資料型態：數字（int）
> 搭配 [scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)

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
## mrt
全台捷運站與輕軌
> 網頁限制選擇總數不超過 3

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|動物園|99001001001|
> 作者不常使用，暫不列舉

## address
地址搜尋

資料型態：字串（string）
> 搭配 [transType](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transType)、[transTime](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transTime) 進行 **範圍搜索**

## transType
交通類型

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|機車|1|
|步行|2|
|腳踏車|3|
|汽車|4|
|火車|5|
> 搭配 [address](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#address)、[transTime](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transTime) 進行 **範圍搜索**

## transTime
交通時間

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|5分鐘|5|
|10分鐘|10|
|15分鐘|15|
|20分鐘|20|
|25分鐘|25|
|30分鐘|30|
|35分鐘|35|
|40分鐘|40|
|45分鐘|45|
|50分鐘|50|
|55分鐘|55|
|60分鐘|60|

> 搭配 [address](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#address)、[transType](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transType) 進行 **範圍搜索**

## newZone
園區

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|竹科|1|
|南科|3|
> 作者不常使用，暫不列舉

## remoteWork
遠端工作型式

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|完全遠端|1|
|部分遠端|2|

# 所有篩選條件 - 身分能力
## [rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)

## disRole
接受身心障礙類型

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|視覺障礙|1|
|聽覺或平衡機能障礙|2|
|自閉症|3|
|慢性精神病|4|
|肢體障礙(上肢)|5|
|肢體障礙(下肢)|6|
|肢體障礙(軀幹)|7|
|聲音或語言機能障礙|8|
|顏面損傷|9|
|其他障礙|10|
|不拘|99|

## [jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)

## edu
學歷

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|高中職以下|1|
|高中職|2|
|專科|3|
|大學|4|
|碩士|5|
|博士|6|

## dep
科系要求
> 網頁限制選擇總數不超過 5

資料型態：數字代碼（int code）
> 篇幅較大，洽右側 [dep](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E7%A7%91%E7%B3%BB%E8%A6%81%E6%B1%82%EF%BC%88dep%EF%BC%89)

## lang
外語要求

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|英文|1|
|日文|2|
|法文|3|
|德文|4|
|西班牙文|5|
|越文|9|
|泰文|10|
|馬來文|11|
|印尼文|12|
|韓文|13|
|俄文|14|
|義大利文|15|
|葡萄牙文|16|
|阿拉伯文|17|
|中文|18|
|菲律賓文|19|
|其他|49|

# 所有篩選條件 - 公司相關
## indcat
公司產業
> 網頁限制選擇總數不超過 5

資料型態：數字代碼（int code）
> 篇幅較大，洽右側 [indcat](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E5%85%AC%E5%8F%B8%E7%94%A2%E6%A5%AD%E3%80%81%E6%8E%92%E9%99%A4%E7%94%A2%E6%A5%AD%EF%BC%88indcat%E3%80%81excludeIndustryCat%EF%BC%89)

## zone
公司類型

資料型態：數字代碼（int code）
||代碼（多選）|
|:-:|:-:|
|外商資訊|4|
|外商ㄧ般|5|
|上市上櫃|16|

# 所有篩選條件 - 福利制度
## [label](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#label)

## labelOperation
標籤符合標準

資料型態：數字代碼（int code）
||代碼（單選）|
|:-:|:-:|
|所選福利全部包含|1|
|所選福利全部包含任1項|2|

# 所有篩選條件 - 排除條件

## excludeIndustryCat
排除產業

資料型態：數字代碼（int code）

> 網頁限制選擇總數不超過 5

> 篇幅較大，洽右側 [excludeIndustryCat](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E5%85%AC%E5%8F%B8%E7%94%A2%E6%A5%AD%E3%80%81%E6%8E%92%E9%99%A4%E7%94%A2%E6%A5%AD%EF%BC%88indcat%E3%80%81excludeIndustryCat%EF%BC%89)

## excludeJobKeyword
排除關鍵字

資料型態：字串（string code）
> 可複用，上限不超過 10 組，每組不超過 10 字元

## excludeCompanyByCustno
排除公司

資料型態：英數編碼（code）
> 數量實在過多，直接前往網站測試吧！
