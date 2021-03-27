## パッケージ関連ダイアグラム

パッケージ関連ダイアグラムは[ビジネスルールのパッケージ](https://github.com/system-sekkei/ccsr-learning-contents/wiki/business-rule-centric-architecture)の関連を可視化します。下図左のようなIDEのソースツリーでは表現できないパッケージ間の関連を、下図右のように可視化できます。

![image](https://user-images.githubusercontent.com/7414320/102024769-58ae1a00-3dd7-11eb-8c77-4684573b54ff.png)

パッケージ関連ダイアグラムはビジネスルールパッケージ以下にあるパッケージを対象とし、トップレベルからの階層(depth)により複数のファイルによって可視化されます。デフォルトの設定では `*\.domain\.(model|type)*` 以下がビジネスルールパッケージとなるので、この設定ではdepth=3以下のダイアグラムはありますが、depth=1、depth=2のダイアグラムはありません。

```
build
  package-relation-depth3.svg
  package-relation-depth4.svg
  package-relation-depth5.svg   
```
パッケージの関連有無や方向からドメインを語れるかのウォークスルーに使用したり、関連の矢印からパッケージ構造の複雑さを読み取ります。実際の開発プロセス内での詳細な使い方は、[設計レビュー](./%E8%A8%AD%E8%A8%88%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC)を参照してください。

## 機能説明

トップレベルのdepthのダイアグラムでは、各パッケージは内包関係を持たない単純な四角で表されます。もしくは親パッケージの中に単一の子パッケージしか存在しない場合も同じです。

![image](https://user-images.githubusercontent.com/7414320/102026277-44bae600-3de0-11eb-890f-97d09289c053.png)

パッケージ名に日本語を表示するには、各パッケージのディレクトリにpackage-info.javaを作成し、以下のようなコメントを記述してください。

```
domain
  model
   item
     bibliography
       pakcage-info.java  
```

```
/**
 * 書誌
 */
package library.domain.model.item.bibliography;
```

トップレベルではないdepthのパッケージについて、そのパッケージの親が2つ以上の子パッケージを含む際に、パッケージ関連ダイアグラムは四角の内包関係でパッケージ間の親子関係を表します。内包関係で表されるのは、与えられたdepthの一つ上の親までであり、そのdepthから下の子パッケージは表示されません。

![image](https://user-images.githubusercontent.com/7414320/102026550-d8d97d00-3de1-11eb-8747-a6f1e5918080.png)

ひとつ下のdepthのパッケージ関連ダイアグムを表示すれば、先ほどのdepthのパッケージは親として扱われます。下図で内包関係をもたない四角として表示されているのは、先ほど説明したように、そのパッケージの親が単一の子パッケージしか含まないものです。

![image](https://user-images.githubusercontent.com/7414320/102026754-096de680-3de3-11eb-8503-949e1062c58e.png)

あるパッケージから、同じdepthに存在する別のパッケージを参照すると、その関連はパッケージ関連ダイアグラムの矢印で表わされます。

```
domain
  model
   item
     bibliography
       Book.java
     reservation
       availability
         BookAvailability.java
```

```java
package library.domain.model.reservation.availability;

import library.domain.model.item.bibliography.Book;

public class BookAvailability {
  //...
}
```


パッケージ関連ダイアグラムの左端に表示されているのは、当該depthにおけるパッケージの数と、その関連の数です。

![image](https://user-images.githubusercontent.com/7414320/102026509-8e580080-3de1-11eb-929c-8863cf69b2e7.png)

パッケージ間に相互依存がある場合はpackage-relation-depth{深さ}.additional.txtという名前で、以下の書式を持ったファイルが作成されます。パッケージ間の相互依存は歪な設計の兆候なので、見つけたら解消してください。

```
  # a <-> b
  a.Hoge -> b.Fiz
  b.Buz -> a.Fuga
```