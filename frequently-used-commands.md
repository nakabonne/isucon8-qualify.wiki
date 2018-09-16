### syslogを見る
```
$ sudo journalctl -e -u {サービス名}
```

### リポジトリの変更を適用

```
$ make restart
```

### alpによるプロファイリング

```
$ make file~/alp/{ログファイル名} alp
```

### ログローテート
```
$ make rotate
```

### スロークエリログを吐かせる
```
$ make set-slow-log
```

### スロークエリをソートして見る

```
$ make mysqldumpslow
```