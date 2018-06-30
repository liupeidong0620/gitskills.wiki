### Download file size
```
[root@localhost app]# du -sh test.tar
8.3M	test.tar
```
### -w @curl-format.txt
```
------------------------------------------\n
namelookup: %{time_namelookup}\n
time_connect: %{time_connect}\n
time_appconnect: %{time_appconnect}\n
time_starttransfer: %{time_starttransfer}\n
------------------------------------------\n
time_total: %{time_total}\n
```
### curl/libcurl version
```
[root@localhost bin]# curl -V
curl 7.29.0 (x86_64-redhat-linux-gnu) libcurl/7.60.0 OpenSSL/1.0.2k zlib/1.2.7 c-ares/1.10.0
Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz unix-sockets
```
### test 1
```
./curl -w @curl-format.txt www.liupeidong_1.com/app/test.tar -O --limit-rate 5M
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 8480k  100 8480k    0     0  5170k      0  0:00:01  0:00:01 --:--:-- 5167k
------------------------------------------
namelookup: 1.068491
time_connect: 1.068751
time_appconnect: 0.000000
time_starttransfer: 1.069587
------------------------------------------
time_total: 1.640476
```
Real downloading file time：time_total - time_starttransfer = 0.57 s
### test 2
```
./curl -w @curl-format.txt www.liupeidong_1.com/app/test.tar -O --limit-rate 5M
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 8480k  100 8480k    0     0  5170k      0  0:00:01  0:00:01 --:--:-- 5170k
------------------------------------------
namelookup: 1.467343
time_connect: 1.467743
time_appconnect: 0.000000
time_starttransfer: 1.468136
------------------------------------------
time_total: 1.640941
```
Real downloading file time：time_total - time_starttransfer = 0.17 s

### test 3

### curl/curl version
```
[root@localhost bin]# curl -V
curl 7.29.0 (x86_64-redhat-linux-gnu) libcurl/7.60.0 OpenSSL/1.0.2k zlib/1.2.7 c-ares/1.10.0
Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz unix-sockets
```
```
./curl -w @curl-format.txt www.liupeidong_1.com/app/test.tar -O --limit-rate 5M --limit-rate-start-point ttfb
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0send_speed_start ttfb
recv_speed_start ttfb
100 8480k  100 8480k    0     0  2722k      0  0:00:03  0:00:03 --:--:-- 2722k
------------------------------------------
namelookup: 1.474008
time_connect: 1.474325
time_appconnect: 0.000000
time_starttransfer: 1.475130
------------------------------------------
time_total: 3.115544
```
Real downloading file time：time_total - time_starttransfer = 1.64 s