# DNS Server
| 要連到 www.a.com

| 電腦先到 /etc/hosts 檢查有沒有 www.a.com 對應的IP

| 若沒有，再檢查 DNS cache 進行搜尋，若有查詢過，在本地端會有一份備份

| 若沒有，才會用 DNS Server 進行查詢 www.a.com 的IP

### DNS Server 使用的埠號為 53 ，使用的協定為 UDP