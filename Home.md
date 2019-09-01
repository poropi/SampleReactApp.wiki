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

## サンプル画面の仕様を確認
とはいえで、画面的な仕様を決めないことには、Reduxでのコード設計もできないというものなので、  
とりあえず、本件で利用している画面の仕様を以下に記します。  

![2019-08-31 214633](https://user-images.githubusercontent.com/4892112/64070712-abc39280-cca2-11e9-85d7-0c05a9ca166c.png)

画面については、MaterialUIのログインテンプレートを利用いたしました。  
https://material-ui.com/getting-started/templates/sign-in/

ここでやれることは、
* メールアドレスの入力
* パスワードの入力
* ログインボタンを押下し、snackbarを表示する

の３つのアクションとなります。  
ってことで、次から実装の確認です。

## 実装の確認
とりあえず、src以下のディレクトリ構成はこんな感じで。  
```
src
│  App.css
│  App.test.tsx
│  App.tsx
│  index.css
│  index.tsx
│  logo.svg
│  react-app-env.d.ts
│  serviceWorker.ts
│
├─actions
│      SigninAction.ts
│
├─containers
│      signinContainer.ts
│
├─presentationals
│      SigninComponent.tsx
│
├─states
│      SigninState.ts
│
└─store
        store.ts
```
## Actionの実装
先にも記載しましたが、
> * メールアドレスの入力
> * パスワードの入力
> * ログインボタンを押下し、snackbarを表示する

を反映させると、以下の記述になります。
https://github.com/poropi/SampleReactApp/blob/master/src/actions/SigninAction.ts
```
import actionCreatorFactory from 'typescript-fsa';


const actionCreator = actionCreatorFactory();


export const signinActions = {
  updateEmail: actionCreator<{email:string}>('ACTIONS_UPDATE_EMAIL'),
  updatePassword: actionCreator<{password:string}>('ACTIONS_UPDATE_PASSWORD'),
  showNotification: actionCreator<{isOpen:boolean}>('ACTIONS_SHOW_NOTIFICATION'),
};
```