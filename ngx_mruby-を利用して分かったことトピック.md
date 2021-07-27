## Findings

* mruby_init_worker で `Nginx.echo` は使用できない。
* `Nginx.echo` は 200 OK を返す。
  * ブラウザでアクセスすると `Nginx.echo` で出力する文字列が表示されていることがわかる。
  * その後、 500 error がある場合でも 200 OK を一旦返してしまう。
* デバッグ等で出力したい場合は logger を使おう！
  - `Nginx.errlogger Nginx::LOG_INFO, "foo"`
  - ssl_handler 内では `Nginx::SSL.errlogger Nginx::LOG_NOTICE, "foo"`
* [通常の ruby の gem](rubygems.org) は利用できない。
* mruby ファイルで外部ファイルの呼び出しはできない
  - データの受け渡しは Userdata を利用する
  - テストファイルも分離できない