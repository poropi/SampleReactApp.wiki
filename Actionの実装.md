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

Actionの実装方法もさまざま？ございますが、今回は`typescript-fsa`を利用して、上記のような記述にしました。
`updateEmail`および`updatePassword`については、フォームに入力するたびStateに入力状態を保持させるためのアクションを用意しました。  
`showNotification`は、ログインボタンを押下したときに、画面上にログインできたことを通知するメッセージを表示するためのアクションです。  

ここまで実装できたら、次にStateの実装をします。