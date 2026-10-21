
# nginx


## launch

```
sudo systemctl start nginx
```

```
sudo systemctl enable nginx
```


## launch re

```
sudo systemctl restart nginx
```


## sakura vps の場合

パケットフィルター に `web` を追加する


## conf file

```
/etc/nginx/nginx.conf
```


## nginx.conf の内容 check

```
sudo nginx -t
```


## setting の反映

```
sudo systemctl reload nginx
```


## 自動起動 の設定

```
sudo systemctl enable nginx
```


## ref

https://kinsta.com/jp/knowledgebase/install-nginx/

https://qiita.com/riita10069/items/5d36dfeb756e3b6c4978


