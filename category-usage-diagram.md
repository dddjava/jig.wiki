## 区分使用ダイアグラム

区分使用ダイアグラムは、Javaのenumで表現された区分とユースケースの関連を可視化するダイアグラムです。JIGは`@Service`を付与されたクラスのメソッドをユースケースとして扱います。

![2020-12-27_16h33_06](https://user-images.githubusercontent.com/7414320/103177630-9161ef00-48bf-11eb-9700-5905737b9451.png)

区分使用ダイアグラムが対象とする区分は[ビジネスルールパッケージ](https://github.com/system-sekkei/ccsr-learning-contents/wiki/business-rule-centric-architecture)以下に配置されたもので、ユースケースがどのような区分に直接・間接的に依存しているか可視化します。ダイアグラムでは左側にユースケースが、右側に区分が表示されます。その中間に白もしくは緑の四角で表されるクラスがある場合は間接的な依存です。

```
build
  category-usage.svg
```

## 機能説明

区分使用ダイアグラムに含まれる区分はビジネスルールパッケージ以下にあるenumの全てです。ユースケースがダイアグラムに含まれるのは、直接ユースケースとなるメソッドの戻り値または引数が区分である場合、

```java
// @Serviceアノテーションをもつクラスのメソッドがユースケースになる
@Service
public class XxxService {
  // 直接ユースケースの戻り値として利用する場合
  public MyBizEnum useCaseMethod1() { … }

  // 直接ユースケースの引数として利用する場合
  public MyReturnType useCaseMethod2(MyBizEnum enum1) { … }
}
```

もしくはユースケースとなるメソッドの戻り値または引数が、内部で区分を利用するクラスである場合です。

```java
@Service
public class YyyService {
  public ZzzClass useCaseMethod() { … }
}
```

クラス内部で区分を利用するとは、クラス内のフィールド、メソッドの戻り値や引数、メソッドの内部実装で区分を利用することであり、ジェネリクスの型パラメタとして区分を使った場合も含まれます。

```java
// ユースケースの戻り値や引数で使われるクラス
public class ZzzClass {
  // フィールドとして区分を利用
  MyBizEnum enum1;
   ...

  // メソッドの戻り値として区分を利用
  public MyBizEnum someMethod1() {...};

  // メソッドの引数として区分を利用
  public int someMethod2(MyEnum1 enum) {...};

  public int someMethod3() {
    // メソッドの内部で利用
     MyEnum enum = ...
  };

}
```

区分を表すenumがメソッドを有無によってダイアグラム上で色分けがなされ、メソッドをもつものは濃い色で、持たないものは淡い色で表現されます。

![2020-12-26_14h41_33](https://user-images.githubusercontent.com/7414320/103177670-cd954f80-48bf-11eb-8e12-509930091134.png)
