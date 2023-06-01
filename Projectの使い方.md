# Projectの基本的な使い方
Projectの基本については [ここ](https://docs.github.com/ja/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)を参照

Projectは、Issueチケットを管理する為のボードです。タスクの進捗状況などを可視化し、管理しやすくします。
iterationごとにボードを確認でき

進捗ボードはこんな感じです

<img width="50%" alt="進捗ボード" src="https://github.com/code-polaris/reading-circle-tdd/assets/12100393/78314242-4eda-4e48-b8de-326477743147" />


* Todo -> まだ開始されていないチケット
* In Progress -> 誰かがもうやり始めたチケット
* Done -> 完了したチケット


# この輪読会での使い方
* 基本的に、代表者以外の参加者がこのボードを触ることはありません。ですが、チケットの確認の際などにこの進捗ボードからIssueの確認をすると分かりやすいかなと思います。
* 月ごとに３章ぐらい進めて月1で集まるスタイルなのでIteraionは月単位で設定します
* 月一回の集まりの際、以下のことを代表者が行います
  * 今Iteration のIssueをクローズする(ステータスをDoneにする)
  * 次のIterationで進める予定のTDDの各章のタスクを作ってissueにconvertする
  * 次のIterationを作る(もう作られている場合はスキップする)　
  * Issueに次のIterationを含める
  * 新しいIterationを開始する
* 各章で詰まったりわからなくなったりしたらその章でコミュニケーションする
* 月1集まったタイミングで次の月のIterationと次の月にやる章のIssueを作成する