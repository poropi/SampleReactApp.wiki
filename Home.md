React＋Redux＋MaterialUI＋TypeScriptで作成したサンプルコードになります。
主に、Reduxの勉強目的で実装しましたが、結構悩むところもあって、備忘録的なメモを残したいと思います。  
なおReduxは「リダックス」と読むようですね・・・。  

本プロジェクトは [Create React App](https://github.com/facebook/create-react-app)で生成しております。

## セットアップ  
とりあえず、以下を見てもらって、各自`npm`でセットアップしておいてください。  
https://github.com/poropi/SampleReactApp/blob/master/package.json  

[ググ](https://www.google.co.jp/search?client=ubuntu&channel=fs&q=react+redux+typescript&ie=utf-8&oe=utf-8&hl=ja)れば、いくらでも出てくるので・・・。

## 悩んだところ  
当然といえば当然ですが、実装する人によって、実装パターンなんて十人十色なんですよね・・・。  
Reduxのようなアーキテクチャを用いたとしても、各自が同じようなコーディングデザインではないので、  
個人的にも結構混乱してしまいました。  
また、その記事自体も旧バージョンであったり、Redux実装楽にするライブラリを利用したり、しなかったりで、  
なかなか思うように理解が進みませんでした。
1週間くらい勉強して、やっとのことで実践できるくらいの理解ができましたので、自分のためにメモを残します。  
なお、この記事自体も数カ月後には古くなってしまうかもしれませんので、ご了承ください・・・。
