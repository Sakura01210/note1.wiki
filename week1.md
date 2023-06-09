# 架設IPV6網站
### 先測試網路是否有ipv6
[測試網站](https://test-ipv6.com/index.html.zh_TW)
![photo_2023-02-15_11-21-03](https://github.com/Sakura01210/note1/assets/79677919/0c28653b-7083-4617-99f2-48d07de7a280)
### 虛擬機設定成只有一個網路卡
![螢幕擷取畫面 2023-06-09 084019](https://github.com/Sakura01210/note1/assets/79677919/f4599ffe-2753-4ebc-8143-73d87b65e806)
### 找到IPV6
![](https://user-images.githubusercontent.com/79733353/218918253-8874f123-117f-4065-ba57-da5778cc4df9.png)
### 啟動httpd
``` HTML 
systemctl start httpd
```
使用[dynv6](https://dynv6.com/)
![螢幕擷取畫面 2023-06-09 084019](https://github.com/Sakura01210/note1/assets/79677919/afc72fa5-ee80-45b5-abe0-0e97eb7cd76b)
### 直接輸入名字(terbi.dns.army)
![photo_2023-02-15_11-19-38](https://github.com/Sakura01210/note1/assets/79677919/811f3011-2b0a-4ea0-8729-7c08d39f0c1d)
