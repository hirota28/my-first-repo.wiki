## ログイン
$ docker login

## Docker imageをpull
$ docker pull {IMAGE名:TAG名}

$ docker pull hello-world:latest

## Docker imageのリストを確認
$ docker images

## Docker imageからコンテナを作成（run）
### コンテナ作成(run)⇨コンテナをexit

$ docker run {image名}

$ docker run hello-world

### コンテナを出ずにコンテナ内に入る

$ docker run -it {IMAGE名:TAG名} {コマンド}

$ docker run -it hello-world bash
## コンテナの一覧
$ docker ps -a