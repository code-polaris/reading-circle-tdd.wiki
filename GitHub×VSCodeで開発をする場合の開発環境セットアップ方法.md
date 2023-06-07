VSCodeを使っている方、Git Bashのコマンドよくわからんという方はこちらをご覧ください。

#　はじめに
下記のサイトからGitをインストールする。
https://git-scm.com/downloads
※Gitインストール手順は下記のサイトをご覧ください。
https://sukkiri.jp/technologies/devtools/git/git_win.html

持っていない方はVSCodeを下記サイトからインストールして下さい。
https://code.visualstudio.com/download

## VSCodeにGit関連の拡張機能を追加
[Git Lens](https://gitlens.amod.io/)
コードへの変更履歴をインラインで表示してくれる
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/59c94b48-cad1-48ec-a566-c4de1368e1ba)
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/c2de0686-5011-4ead-a8a3-6338bf5f40db)
<br>

[Git History](https://github.com/DonJayamanne/gitHistoryVSCode/blob/master/README.md)
Gitのコミット履歴とかを表示してくれる
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/c84af318-b80d-4693-a955-8a4e1cbb4f7f)
<br>

VSCodeに拡張機能を入れるには、左メニューの下記赤枠のアイコンをクリックして
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/8e61029b-f95b-48f6-923b-a823f5675011)
<br>
ここで追加したい拡張機能を入力して
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/6c58cfba-73e7-4ae2-b752-8a5216198b21)
<br>
Installを選択して、VSCodeを再起動すると拡張機能が入ります。
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/1469ff1c-4a75-4ecf-a57b-26e648250b49)
<br>
拡張機能のアイコンから追加した拡張機能も表示されます。

## Gitがインストールできてるかチェック
Gitのインストール、拡張機能の追加ができたらGitがちゃんと使えるようになっているかチェックします。
VSCodeのTerminal>New Terminalでターミナルを開いて、
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/1021672d-377a-40b5-81e8-baac48ecaa68)

`git -v`のコマンドを実行してgitのバージョンが返ってきたらOKです。
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/6f08c99d-4db3-4608-8eac-90d454cf7036)


## usernameとuseremailを設定
ソースコードをコミットするときに使用する名前とメアドを設定
`git config --global user.name {設定したいユーザー名}`
'git config --global user.email {設定したいメールアドレス}'
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/69d94ef2-ccc6-4367-a781-552df7ace01c)
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/f3d1e770-38c1-4115-aa90-42b30a6c13da)

このRepositoryを使う時専用の名前を設定したい！という場合は`global`の部分を`local`に変えてください。

# RepositoryをVSCodeにCloneする
## ソースコード管理用のフォルダを作成
Repositoryからcloneしたソースコードを格納する場所を自分のローカルPCに作ります。
場所はどこでも大丈夫ですが、ここではPC>documentの中にCodePolarisというフォルダを作り、その中に`reading-cicle-tdd`というフォルダを新規作成します。
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/0b85ff62-fd77-4711-8509-3deab0e4a994)
ここにこの勉強会で使う[Repository](https://github.com/code-polaris/reading-circle-tdd)のソースコードをCloneします。

[この勉強会で使用するRepository](https://github.com/code-polaris/reading-circle-tdd)にアクセスして、
Codeのボタンをクリックして、RepositoryのURLをコピー
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/f441effa-a273-4ed6-8cac-a48ec9846a5b)

VSCodeのターミナルで`git clone {cloneしたいbranchのURL}`　←コピーしたURLを設定　を実行
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/9ade5981-d40a-4c67-afb9-11c1d8d30520)







