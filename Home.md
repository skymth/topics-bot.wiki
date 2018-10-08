Welcome to the topics-bot wiki!

# topics-bot

## これは何？
Tech Crunchというstartupの会社の情報や、今の技術に関する最新の情報を提供しているサービスで毎日更新される。それを、slackで1日に更新された分の記事のurlをだすbot
- https://jp.techcrunch.com/

## 仕様

slackから呼び出されたら、一部の記事を出力

## 要件
- slackの方でcron的な設定はすれば良いのでOK
- tech crunchの見出しをクロールして記事のurlを取得して、出力
- 前回取得してから更新された分の記事だけを、呼ばれた時に出力(重複した記事を出すのはNG)

## Wanted
- Tech Crunch 以外も出したい（RSS Reader的な)
- 記事を評価したい（スタンプとか？) 