# Test Mode
まず，アプリとサーバを起動して，[画像](https://github.com/itohdak/Tokyo_A_Client/wiki/images/test.png)のような構成にしておくと変化を比較しやすいと思います．  
`GO TEST`ボタンからテストモードに移れます．

# 現在の問題点
[こちら](https://github.com/itohdak/Tokyo_A_Client/tree/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection)が通信部を実装したフォルダです．

## 全体を通して
retrofitとrxandroidを用いてサーバとの通信を実装しました．  
核となる部分は[こちら](https://github.com/itohdak/Tokyo_A_Client/blob/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection/actions.kt#L13-L114)に書かれています．最初，それぞれの関数内でローカルに作った変数に通信結果を代入して，それをreturnするというコードを書いていたのですが，通信は成功しているものの（関数内のprintlnで確認），関数の返り値を外の変数に代入すると，その変数にはうまく反映されていないという現象が起こってしまいます．そこで，グローバル変数を予め用意して，関数内ではそのグローバル変数に代入する形をとったところ，以前よりはうまく動作したので，現在はそれを適用しています．
**これはどこが問題なのでしょうか．それとも，そういう仕様（？）なのでしょうか．**
というのが第一の疑問です．

## GET
アプリを起動して[1回目](https://github.com/itohdak/Tokyo_A_Client/wiki/images/get1.png)のGETはうまく動作しません．[2回目以降](https://github.com/itohdak/Tokyo_A_Client/wiki/images/get2.png)はうまく動作します． 
**1回目にうまくいかないのはどのような原因が考えられるでしょうか．**
こちらは，GETできるまで繰り返せばなんとかなるので比較的軽めのダメージです．

## POST
こちらはプログラムのバグだと思われます．[この関数](https://github.com/itohdak/Tokyo_A_Client/blob/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection/actions.kt#L73-L85)はいかなる場合でも`onFailure`に入ってしまいます．**POSTの返り値はない設計なので，[こちら](https://github.com/itohdak/Tokyo_A_Client/blob/retrofit-rx/app/src/main/java/intern/line/tokyoaclient/HttpConnection/IApiService.kt#L21-L22)でobserverの型をUnitにしているのですが，そのあたりの問題でしょうか．それとも，また他のバグでしょうか．**  
このバグの影響で，テストモードでPOSTを実行すると[failureと出てしまいます](https://github.com/itohdak/Tokyo_A_Client/wiki/images/post1.png)（画像中はPUSHになってしまっていますがPOSTの間違いです）が，実際にデータベースを見てみると[追加はちゃんとされている](https://github.com/itohdak/Tokyo_A_Client/wiki/images/post2.png)ことがわかります．

## PUT
PUTもPOSTと同様の現象です．こちらもobserverの型をUnitにしています．テストモードでPUTを実行すると[failureと出てしまいます](https://github.com/itohdak/Tokyo_A_Client/wiki/images/put1.png)が，実際にデータベースを見てみると[変更はちゃんとされています](https://github.com/itohdak/Tokyo_A_Client/wiki/images/put2.png)．

## DELETE
こちらは全体を通しての問題点と同じですが，グローバル変数を介しても[結果がうまく返ってこない](https://github.com/itohdak/Tokyo_A_Client/wiki/images/delete1.png)ような気がします．DELETEは1回実行すると2回目は実行できないので，あまり詳しい調査はできていませんが，GETの問題と近いかもしれません．DELETEは削除したデータを返すような設計になっています．返り値はうまく取得できませんが，こちらもまたPOSTやPUTと同じく，[データベースの方はちゃんと削除されています](https://github.com/itohdak/Tokyo_A_Client/wiki/images/delete2.png)．そのため，現状では消したか消していないかの確認が取れず，やや厄介なバグです．


### 全体的にサーバの方は動いているものの，その結果をclient側に共有できていないという状況です．ここがクリア出来ればアカウント管理に関しては一通り動きそうな気がするので，何卒よろしくお願いします．