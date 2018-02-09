# 大まかな流れ
[自己紹介リポジトリ](https://github.com/mokumoku-temple/members)　をForkし、自分のリポジトリとして自己紹介.mdを作成・編集してから `mokumoku-temple/members` に `Pull Request` を出してください。

* 直接こちらのリポジトリにpushはできません。

以下、手順はターミナルを使うのを前提で記述しています。(GUI版、どなたかお願いします…)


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