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