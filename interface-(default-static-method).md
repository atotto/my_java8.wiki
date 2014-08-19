Java8ではインターフェースに対してdefaultメソッドとstaticメソッドを実装できるようになった

http://docs.oracle.com/javase/tutorial/java/IandI/defaultmethods.html

## default method

* インターフェースを実装したクラスから呼び出すことができる
* 複数のインターフェースを実装した際に、同じシグネチャを持つメソッドがあった場合はオーバーライドが必要

## static method

* そのインターフェースに対してだけのメソッド定義となる
* サブインタフェースや実装したクラスはstaticメソッドを継承しないので、実装したインターフェース名で呼び出す必要がある

