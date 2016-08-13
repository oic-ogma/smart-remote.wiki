各ブランチの役割は[このへん参照](http://qiita.com/KosukeSone/items/514dd24828b485c69a05)
## master branch
* releaseブランチで問題がなければここにマージする

## hotfixes branch
* masterブランチでクリティカルなバグが見つかった場合hotfixブランチに派生する
* hotfixブランチに入れるのはマスターだけ
* hotfixブランチはmasterブランチにマージしたあと、developブランチにマージバックする
* hotfixブランチは解決したら消す

## release branch
* releaseブランチに入れるのはfixブランチだけ
* releaseブランチは完成を確認した段階でmasterブランチにmargeする
* releaseブランチはマスターにmargeした段階でdevelopにマージバックをする
* releaseブランチで修正されたfixブランチをdevelopブランチに追加するため

## develop branch
* developブランチから派生するブランチは[chore, feature, fix]
* 派生ブランチを作る場合は、[chore or feature or fix/torelloCardName]と命名する
* 例) feature/01-add-login-page