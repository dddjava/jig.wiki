HTMLドキュメントでは画像の使用が可能です。

## 画像を添付する
JavadocコメントにHTMLやMarkdownで素直に記述してください。
インターネットに公開されている画像などURLで指定できるものはそのまま書くだけです。

HTMLファイルのある場所（デフォルトでは `./build/jig/`） に `image` ディレクトリを作成し、そこに `hoge.png` を配置しておけば、以下のように記述すればOKです。

```java
/**
 * imgタグでの画像表示
 * <img src="./image/hoge.png">
 */
```

JIG `2024.7.2` 現在、リソースのコピーは行われません。
相対パスで記述する場合、ビルドブロセスなどでコピーしてください。

## Mermaidで記述する
HTMLでは [Mermaid](https://mermaid.js.org/) が処理されます。
以下のように `class="mermaid"` で記述すればブラウザ表示時に画像に置き換えられます。

```java
/**
 * Mermaidで画像を表示
 * <div class="mermaid">
 * pie title NETFLIX
 *    "Time spent looking for movie" : 90
 *    "Time spent watching it" : 10
 * </div>
 */
```