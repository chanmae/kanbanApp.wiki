# document
* ブラウザAPIの一種
> ※ブラウザAPI：ブラウザに与まれていて、ブラウザの情報をプログラムからアクセスできるようにしてくれているもの
* JavaScriptの機能ではない、Javascriptはあくまでプログラミング言語
* ブラウザの中に組み込まれている機能
* ブラウザに読みこまれた機能のウェブページの情報を持っている

# addeventListener
* ブラウザAPIでJavascritの機能ではない

# 暗黙的型変換
* プログラムが勝手に型をいい感じに変換してくれる
* なんのため：データ型を意識しなくてもプログラムが書けるように
* if文条件式→データを真偽値に変換

# 真偽値の判定
* falseになる
> false
On
undefined
NaN
null
null
0
""（空文字）
* それ以外はすべてtrue

# ローカルストレージ
* ブラウザの情報をストレージに保存する
* JavaScriptで持っている配列をJSON形式(文字列)に変換して、ストレージに保存する
> 例）localStrage.setItem("todos",JSON.stringfy(todos));←keyとvalueでもつ
* ストレージから取り出すときは、配列（オブジェクト）に変換する
> 例）JSON.parse(localStrage.getItem("todos"));