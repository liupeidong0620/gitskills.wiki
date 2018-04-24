# curl.bin.rel

### 目录树结构
```
.
├── README.md
├── curl_32
│   ├── curl_32
│   └── libcurl.so.4.5.0-7.60.1-32
└── curl_64
    ├── curl_64
    └── libcurl.so.4.5.0-7.60.1-64
```

### 版本信息
* 64位
```
curl 7.60.1-DEV (x86_64-pc-linux-gnu) libcurl/7.60.1-DEV OpenSSL/1.0.2m zlib/1.2.3 c-ares/1.12.0
Release-Date: [unreleased]
Protocols: dict file ftp ftps gopher http https imap imaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS IPv6 Largefile NTLM NTLM_WB SSL libz TLS-SRP UnixSockets HTTPS-proxy
```
* 32位
```
curl 7.60.1-DEV (i686-pc-linux-gnu) libcurl/7.60.1-DEV OpenSSL/1.0.2m zlib/1.2.3 c-ares/1.12.0
Release-Date: [unreleased]
Protocols: dict file ftp ftps gopher http https imap imaps pop3 pop3s rtsp smb smbs smtp smtps telnet tftp
Features: AsynchDNS Largefile NTLM NTLM_WB SSL libz TLS-SRP UnixSockets HTTPS-proxy
```

### 依赖动态库
* OpenSSL版本>=1.0.2m
* c-ares版本>=1.12.0
* zlib版本>=1.2.3

### 依赖libcurl库软连接

* 64位软连接情况
```
lrwxrwxrwx. 1 root root     26 4月  24 18:04 libcurl.so -> libcurl.so.4.5.0-7.60.1-64
lrwxrwxrwx. 1 root root     26 4月  24 18:04 libcurl.so.4 -> libcurl.so.4.5.0-7.60.1-64
-rwxr-xr-x. 1 root root 556320 4月  24 18:03 libcurl.so.4.5.0-7.60.1-64
```
* 32位软连接情况
```
lrwxrwxrwx 1 liupeidong liupeidong     26 04-24 16:38 libcurl.so -> libcurl.so.4.5.0-7.60.1-32
lrwxrwxrwx 1 liupeidong liupeidong     26 04-24 16:38 libcurl.so.4 -> libcurl.so.4.5.0-7.60.1-32
-rwxr-xr-x 1 liupeidong liupeidong 474394 04-24 16:37 libcurl.so.4.5.0-7.60.1-32
```