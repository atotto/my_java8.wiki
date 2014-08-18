java8で追加されたメソッドのメモ
http://docs.oracle.com/javase/jp/8/api/java/nio/file/Files.html

## list

```java
public static Stream<Path> list(Path dir)
                         throws IOException
```

指定したディレクトリの中の一覧をとってくる。再帰しない。

## walk

```java
public static Stream<Path> walk(Path start,
                                int maxDepth,
                                FileVisitOption... options)
                         throws IOException
```

golangのwalkと似た感じで使えるみたい。

## find

```java
public static Stream<Path> find(Path start,
                                int maxDepth,
                                BiPredicate<Path,BasicFileAttributes> matcher,
                                FileVisitOption... options)
                         throws IOException
```

すこし使いにくいけどwalkより効率的。

## lines

```java
public static Stream<String> lines(Path path,
                                   Charset cs)
                            throws IOException
```

ファイルの中身を行ごとにstreamしてくれる。