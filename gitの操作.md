# ロールバックする

まずユーザー向けリポジトリのロールバック
```
git switch gh-pages
git reset --hard HEAD^
git push --force origin gh-pages
```
つぎにソースリポジトリのロールバック
```
git switch master
git reset --hard {任意のコミットハッシュ}
git push --force origin master
```

# PRを検証する

> git fetch <どのリポジトリの> <どのPRを>:[どんなローカルブランチに取り込む]

例：git fetch origin pull/499/head:pr-499

- `origin` = クローン元となったリポジトリの
- `pull/499/head` = Pull Request #499 の最新のコミットを含む状態を
- `pr-499` = ローカルの pr-499 ブランチとして取り込む

![image](https://github.com/user-attachments/assets/11f507e3-77f0-4142-ac50-68e1881f53b2)

> git switch [任意のローカルブランチ名]

例：git switch pr-499

- `pr-499` = ローカルの pr-499 ブランチに切り替える

![image](https://github.com/user-attachments/assets/e5fb65ba-06c0-497b-9a8c-cd99b1f61570)

# 別のブランチの更新内容を取り込む

取り込みたいブランチをローカルにダウンロードする
> git fetch origin pull/499/head:pr-499

最終的に更新内容をまとめたいローカルブランチに切り替える
> git switch this-is-local-branch

取り込みたいローカルブランチを現在のローカルブランチにマージする
> git merge pr-499

![image](https://github.com/user-attachments/assets/b5445f5f-d0cc-4a98-baf3-6c8bb88761a9)

# コードがいつ更新されたか調べる

> git blame <ファイル名> -L <開始行>,<終了行>

![image](https://github.com/user-attachments/assets/9e90290d-d242-4a4c-b540-c34c22f7c5c3)
![image](https://github.com/user-attachments/assets/61c9c144-7f84-4a25-a8da-c89d0e825b55)

git管理に移行される前の履歴は追えませんが
例えば「このダメージ計算式はいつ確認・更新されたのか」などを確認する場合が考えられます。

# コミットを取り消す

直前のコミットを打ち消すがファイルの変更内容はそのままにする場合
> git reset --soft HEAD^

直前のコミットを打ち消しファイルの変更内容も元に戻す場合
> git reset --hard HEAD^

![image](https://github.com/user-attachments/assets/6368ca30-5cfb-42a3-ad8b-1fc5f11cdf23)
