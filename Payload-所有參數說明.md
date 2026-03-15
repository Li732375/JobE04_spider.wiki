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
| 代碼（單 / 多選） |  |
|:-:|:-:|
|  |  |
```

***

# 基本參數
## isJobList
作用或含意不明。

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|1|不明狀態含義|

## jobsource
主題專區

資料型態：字串代碼（string code）

| 代碼（單選）|  |
|:-:|:-:|
|index_s|首頁直接搜尋|
|afternewyear|選取標籤後|
|tab_cs_to_job|找工作|
|tab_job_to_cs|找公司|
|index_hot_c|熱門職缺|
|joblist_search|搜尋欄結果|
|freshman_sug|新鮮人專區|

> 預設就使用 index_s or joblist_search 吧！

## mode
每批職缺顯示樣式

資料型態：字串代碼（string code）
| 代碼（單選）|  | 示意圖 |
|:-:|:-:|:-:|
|s|摘要（summary）|![摘要模式介面圖](https://github.com/Li732375/Job104_spider/blob/main/wiki_images/summary_mode.png)|
|l|列表（list）|![列表模式介面圖](https://github.com/Li732375/Job104_spider/blob/main/wiki_images/list_mode.png)|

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
| 代碼（單選）|  |
|:-:|:-:|
|1|不明狀態含義|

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
| 代碼（多選）|  | 搭配 |
|:-:|:-:|:-:|
|wf1|年終獎金|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf2|節日獎金/贈品|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf3|員工旅遊|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf4|分紅配股|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf7|津貼/補助|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf8|彈性上下班|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf9|健康檢查|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf10|團體保險|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf11|不用補班|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf12|優於勞基法特休|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf13|不扣薪病/事假|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf14|生日假|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf15|新人假|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf16|員工宿舍|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf17|交通補助|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf18|停車位|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf19|交通車|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf20|租方補助|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf21|托嬰中心|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf22|帶寵物上班|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf23|子女教育獎助學金|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf24|家庭照顧假|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf25|家庭日|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf26|免費下午茶|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf27|員工餐廳|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf28|員工優惠|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf29|部門聚餐|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf30|社團活動|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf31|進修補助|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf32|專業證照獎金|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf33|外語學習補助|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf34|健身器材|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf35|生活工作諮詢|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|
|wf36|員工紓壓按摩|搭配 [labelOperation](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#labelOperation)|

# 排序列
## order
排序依據

資料型態：數字代碼（int code）
| 代碼（單選）|  | 搭配 |
|:-:|:-:|:-:|
|3|經驗|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|4|學歷|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|7|應徵人數|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|13|薪資待遇|搭配 [asc](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#asc)|
|15|符合度||
|16|最近更新||

## asc
排序方向

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|0|降冪 (大 -> 小)|
|1|升冪 (小 -> 大)|

# 所有篩選條件 - 工作要求
## ro
工作型態

資料型態：數字代碼（int code）
| 代碼（單選）|  | 搭配 |
|:-:|:-:|:-|
|0|全部|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|1|全職|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|2|兼職|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)、[wt](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wt)、[rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)|
|3|高階|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)（僅 5、10、99）、[manage](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#manage)|
|4|派遣|搭配 [isnew](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#isnew)、[jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)、[s9](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s9)、[wktm](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#wktm)、[s5](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#s5)|

## isnew
職缺更新時間

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|0|本日最新|
|3|三日內|
|7|一週內|
|14|兩週內|
|30|一個月內|

## jobexp
工作經驗

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|不拘 / 1年以下|
|3|1-3年|
|5|3-5年|
|10|5-10年|
|99|10年以上|

## s9
出勤規則

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|日班|
|2|晚班|
|4|大夜班|
|8|假日班|

## wktm
週休二日

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|1|週休二日|

## s5
輪班

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|0|不須輪班|
|256|輪班|

## wt
工讀時段

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|長期工讀|
|2|短期工讀|
|4|假日工讀|
|8|寒假工讀|
|16|暑假工讀|

## rostatus
身分類型

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|16|研發替代役|
|32|外籍人士|
|1024|實習工作|
|2048|二度就業|
|4096|中高齡(55~64歲)|
|8192|高齡(65歲以上)|
|16384|更生人|
|32768|中壯齡(45~54歲)|
|65536|僑生|
|131072|新住民|

## manage
是否為管理職

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|9|管理職|

# 所有篩選條件 - 薪資待遇
## sr
薪資顯示型態

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|18|薪資面議|
|99|有寫薪資|

## sctp
薪資單位

資料型態：字串代碼（string code）
| 代碼（單選）|  | 搭配 |
|:-:|:-:|:-|
|Y|年|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|M|月|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|D|日|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|
|H|時|搭配 [scmin](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmin)、[scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)、[scmax](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scmax)（選填）|

## scmin
最小薪資

資料型態：數字（int）
> 搭配 [scstrict](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#scstrict)

## scstrict
是否啟用嚴格搜索（未確定）

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|1|啟用嚴格搜索|

## scmax
最大薪資

資料型態：數字（int）

# 所有篩選條件 - 地點距離
## mrt
全台捷運站與輕軌
> 網頁限制選擇總數不超過 3

資料型態：數字代碼（int code）
| 代碼（多選）| 站名 |
|:-:|:-:|
|99001001001|動物園|
> 作者不常使用，暫不列舉

## address
地址搜尋

資料型態：字串（string）
> 搭配 [transType](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transType)、[transTime](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transTime) 進行 **範圍搜索**

## transType
交通類型

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|1|機車|
|2|步行|
|3|腳踏車|
|4|汽車|
|5|火車|
> 搭配 [address](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#address)、[transTime](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transTime) 進行 **範圍搜索**

## transTime
交通時間

資料型態：數字代碼（int code）
| 代碼（單選）| 時長 |
|:-:|:-:|
|5|5分鐘|
|10|10分鐘|
|15|15分鐘|
|20|20分鐘|
|25|25分鐘|
|30|30分鐘|
|35|35分鐘|
|40|40分鐘|
|45|45分鐘|
|50|50分鐘|
|55|55分鐘|
|60|60分鐘|

> 搭配 [address](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#address)、[transType](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#transType) 進行 **範圍搜索**

## newZone
園區

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|竹科|
|3|南科|
> 作者不常使用，暫不列舉

## remoteWork
遠端工作型式

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|完全遠端|
|2|部分遠端|

# 所有篩選條件 - 身分能力
## [rostatus](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#rostatus)

## disRole
接受身心障礙類型

資料型態：數字代碼（int code）
| 代碼（單選）| 型別 |
|:-:|:-:|
|1|視覺障礙|
|2|聽覺或平衡機能障礙|
|3|自閉症|
|4|慢性精神病|
|5|肢體障礙(上肢)|
|6|肢體障礙(下肢)|
|7|肢體障礙(軀幹)|
|8|聲音或語言機能障礙|
|9|顏面損傷|
|10|其他障礙|
|99|不拘|

## [jobexp](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#jobexp)

## edu
學歷

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|高中職以下|
|2|高中職|
|3|專科|
|4|大學|
|5|碩士|
|6|博士|

## dep
科系要求
> 網頁限制選擇總數不超過 5

資料型態：數字代碼（int code）
> 篇幅較大，洽右側 [dep](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E7%A7%91%E7%B3%BB%E8%A6%81%E6%B1%82%EF%BC%88dep%EF%BC%89)

## lang
外語要求

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|1|英文|
|2|日文|
|3|法文|
|4|德文|
|5|西班牙文|
|9|越文|
|10|泰文|
|11|馬來文|
|12|印尼文|
|13|韓文|
|14|俄文|
|15|義大利文|
|16|葡萄牙文|
|17|阿拉伯文|
|18|中文|
|19|菲律賓文|
|49|其他|

# 所有篩選條件 - 公司相關
## indcat
公司產業
> 網頁限制選擇總數不超過 5

資料型態：數字代碼（int code）
> 篇幅較大，洽右側 [indcat](https://github.com/Li732375/job104_spider/wiki/Payload-%E5%8F%83%E6%95%B8_%E5%85%AC%E5%8F%B8%E7%94%A2%E6%A5%AD%E3%80%81%E6%8E%92%E9%99%A4%E7%94%A2%E6%A5%AD%EF%BC%88indcat%E3%80%81excludeIndustryCat%EF%BC%89)

## zone
公司類型

資料型態：數字代碼（int code）
| 代碼（多選）|  |
|:-:|:-:|
|4|外商資訊|
|5|外商ㄧ般|
|16|上市上櫃|

# 所有篩選條件 - 福利制度
## [label](https://github.com/Li732375/job104_spider/wiki/Payload-所有參數說明#label)

## labelOperation
標籤符合標準

資料型態：數字代碼（int code）
| 代碼（單選）|  |
|:-:|:-:|
|1|所選福利全部包含|
|2|所選福利全部包含任1項|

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
