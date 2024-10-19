## 0. git管理する
- https://qiita.com/tamorieeeen/items/c24f8285448b607b12dd
- [https://isucon-workshop.trap.show/text/chapter-3/0-Github.html#:~:text=TIP-,du%20-d%201%20-h,-というコマンドを](https://isucon-workshop.trap.show/text/chapter-3/0-Github.html#:~:text=TIP-,du%20-d%201%20-h,-%E3%81%A8%E3%81%84%E3%81%86%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%82%92)
- https://github.com/Kaito1290/private-isu/blob/main/.gitignore

## 1. benchmarkを回してみる
以下の手順に沿って、benchmarkを回す
- https://github.com/catatsuy/private-isu?tab=readme-ov-file#ami
```bash
$ sudo su - isucon
$ /home/isucon/private_isu.git/benchmarker/bin/benchmarker -u /home/isucon/private_isu.git/benchmarker/userdata -t http://<target IP>
```

## 2. ログの設定をする
### mysqlの設定
- https://github.com/Kaito1290/private-isu/blob/main/etc/mysql/mysql.conf.d/mysql.cnf#L6-L14

### nginxの設定
- https://github.com/Kaito1290/private-isu/blob/main/etc/nginx/nginx.conf#L40-L50

## 3. 各種ログの整形に必要なコマンドをインストールする
### alpコマンド
https://github.com/isucon-2023-11-25-ajax-joins-react/secret_sauce/blob/main/script/install_alp.sh

### pt-query-digestコマンド
https://github.com/isucon-2023-11-25-ajax-joins-react/secret_sauce/blob/main/script/install_pt-query-digest.sh

## 4. rotateした上でbenchをもう一回回す
bench回してる最中は、htopコマンドで見てた方がいいかも。
mysqlはreloadでよかったかも。
- https://github.com/isucon-2023-11-25-ajax-joins-react/secret_sauce/blob/main/script/rotate-nginx-log.sh
- https://github.com/isucon-2023-11-25-ajax-joins-react/secret_sauce/blob/main/script/rotate-slow-query-log.sh

## 5. ログを各種コマンドで整形しながら見る
### alpの例
```bash
$ cat /var/log/nginx/access.log | alp json -m '/image/[0-9]+\.jpg,/posts/[0-9]+'
```

### pt-query-digestの例
```bash
$ pt-query-digest /var/log/mysql/mysql-slow.log
```

## 6. パフォーマンスチューニングしてみる
- まずはindex貼ってみる。