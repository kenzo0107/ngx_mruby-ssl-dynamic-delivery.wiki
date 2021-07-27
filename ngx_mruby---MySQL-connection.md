ngx_mruby で MySQL 接続を実施します。

Userdata に接続情報を渡し、再利用する。

```
mysql = MySQL::Database.new(db_host, db_user, db_pass, db_name)

if mysql != nil then
	Userdata.new("mysql_#{Process.pid}").mysql_connection = mysql
end
```

* mysql.rb

```
mysql.execute('select * from certs') do |row, fields|
    puts fields # ["id", "domain", "ssl_crt_key", "crt", ...]
    puts row # [1, "localhost", "-----BEGIN RSA PRIVATE KEY-----...", "-----BEGIN CERTIFICATE-----...", ...]
end
```

※ alpine で mattn/mruby-mysql 使用するには `apk add mariadb-connector-c-dev` が必要です。
※ build_config.rb で `conf.gem :github => 'mattn/mruby-mysql'` の設定をしている。


## 懸念点

Nginx のスケールアウト時に DB のコネクション数が増え、制限に当たる可能性もあるので
`mruby_init_worker` で mysql コネクション貼るのは懸念がある。

複雑なクエリを利用しないのであれば DynamoDB を利用する方がパフォーマンスが良さそう。

だが、 ngx_mruby で aws-sdk gem は利用できない為、 API Gateway + Lambda でエンドポイントを [mattn/mruby-curl](https://github.com/mattn/mruby-curl) 叩く方式が良さそう。