### 使用者資料

* endpoint: http://webtracking.urad.com.tw/user
* method: all
* parameters:
  * data: `urlEncode(json)`
    * properties: https://github.com/YouMeb/analytics.js/wiki/%E4%BD%BF%E7%94%A8%E8%80%85%E8%B3%87%E6%96%99%E6%AC%84%E4%BD%8D

https://github.com/YouMeb/analytics.js-user-info/blob/master/lib/index.js#L29-L33

### 使用者身份辨認

* endpoint: http://webtracking.urad.com.tw/beacon
* method: all
* parameters:
  * callback: jsonp 的 callback
  * cid: cookie uid
  * tid: tracking uid
* header:
  * etag: 每次請求的時候把上次請求回傳的 etag 儲存起來，下次帶到 tid 上

### 一般追蹤

parameters 格式，`?paramName=s:b&paramName2=j:{abc:123}`，每個 parameter 的直需要 url encode

`s:b`、`j:{abc:123}` 需要被 encode，`j` 代表 json，`s` 代表 string

* endpointL http://webtracking.urad.com.tw/log
* method: all
* parameters:
  * site: 網站獨特 id
  * fingerprint: 不重要
  * sid: 網站使用者 uid
  * tid: tracking uid
  * cid: cookie uid
  * event:
    * 格式:
      * name: `'click'`
      * category:name: `'ec:addProduct'`
  * data: event 的資料