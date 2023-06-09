## 監控
* 常見監控軟體 : nagios 、 zabbix 、 prometheus

* 通常會有 Server / Cilent / Proxy(有時候)

* 被監控的機器不需要安裝客戶端，只需要透過外在測試和觀察，就可以監控

* 最簡單的監控方式 : 送 ping(不須安裝任何軟體) 、 送封包來確認port有無開啟
> Report(回報) :
* active(主動式) : Client 會自動定期回報資料給 Server
* passive(被動式) : Server 會定期詢問拿取資料
> Proxy(代理人) :
* Cilent 先回報給 Proxy, 再由 Proxy 回報給 Server 來進行管理
> Notify :
* 可設定臨界值，若是超標(CPU不足、磁碟過載...)就自動傳訊息通知(Line, Email)負責人
## zabbix
1.申請應用程式的密碼 [google application](https://accounts.google.com/signin/v2/challenge/pwd?TL=AG7eRGBC90AI0avzia3tk3BKNikl43pIRdQVlP-Wn17b8K4UNqG0NXT--mSG-CSc&cid=1&continue=https%3A%2F%2Fmyaccount.google.com%2Fapppasswords%3Fpli%3D1&flowName=GlifWebSignIn&ifkv=AQMjQ7Rb6G-SW9arLFVrVsozSYlLWL0mA7La0tPANx3AnR3SPT1o0KsTHKQ_fDElSi_bMeqQmFnVfw&rart=ANgoxcdxUvXg2fG67GbUbGGp5rBP4QL2tEtdWLC-P4Vp5YuaaFQFJtcivZ1phHGDrB_VoDqKtxEzTDyCBa6_FdgvtK-8EgDiSQ&sarp=1&scc=1&service=accountsettings&flowEntry=ServiceLogin)，選擇應用 -> 其他，打上隨便一個內容後按下生成就會拿到密碼將其紀錄下來
  * Gmail 帳號要有雙重認證，否則安全性太低會無法使用
```
XXXXXXXXXXXXXXXX
```