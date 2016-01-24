### Angular JSとは
- JSのフレームワーク
- 挙動を最初に定義していてくれたり、まとめてくれてたりしていて、必要なコードが減る

### Angular JSの入れ方
公式サイト：https://docs.angularjs.org/api/ng/input/input%5Bcheckbox%5D
- index.htmlに<html lang="ja" ng-app>を入力
- <head>に<script src="https://code.angularjs.org/angular-1.0.1.min.js"></script>を入れる
※<script>は、別シートや外部との紐付けを明示するようなもの

### ng-***の種類
- ng-controller=""：コントローラーに定義した挙動を引っ張ってくる
- ng-repeat=""：controllerにあるDBをルートで引っ張ってくる
- ng-click：clickの挙動を定義

#### コントローラー（controller)
- Angular JSでは、.jsのファイルにコントローラーの定義を書いていく
※挙動やDBを定義したい塊に、ng-controller="***"とview上で定義して、.jsのコントローラーで挙動やデータを記入する
※$scopeで定義したコントローラーのfunctionを決める
EX:
var mainCtrl = function ($scope){
  $scope.users = [
    {"name":"megumi", "score":52.2},
    {"name":"ai", "score":52},
  ];
/*↑データを入れている*/
  $scope.today = new Date();
/*↑"today"というコントローラーを当日で反映するよう決めている*/
}

####モデル
- ng-model=""：

#### view上で定義する動作
- $index：番号を降る
- uppercase：大文字になる
- |number：数字表示
- |currency：金額表示
- ng-class-**="**：**のclassを指定して動作を定義できる

#### フィルター（view上だけで挙動させる）
- limitTo:＊：＊番目までしか表示しない
- score：小さい順にフィルタ
- -score：大きい順にフィルタ

#### フォーム作成時に使うもの
- novalidate
angular JSでvalidaitonを付けたい場合は、上記を入力してhyml5のvalidationを外す
- required ng-****：****の制限をつける
- ng-show="***"：***がtrueの場合は表示する
- $error：errorの場合表示をする
