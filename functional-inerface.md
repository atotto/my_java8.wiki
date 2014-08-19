関数型インターフェース(Functional Interface)

* 一つの抽象メソッドをもつインターフェースであれば関数型インターフェースになれる
* `@FunctionalInterface`アノテーションをつけておけば、コンパイル時にエラーにしてくれる
* staticメソッドやdefaultメソッドが定義されていても構わない
* 汎用的な関数型インターフェースは[java.util.function](http://docs.oracle.com/javase/jp/8/api/java/util/function/package-summary.html)に定義されている