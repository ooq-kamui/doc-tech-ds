
# ssl crt, install at nginx


## nginx conf file

- file ( default ) : `/etc/nginx/nginx.conf`
- comment : `#`
- setting key
  - `ssl_certificate`
  - `ssl_certificate_key`


## file download

- サーバー証明書
  - web console から dl
- 中間 CA 証明書
  - https://jprs.jp/pubcert/info/intermediate/ から dl
- クロスルート証明書
  - https://jprs.jp/pubcert/info/intermediate/ から dl


## crt file ( 証明書 ) 設置

### 証明書 file ( 上記の3つ ) を連結

```
cat server.crt JPRS_DV_RSA_CA_2024_G1_PEM.cer tlsrsarootca2024cross-pem.cer > svr-combined.crt
```

### 連結した crt file を 移動

```
mv svr.crt /etc/nginx/ssl/svr.crt
```

### config setting

nginx.conf
```
    :
    ssl_certificate     /etc/nginx/ssl/svr.crt;
    :
```


## key file の設置

### key file の設置

```
mv svr.key /etc/nginx/ssl/svr.key
```

### config setting

nginx.conf
```
    :
    ssl_certificate_key /etc/nginx/ssl/svr.key;
    :
```


## SSL/TLS の setting

nginx.conf
```
listen      443 ssl;
server_name www.example.jp;
#ssl on;
ssl_certificate     /etc/nginx/ssl/svr.crt;
ssl_certificate_key /etc/nginx/ssl/svr.key;
ssl_session_timeout 5m;
# ssl_protocols       TLSv1;
```

補足

```
# 443                  : ポート番号
# ssl                  : https の指定です。1.0.4 版以前では省いてください
# www.example.jp       : 証明書の コモン ネーム ( CN ) の値

# ssl on;              : https の古い指定です
#                        1.0.4 版以前ではコメント⽂字 ( # ) を外してください

# ssl_protocols TLSv1; : プロトコルの古い指定
#                          1.5.4 版以降では, 指定は不要
#                          1.5.3 版以前ではコメント # を外す
#                          1.0.12 以降の 1.0 系 および
#                          1.1.13 以降の 1.1 系 では
#                          `TLSv1.1 TLSv1.2` を追加で指定し, `TLS1.1/TLS1.2` を有効にできます
#                          1.13.0 以降では, OpenSSL のバージョンなどによっては,
#                          `TLSv1.3` を追加で指定できることがあります
#                        セキュリティホールとなるため `SSLv2` は指定しない
# 
# その他の 注意
# - 1.7.3 より古い nginx では, 鍵ペアを パス フレーズ で保護できません  
# - 鍵ペアのファイルは, 持ち主以外には 読み書きできない dir に 置くことを推奨
```



## nginx 再起動

```
sudo nginx -s reload
```

or

```
sudo systemctl restart nginx
```


