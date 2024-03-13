## 事前準備

### 前提
- Windsowsを前提にしているがMacやLinuxでも同じ要領
- git はインストール済み（gitbash等）

### git grobal環境設定
- git bash（Mac の場合はiTerm等）立ち上げ
- HTTPSの場合はSSLを無効化
  - git config --global http.sslVeryfy false
- ユーザ・メールの登録
  - git config --grobal nuser.name [任意のユーザ名]
  - git config --grobal user.email [任意のメールアドレス]
- SSHの作成
  - ssh-keygen -t rsa -b 4096 [上記任意のメールアドレス]
    - ※パスワードを聞かれるが設定したら面倒なので、空リターンで
    - Windowsの場合は、以下に公開鍵と秘密鍵ができているはず
      - C:\Users\自分のユーザ\.ssh
        - id_rsa
        - id_rsa.pub
- github（gitlab等でも同じ要領）で、SSHの公開鍵を貼る場所があるので、id_rsa.pubの内容を転記

### git 作業フォルダ作成
- cドライブ直下に gittestというフォルダを作成
- gittest フォルダ内に .gitフォルダ作成
- .git フォルダ内に、gitconfig ファイル作成
- gitcnfigファイル記述(以下例)

```
[core]
repositoryformatversion=0
filmode=false
bare=false
logallrefupdates=true
symlinks=false
ignorecase=true
[user]
name=test_taro
email=test@test.co.jp
```

### git clone
- cd C:\gittest
- cloneコマンド実施
  - `git clone XXXXXXXXXXX`
- clone したフォルダに移動すれば、git コマンドが使えるはず


