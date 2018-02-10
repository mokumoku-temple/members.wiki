# 大まかな流れ
[自己紹介リポジトリ](https://github.com/mokumoku-temple/members)　をForkし、自分のリポジトリとして自己紹介.mdを作成・編集してから `mokumoku-temple/members` に `Pull Request` を出してください。

* 直接こちらのリポジトリにpushはできません。

# ターミナルを使う方法

## 1.Forkする
![](https://user-images.githubusercontent.com/1035673/36016758-d6552c76-0db7-11e8-8935-e91c2085ccd6.png)
[自己紹介リポジトリ](https://github.com/mokumoku-temple/members)　をForkボタンを押してForkする。

## ローカルにcloneする

```
git clone [your-repository]
```

## 2.自己紹介.mdを作成(コピー)・編集してcommitする
cloneしたディレクトリに移動する

```
cd /[repository]
```

_template.md をコピーする

```
cp _template.md [yourID].md
```

commitする
```
git commit -am "Create [yourID]"
```
* 編集はお好きなエディタでお好きなようにどうぞ！
* 編集前に他の人の自己紹介を参考になさるのおすすめです
* コミットコメントは例です

## 3.Pushする

```
git push origin [your-repository]
```

## PullRequestを作成する
Githubの自分のリポジトリのページ右上にある `Pull Request` ボタンを押してPRを出す。

おしまいです！

# GitHub Desktopを使う方法

公式GUIツールである`GitHub Desktop`で同じ作業を行う方法です。

[GitHub Desktop | Simple collaboration from your desktop](https://desktop.github.com/)

* 各IDEのプラグインについてはそれぞれ調べてください

## forkする(ブラウザ)

![](https://user-images.githubusercontent.com/1035673/36016758-d6552c76-0db7-11e8-8935-e91c2085ccd6.png)
[自己紹介リポジトリ](https://github.com/mokumoku-temple/members)　をforkボタンを押してforkする。

## ローカルにcloneする(ブラウザ＆GHD)

(GitHub Desktopを開いた状態で？)`Open in Desktop`をクリックしてください。

![ブラウザの場合](https://user-images.githubusercontent.com/24819529/36059276-5ac4390a-0e78-11e8-9ffa-349775e98e61.png)

アプリケーションのウィンドウ左上の「+」をクリック→`clone`のリストの中からforkしたリストを探します。

![GHDの場合](https://user-images.githubusercontent.com/24819529/36059297-cefe17be-0e78-11e8-9d3b-50fa8f76263f.png)<br>
![GHDの場合](https://user-images.githubusercontent.com/24819529/36059328-d7c1d600-0e79-11e8-83df-c8cf6a23f9ef.png)

* ブラウザを介さずGitHub Desktopからcloneする場合、アプリケーションにリポジトリが反映されるまで多少タイムラグが発生することがあります。

## `_template.md`を作成(コピー)・編集する(エディタ・IDE)

`_template.md`をCopy & Rename & 編集してください。

## `commit`して`Pull Request`を送る(GHD)

![commit](https://user-images.githubusercontent.com/24819529/36059419-22b7a7c8-0e7c-11e8-940a-5640af70daa5.png)

`master`との差分が表示されるのでメッセージを追加して`commit`してください。

右上の「#n」ボタンをクリックすると`Pull Request`を作成できます。