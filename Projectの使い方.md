# Projectの基本的な使い方
Projectの基本については [ここ](https://docs.github.com/ja/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)を参照

Projectは、Issueチケットを管理する為のボードです。タスクの進捗状況などを可視化し、管理しやすくします。

## 進捗ボード

[進捗ボード](https://github.com/orgs/code-polaris/projects/3)はこんな感じです

<img width="50%" alt="進捗ボード" src="https://github.com/code-polaris/reading-circle-tdd/assets/12100393/78314242-4eda-4e48-b8de-326477743147" />


* Todo -> まだ開始されていないチケット
* In Progress -> 誰かがもうやり始めたチケット
* Done -> 完了したチケット

## Project経由でのIssueの作り方

* Todoの下にある```+ Add item``` をクリックし、タイトルを入力
<img width="50%" alt="add-item" src="https://github.com/code-polaris/reading-circle-tdd/assets/12100393/6d38733c-632a-4eda-994a-2bd5a0cb0792" />

* Draftとしてチケットが現れるので、```... ```をクリックし、```Convert to issue``` を選ぶ
<img width="30%" alt="convert-to-issue" src="https://github.com/code-polaris/reading-circle-tdd/assets/12100393/1c407f5f-3078-4c38-a967-64f6f25bb1a7" />


* repositoryはreading-circle-tddを選択

* Issueになったので、Issueを開き、Descriptionの追加やIterationの変更などを行う

# この輪読会での使い方

* 基本的に、代表者以外の参加者がこのボードを触ることはありません。ですが、チケットの確認の際などにこの進捗ボードからIssueの確認をすると分かりやすいかなと思います。
* 月ごとに３章ぐらい進めて月1で集まるスタイルなのでIteraionは月単位で設定します
* 各章で詰まったりわからなくなったりしたらその章のIssueを開き、そこのコメント欄でコミュニケーションしましょう
* 月一回の集まりの際、以下のことを代表者が行います
  * 今Iteration のIssueをクローズする(ステータスをDoneにする)
  * 次のIterationで進める予定のTDDの各章のタスクを作ってissueにconvertする
  * 次のIterationを作る(もう作られている場合はスキップする)　
  * Issueに次のIterationを含める
  * 新しいIterationを開始する