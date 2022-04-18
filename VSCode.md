# VSCode環境構築

## プラグイン

以下のプラグインをインストールする

* Python
* Pylance
* SonarLint
* Japanese Lnaguage Pack For Visual Studio Code

## Linter、Formatter
Linter：flake8

→ pre-commitでcommit時に静的解析を実行

Formatter：black

→ commit時及びファイルの保存時にフォーマットを実行

## pre-commitの利用準備

pipでpre-commitをインストール：[公式](https://pre-commit.com/index.html)

`pip install pre-commit`

commit時に、.pre-commit-config.yamlに設定されたチェックを実行してくれる。

[https://github.com/karakoram2/k2-batch/blob/master/.pre-commit-config.yaml](https://github.com/karakoram2/k2-batch/blob/master/.pre-commit-config.yaml)

## フォーマットの設定

1. フォーマッターをblackに指定

「Code」 > 「基本設定」 > 「設定」
「設定の検索」に「python.formatting.provider」を入力
デフォルトだと「autopep8」が有効になっているので、「black」へ変更
![スクリーンショット 2022-04-17 22 13 12](https://user-images.githubusercontent.com/29446299/163715932-a2f9b79f-c194-419a-868b-5bfb23c8e2b2.png)

backが入っていないと、インストールを促されるので、インストールする

2. ファイル保存時にオートフォーマットされるようにする

「Code」 > 「基本設定」 > 「設定」
「設定の検索」に「editor.formatOnSave」を入力
チェックを入れる
![スクリーンショット 2022-04-17 22 22 07](https://user-images.githubusercontent.com/29446299/163716213-69502e16-548a-454e-ba18-652c7dccbe2c.png)

setting.jsonを開き、以下の設定を追加する
```
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    }
```


