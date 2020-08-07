## Node.js インストール

```bash
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash && \
    export NVM_DIR="$HOME/.nvm"; \
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"; \
    nvm install v12.16.3  # Node.jsのバージョンは適宜変更してください
```

### 注意点
ここでインストールしたNode.jsのバージョンはCodeDeploy用`finish_install.sh`の変数`NODEJS_VER`にも設定


## Apache, php-fpmの設定変更
ssh接続して手動で実行します。

`AllowOverride` など値を適宜変更
変更後、再起動

```bash
$ systemctl restart httpd
```

PHP-FPMも必要に応じて設定変更してください。

PHP設定ファイルの場所は、`/etc/opt/remi/php73/`

変更後、再起動

```bash
$ systemctl restart php73-php-fpm
```


### Laravelの場合の修正手順

`/etc/httpd/conf.modules.d/00-mpm.conf` を編集し、Event MPM に変更する。

#### `/etc/httpd/conf.d/welcome.conf`

中身をすべてコメントアウトする。

#### `/etc/httpd/conf/httpd.conf`

① `<Directory /var/www/html>` 内のOptionsを下記に修正する。

```
Options Indexes FollowSymLinks MultiViews
```

②  `<Directory /var/www/html>` 内で、`AllowOverride All` へ変更する


③ `ServerName localhost:80` を追加する


#### `/etc/opt/remi/php73/php-fpm.d/www.conf`
* proxy urlではなく、ソケット接続に変更する（/var/run/php-fpm.sock）
* owner を ec2-user, group を apacheに変更する
* max_childrensなどの値もチューニングする

変更後、php-fpmを再起動し、/var/run/php-fpm.sock の所有者をec2-user:apache に変更する

#### `/etc/httpd/conf/httpd.conf`

一番下でよいので、下記を追加する

```
<FilesMatch \.php$>
    SetHandler "proxy:unix:/var/run/php-fpm.sock|fcgi://localhost"
</FilesMatch>
```

修正後、httpdを再起動する