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
root@localhost bin]# ./curl -V
curl 7.61.0-DEV (x86_64-unknown-linux-gnu) libcurl/7.61.0-DEV OpenSSL/1.0.2k zlib/1.2.7
Release-Date: [unreleased]
Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz UnixSockets HTTPS-proxy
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
### Test the results of 1 and 2
The time consumed by DNS will affect the download time. For small files, there is no limit to speed.

### test 3
The modified code is free to control the starting point of limiting speed.
Set the ttfb as the starting point of the speed limit.
### curl/curl version
```
root@localhost bin]# ./curl -V
curl 7.61.0-DEV (x86_64-unknown-linux-gnu) libcurl/7.61.0-DEV OpenSSL/1.0.2k zlib/1.2.7
Release-Date: [unreleased]
Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz UnixSockets HTTPS-proxy
```
```
 ./curl -w @curl-format.txt www.liupeidong_1.com/app/test.tar -O --limit-rate 5M --limit-rate-start-point ttfb
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 8480k  100 8480k    0     0  2685k      0  0:00:03  0:00:03 --:--:-- 2685k
------------------------------------------
namelookup: 1.516883
time_connect: 1.517217
time_appconnect: 0.000000
time_starttransfer: 1.517883
------------------------------------------
time_total: 3.158309
```
Real downloading file time：time_total - time_starttransfer = 1.64 s

For me, the speed limit should start from ttfb.Only in this way can we limit the payload more accurately.

But maybe other people have different needs.