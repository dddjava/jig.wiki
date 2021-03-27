## 区分ダイアグラム

区分ダイアグラムは、Javaのenumで表現された区分を可視化するダイアグラムです。

![2020-12-26_07h51_01](https://user-images.githubusercontent.com/7414320/103178964-d50e2600-48ca-11eb-8249-e061e0af8949.png)

区分使用ダイアグラムは[ビジネスルールパッケージ](https://github.com/system-sekkei/ccsr-learning-contents/wiki/business-rule-centric-architecture)以下にある区分を対象とします。ビジネスにおいて重要な区分が、もれなく列挙されているか確認してください。

## 機能説明

区分ダイアグラムは、ビジネスルールパッケージ以下の全ての区分を一枚のダイアグラム上で可視化します。ダイアグラムに区分を含めるためには、ビジネスルールパッケージ以下にJava enumを記述するだけです。

各区分は、区分名とともに列挙された区分を並べた四角形で可視化され、その区分が属するパッケージに内包されます。

![2020-12-28_05h12_50](https://user-images.githubusercontent.com/7414320/103179033-6382a780-48cb-11eb-88e5-f12267084816.png)

更にそのパッケージが属する親があれば、親パッケージが子パッケージを内包する形で表現されます。

![ab](https://user-images.githubusercontent.com/7414320/103179519-48fefd00-48d0-11eb-82d3-9f30c3c7b692.png)

区分を表す四角形の色の違いは、enumがメソッドを持つかどうかの違いです。メソッドを持つenumは濃い色で、持たないenumは淡い色で表現されます。

![2020-12-28_05h10_55](https://user-images.githubusercontent.com/7414320/103178997-143c7700-48cb-11eb-8335-209318001abc.png)

Java enumでは日本語リテラルが使えるので、開発チームの方針として事業活動の語彙を日本語で記述する場合は利用してください。

```java
/**
 * 予約の進捗
 */
public enum Progress {
    未準備,
    準備完了,
    消込済;
}
```
