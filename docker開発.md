# ゴール
rubyのイメージを作成
ruby + mysqlのコンテナを起動

# 実装
## yaml、データベースの書き方
https://zenn.dev/yuma_ito_bd/scraps/1adb89dfe0661c

```
version: "3.9"
services:
  db:
    image: mysql:8.0
    volumes:
      - mysql-data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: 任意
      MYSQL_DATABASE: 任意
      MYSQL_USER: 任意
      MYSQL_PASSWORD: 任意
    ports:
      - "3306:3306"
  web:
    build: .
    command: bash -c "rm -f tmp/pids/server.pid && bundle exec rails s -p 3000 -b '0.0.0.0'"
    volumes:
      - .:/app
    ports:
      - "3000:3000"
    depends_on:
      - db
volumes:
  mysql-data: null
```

# タスク
- [ ] コンテナの永続化