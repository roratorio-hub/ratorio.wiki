# PRを検証する

`git fetch origin pull/[PR番号]/head:[任意のローカルブランチ名]`

例：git fetch origin pull/499/head:pr-499

![image](https://github.com/user-attachments/assets/11f507e3-77f0-4142-ac50-68e1881f53b2)

`git switch [任意のローカルブランチ名]`

例：git switch pr-499

![image](https://github.com/user-attachments/assets/e5fb65ba-06c0-497b-9a8c-cd99b1f61570)

# 別のブランチの更新内容を取り込む

`git fetch origin pull/499/head:pr-499`

`git switch this-is-local-branch`

`git merge pr-499`

![image](https://github.com/user-attachments/assets/b5445f5f-d0cc-4a98-baf3-6c8bb88761a9)
