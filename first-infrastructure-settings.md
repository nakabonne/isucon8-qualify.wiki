基本[この](https://zin-gonic.slack.com/archives/CBLSX6GKV/p1531123208000111)通りに行う

## 公開鍵登録

- [x] DONE


[参考](https://qiita.com/suthio/items/2760e4cff0e185fe2db9)

## dotfilesをclone

- [x] DONE

[参考](https://github.com/nakabonne/dotfiles-ubuntu)

## remote push

- [x] DONE

コードをこのリポジトリにpushする

## とりあえず実行

- [x] htopインストール
- [x] goプログラム実行
- [x] htop実行
- [x] ベンチ実行

## restart script

- [x] DONE

[これ](https://github.com/nakabonne/isucon7-qualify/blob/master/scripts/restart.sh)をいい感じに問題に合わせる

## alp install

- [ ] DONE

Ubuntuなら[これ](https://github.com/nakabonne/isucon7-qualify/blob/master/scripts/alp_install.sh)。CentOSなら以下

```sh
sudo yum install unzip
sudo yum install wget
wget https://github.com/tkuchiki/alp/releases/download/v0.3.1/alp_linux_amd64.zip
unzip alp_linux_amd64.zip
sudo mv alp /usr/local/bin/alp
sudo chown isucon /usr/local/bin/alp
```

## LogFormatをltsvに

- [ ] DONE

[これ](https://github.com/nakabonne/isucon7-qualify/commit/e3ec560ae2676272c9ee66fe65808c3e8ec81b08)をコピペ

## ログローテートスクリプト追加

- [ ] DONE

[これ](https://github.com/nakabonne/isucon7-qualify/blob/master/scripts/rotate_alplog.sh)をコピペ

## スロークエリログ仕込む

- [ ] DONE

[これ](https://github.com/nakabonne/isucon7-qualify/blob/master/Makefile#L21)を参考にする。スロークエリログファイル名だけは変更

## 自動起動設定

- [x] DONE

再起動に備えて設定する

```
systemctl enable Goのサービス名.service
systemctl disable 最初に起動してるサービス名.service
```

## pprof仕込む（任意）

- [x] DONE

[これ](https://github.com/nakabonne/isucon7-qualify/commit/2b8f8d89a028dedc7bb30f1c34d4ddf4e358cabd)をコピペ