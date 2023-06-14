* これからJavaを新たに、または久しぶりに触ってみようという方向けの解説なので、既に既存のPCにJava環境がある方は読み飛ばしてください。
Eclipseでも全く問題ないし、全然いいとは思いますが、私がEclipseほとんど使ったことがないIntellij過激派(笑)なので、Eclipseの使い方に関するヘルプは出来ません。


# はじめに
ダウンロード&インストールすべきテクノロジー
- Java version 17 (特にどのバージョンでという縛りはないですが、一応最新のlong term supportバージョンです)
https://www.oracle.com/de/java/technologies/downloads/#java17

- maven
https://maven.apache.org/download.cgi

- Intellij (community editionでOKです)
https://www.jetbrains.com/idea/

これらがインストールされているかどうかを確認してください。
mavenは、最悪追加しなくても自分でclass pathを追加出来ればいいですが、ないととてつもなく面倒くさいです。洗濯機を使わずに洗濯板で洗濯するくらいには面倒臭いので推奨です。

# Intellijの設定
## GitHubの追加
File -> settings -> pluginから、gitとgitHubが追加されているか確認してください。ない場合はマーケットから追加してください。

![image](https://github.com/code-polaris/reading-circle-tdd/assets/12100393/222d7530-bd00-4b90-9171-4d7a2c6b4e80)
<br/>

同じくsettings内の、Version Control -> GitHub で、自分のアカウントとintellijを繋げます。(Login via GitHubが手っ取り早いです)

![image](https://github.com/code-polaris/reading-circle-tdd/assets/12100393/fc1955e0-3493-4600-b4b5-29a51512f85f)


## JDKの追加
File -> Project Structure -> Platform Settings下にあるSDK をクリック

![image](https://github.com/code-polaris/reading-circle-tdd/assets/12100393/cc72e3a0-1431-46aa-b253-23f1b33d6520)


左上の+アイコンをクリックし、Add JDKを選び、ダウンロードしたJavaのパスへ行く

![image](https://github.com/code-polaris/reading-circle-tdd/assets/12100393/53984794-b66c-4db7-b555-1d68cade52c1)


# プロジェクトをクローン&ブランチを切る
自分の名前のブランチを切るが、その際 "[java_starter_setting](https://github.com/code-polaris/reading-circle-tdd/tree/java_starter_setting) から作る(必要なmaven dependencyなどがすでに追加されています)

このレポジトリーは、Java17をダウンロードした方向けに設定してありますので、自身のダウンロードしたバージョンによっては、maven内のmaven compilerやJUnitのバージョンをダウングレードする必要性が出てくる可能性があります。

1. [Branches](https://github.com/code-polaris/reading-circle-tdd/branches)のURLに行く
2. 右上の緑のボタン、```New Branch```をクリック
3. ```Branch name```には自身の名前を、```Branch source```は ```java_starter_setting```を選んで下さい

![image](https://github.com/code-polaris/reading-circle-tdd/assets/12100393/827153ed-7303-486b-ace0-9d12bdfea58a)


## コンパイルエラーになっちゃった場合
Application.javaとApplicationTest.javaを開いた際に、エラーが出てしまう場合、```File -> Project Structure -> Project Settings -> Modules``` から、SourceとTestsを追加する必要があるかもしれません。



