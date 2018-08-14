# Test Mode
まず，アプリとサーバを起動して，[画像](https://github.com/itohdak/Tokyo_A_Client/wiki/images/test.png)のような構成にしておくと変化を比較しやすいと思います．  
`GO TEST`ボタンからテストモードに移れます．

# 現在の問題点
[こちら](https://github.com/itohdak/Tokyo_A_Client/tree/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection)が通信部を実装したフォルダです．

## 全体を通して
retrofitとrxandroidを用いてサーバとの通信を実装しました．  
核となる部分は[こちら](https://github.com/itohdak/Tokyo_A_Client/blob/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection/actions.kt#L13-L114)に書かれていますが，それぞれの関数内でローカルに作った変数に通信結果を代入して，returnするというコードを最初書いていたのですが，通信は成功しているものの（関数内でprintlnして確認しました），関数の返り値を外の変数に代入すると，その変数にはうまく反映されていませんでした．そこで，グローバル変数を予め用意して，関数内ではそのグローバル変数に代入する形をとったところ，まだうまく動作したので，現在はそれを適用しています．**これはどこが問題なのでしょうか．それとも，そういうものなのでしょうか．**というのが第一の疑問です．

## GET
アプリを起動して1回目のGETはうまく動作しません．  
2回目以降はうまく動作します．  
[1回目の画像](https://github.com/itohdak/Tokyo_A_Client/wiki/images/get1.png)
[2回目の画像](https://github.com/itohdak/Tokyo_A_Client/wiki/images/get2.png)

## POST

## PUT

## DELETE
