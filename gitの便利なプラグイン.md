## Gitのコマンド補完
Gitのブランチ名等をTabキーで補完してくれる<br>
[git-completion.bash](https://github.com/git/git/blob/master/contrib/completion/git-completion.bash)
* git-completion.bashをダウンロードしてくる
* 好きな場所にファイルをコピー (例 ~/.git-completion.bash ).
* chmod a+x ~/.git-completion.bash
* .bashrc or .zshrc ファイルに source ~/.git-completion.bash を追記(パスはファイルを置いた場所)

## シェル上にブランチ名表示
[git-prompt.sh](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh)
* git-prompt.shをダウンロードしてくる
* 好きな場所にファイルをコピー (例 ~/.git-completion.bash ).
* chmod a+x ~/.git-prompt.sh
* .bashrc or .zshrc ファイルに source ~/.git-prompt.sh と下記を追記(パスはファイルを置いた場所)<br>
　source ~/.git-prompt.sh<br>
　GIT_PS1_SHOWDIRTYSTATE=true<br>
　PS1='[\u@\h \W]$(__git_ps1 "[\[\033[32m\]%s\[\033[0m\]]")\$ '<br>

git-prompt.shの設定は[このへん](http://j-caw.co.jp/blog/?p=901)参照