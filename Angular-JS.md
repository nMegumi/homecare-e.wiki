# Angular JS
index.htmlの
====
<html lang="ja" ng-app>
====
headに
====
<script src="https://code.angularjs.org/angular-1.0.1.min.js"></script>
====

controllerが.jsのファイル

bodyに
<div ng-controller="mainCtrl">
でcontrollerを定義

- ng-repeatでcontrollerにあるDBをルートで表示

controllerにng-controllerの中身を定義
$scopeで変数のfunctionを定義
=====
var mainCtrl = function ($scope){
  $scope.users = [
    {"name":"megumi", "score":52.2},
    {"name":"ai", "score":52},
  ];
  $scope.today = new Date();
}
=====

modelはviewに対して動作を定義する
ng-model="query"
- query：テキストでフィルタをかけらえる

- ng-click：clickの挙動を定義

## フィルター
- limitTo:＊：＊番目までしか表示しない
- score：小さい順にフィルタ
- -score：大きい順にフィルタ

## view上で定義する動作
- $index：番号を降る
- uppercase：大文字になる
- |number：数字表示
- |currency：金額表示
- ng-class-**="**：**のclassを指定して動作を定義できる


## フォーム
- novalidate
angular JSでvalidaitonを付けたい場合は、上記を入力してhyml5のvalidationを外す
- required ng-****：****の制限をつける
- ng-show="***"：***がtrueの場合は表示する
- $error：erro表示をする