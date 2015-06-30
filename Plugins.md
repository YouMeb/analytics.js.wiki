每個網站都必須使用的 Plugin（按使用順序排）

1. [Anonymous](https://github.com/YouMeb/analytics.js-anonymous) - 跟後端同步使用者身 ID（與網站使用者 ID 無關，純追蹤用）
    * `.user`: 設定 cookid uid、tracking uid

其他可選的 Plugin

* [GoogleAnalytics](https://github.com/YouMeb/analytics.js-google-analytics) - 追蹤的同時把資料也送給 GA
    * 事件監聽: `track`
    * 其他行為: 送資料給 GA
* [Campaign](https://github.com/YouMeb/analytics.js-campaign) - 追蹤廣告活動，如果進入頁面時網址帶有追蹤碼，會觸發 `campaign:entering`
    * 事件監聽: `track:pageview`
    * 事件觸發:
        * `campaign:entering`: 第一次進入頁面時
        * `campaign:*`: 依據使用者設定，進入不同頁面觸發不同事件