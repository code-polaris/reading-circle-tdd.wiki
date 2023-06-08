VSCodeを使っている方、Git Bashのコマンドよくわからんという方はこちらをご覧ください。<br>
※この説明書の中にある{XXX}は変数です{}。の中身はその時に応じた値を設定してください。

# はじめに
下記のサイトからGitをインストールする。<br>
https://git-scm.com/downloads<br>
※Gitインストール手順は下記のサイトをご覧ください。<br>
https://sukkiri.jp/technologies/devtools/git/git_win.html<br>

持っていない方はVSCodeを下記サイトからインストールして下さい。<br>
https://code.visualstudio.com/download<br>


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
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/6f08c99d-4db3-4608-8eac-90d454cf7036)<br>

# RepositoryをVSCodeにCloneする
## ソースコード管理用のフォルダを作成
Repositoryからcloneしたソースコードを格納する場所を自分のローカルPCに作ります。<br>
場所はどこでも大丈夫ですが、ここではPC>documentの中にCodePolarisというフォルダを作り、その中に`reading-cicle-tdd`というフォルダを新規作成します。
<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/0b85ff62-fd77-4711-8509-3deab0e4a994)
<br>
ここにこの勉強会で使う[Repository](https://github.com/code-polaris/reading-circle-tdd)のソースコードをCloneします。<br>

[この勉強会で使用するRepository](https://github.com/code-polaris/reading-circle-tdd)にアクセスして、
Codeのボタンをクリックして、RepositoryのURLをコピー
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/f441effa-a273-4ed6-8cac-a48ec9846a5b)<br>

VSCodeのターミナルで`git clone {cloneしたいbranchのURL}`　←コピーしたURLを設定　を実行

## ワークスペースをcloneしたRepositoryに変更
CloneしたrepositoryにVSCodeのワークスペースを変更します。<br>
File>Open Floder を選択
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/ac63d51b-36db-4f4a-b344-251cfee1cbaf)<br>

そうすると、作成したフォルダの中にreading-circlr-tddというフォルダができているので、これを選択します（これがrepositoryからcloneしたソースコードが入ってるフォルダです）<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/80896175-4d62-4775-af87-95a74d782a02)><br>

フォルダを選択するとVSCodeのワークスペースが切り替わります。<br>

また、この操作はターミナルのコマンドで`cd {切替先ディレクトリのパス}`を実行しても同じ結果になります。

## usernameとuseremailを設定
Repositoryにソースコードをコミットするときに使用する名前とメアドを設定<br>
`git config --global user.name {設定したいユーザー名}`<br>
`git config --global user.email {設定したいメールアドレス}`<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/69d94ef2-ccc6-4367-a781-552df7ace01c)<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/f3d1e770-38c1-4115-aa90-42b30a6c13da)<br>

このRepositoryを使う時専用の名前を設定したい！という場合は`global`の部分を`local`に変えてください。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/9ade5981-d40a-4c67-afb9-11c1d8d30520)<br>

# branchの作成
(repositoryのページ)[https://github.com/code-polaris/reading-circle-tdd]にアクセス<br>

branchを選択
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/cc9e5e6a-9834-495e-921e-e623b6aed8a2)<br>

branch名を入力（branch戦略に従い、自分の名前で作ります）。branch sourceはmainのままでOkです。<br>
Create branchでbranch作成<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/abe4e4af-9b67-4421-93e2-224353963b85)
branchができました。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/b6772be8-9696-4011-bce5-bc8c95795631)<br>
このGitHub上に作成されているbranchがremote branchです。このremote branchをVSCodeから取得してローカルで作業できるようにします。<br>

## VSCodeから作成したbranchを取得する
VSCodeのターミナルから`git fetch`を実行してremote branchを取得します。<br>
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/55e952e0-8050-4592-b192-2f7a5ae3763d)
[new branch]の所にさきほど作成したremote branchがでてきました。

## remote branchを基にローカルの作業ブランチを作成&切替
VSCodeの左下には現在いるbranchが表示されています。今はmainブランチにいます。<br>
このままここで作業してしまうとmain branch（全員で共有する完璧なソースコードしか入っていてはいけない）がめちゃくちゃになってしまうので、自分の作業ブランチを作って切り替えます。（ここで自分がいるブランチを確認するようにして下さい）<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/e55e4e17-0126-4130-a2f0-d5806b0226f3)<br>

赤枠のブランチ名、`main`の箇所をクリックします。そうするとVSCodeの画面上中央にブランチの切替先候補がこんな感じで表示されるので、先ほど作成した自分のremote branchを選択してください。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/e20f773d-f866-45b9-9058-5a04524e8640)<br>

無事に切り替わりました。これで作成したremote branchをベースにローカルの作業ブランチの作成、ブランチの切り替えができました。<br>
ここでの変更はcommit→Push→コードレビュー後にmainにmergeされない限りは他の人の作業環境から隔離されているので、好きに開発して下さい。
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/e3dd1bde-5cac-40ed-8c21-4cae9ef4ffd8)<br>

ちなみに、この作業ブランチ作成&切り替えはコマンドだと`git checkout -b {切り替えたいブランチ名}`になるので、コマンドでやりたい方はVSCodeのターミナルでこんな風に書いて実行して下さい。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/b60ab4bc-78b8-4bef-9e9b-9ec5f8a0ad54)<br>

# 作業に入る前に(main branchをpull)
main branchと自分の作業branchとのconflictを避けるためにmain branchをpullして、一旦main branchの最新の状態を取得します。<br>
赤枠のソース管理アイコンを選択>黄色矢印の三点リーダーを選択> Pull, Push > Pull from...を選択<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/ba474db3-e788-4212-b03f-95cf7c9ad2d3)<br>
VSCodeの上中央にPullする候補のbranchが出てくるので、origin/mainを選択<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/54b2a648-2417-4c23-81cd-722210215ced)<br>

これでmain branchのpullができます。
他の人と変更が被らないように、できるだけこまめにmain branchからpullしてください。<br>
コマンドでは、`git pull origin{pullしたいburanch名}`でできるので、`git pull origin main`を実行して下さい。<br>
特にcommit前、Push前はmain branchの内容を取得してconflictが起きないようにしましょう。

## コミット（一時保存）
### ステージング（コミット準備）
色々変更を加えて、一時保存したい！というときは今のlocal branchの作業内容を一旦remote branchにcommitします。<br>
VSCodeの左メニューからソース管理アイコンを選択します。（変更があるとこんな風に1とか数字が出ます。これは変更の数です）<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/0c3725a0-b5b0-4e38-9241-301b02507bfc)<br>
Changesの下に変更を加えたファイルが表示されます。ファイルをクリックすると変更箇所が見えるので、意図通りの変更になってるかチェックします。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/cb26fe47-d18d-448d-a200-f175f190555a)<br>
問題無ければ、黄色矢印で示されている+ボタンを押下してステージ（コミットする為の準備）します。Commitしたいものだけをステージするようにして下さい。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/caa4e170-2d41-4539-b3eb-fd7d3ecee336)<br>
そうすると、Staged Changesにファイルが移動します。「やっぱcommitするのやめるわ！」という場合は-ボタンを押下してunstageしてください。
![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/c5c19d8f-953e-4326-9e9e-4f15289d172e)

コマンドでやる場合：
特定のファイルのみステージする場合は`git add {file_name}`でステージできます。<br>
複数ある場合はfile nameをスペースで区切って下さい。<br>
全部の変更をステージする場合は、`git add .`を実行して下さい。<br>
特定のファイルのステージングを解除する際は、`git restore --staged {file_name}`<br>
全部の変更のステージングを解除する際は、`git restore --staged .`

では変更対象をステージしたところで、コミットします。こんな感じでコミットメッセージを書いて、✓Commitボタンを押下します。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/22189104-2304-423f-a696-2a111845cab4)<br>
コミットメッセージはどんな変更をしたのかわかりやすいメッセージがよいです。<br>

ちなみにcommitをコマンドでやる場合は、以下をターミナルで実行して下さい。<br>
`git commit -m {コミットメッセージ}`

## Push&Pull Request作成（コードレビュー依頼をするとき：これは月1集まったときにやりましょう/慣れてる人はその月の分の章が終わったらPushしてPR出してもよいです）
コミットすると、こんな感じでコミットボタンのテキストがSync Changesに変わります。<br>
もうこのbranchに対してこれ以上変更はしない！というときは、Sync Changesを押下すると、コミットしたローカルの作業ブランチの内容がremote branchに同期されます。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/4ecea678-6707-4436-a99e-92815a3611ca)<br>
まだあとで色々変更加えたいわ～という場合は無視して、これ以上変更するものがなくなるまでcommitしていって大丈夫です。

remote branchにcommitをpushしますよ、というメッセージが出てくるので、OKを選択<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/282f8f6d-ebcb-43c0-bca2-b3edaa065fc1)<br>

初回だとGitHubアカウントのAuthentificationが求められるかもなので、認証してください。<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/3d96ce16-d3b6-43e8-bc64-111a82b57457)<br>

Pushをコマンドでやる場合は、以下をターミナルで実行して下さい。
`git push origin {pushするbranch名}`

[repositoryのページ](https://github.com/code-polaris/reading-circle-tdd)に行くと、こんな感じでPull Requestを作成しますか？と出てくるので、comapre and pull requestを選択<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/d2430113-5339-4a24-bddd-e7dd3665ce7b)<br>

### Reviewerを設定
どんな変更を加えたかを書きます。
Reviewers > 設定ボタンの箇所でコードをレビューしてもらう人を設定します。<br>
※特にこの人に見てもらいたいというのがなければ、以下のメンバーを適当にレビュアーに指定してください（書いてある言語以外もでもOKです）。
C# →yuriemori
Java →しのさん(shino51)
Python →kalenさん(kalen573)　

を設定して頂ければ
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/30a67a29-c003-44c2-a79d-498e6c08c50a)<br>

設定が完了したらCreate pull requestを押下します。これでコードレビュー依頼完了です。おめでとう！<br>
<br>![image](https://github.com/code-polaris/reading-circle-tdd/assets/60845198/3b334cab-5243-450b-be46-43d2cbea1707)<br>















