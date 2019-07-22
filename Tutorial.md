- これを書いた日: 2019-07-22
- JIGのバージョン: `2019.7.3`

JIGは設計とコードをダイレクトに結びづけてフィードバックループをぶん回す開発を支援するツールです。

誰しもコードを書く前に、書きながら、読んでる時、頭に思い浮かべている図があると思います。
その図が勝手に出てくれば嬉しいですよね？JIGはそれを手助けします。

このチュートリアルではその一端を紹介します。

- [JIGの紹介スライド](https://speakerdeck.com/irof/jigfalseshao-jie)

# JIGを使う準備をしよう
## 必要なソフトウェア
以下をインストールしてください。

- JDK（8以降）
- [Graphviz](https://www.graphviz.org/)
- SVGファイルが参照できるアプリケーション
- Excelファイルが参照できるアプリケーション

## JIGを動かしてみる
[コマンドライン](https://github.com/dddjava/Jig/tree/master/jig-cli) と [Gradleプラグイン](https://github.com/dddjava/Jig/tree/master/jig-gradle-plugin) がありますが、Gradleプラグインがおすすめです。

`build.gradle` に以下を記述してください。

```build.gradle
plugins {
  id "org.dddjava.jig-gradle-plugin" version "2019.7.2"
}

jigReports.dependsOn(clean, compileJava, processResources)
```

実行は `jigReports` タスクです。 `jig` だけでも大丈夫。
以下のように出力されれば成功です。

```
% gradle jig

> Task :jigReports
skipped '.../jig/build/resources/main'. (type=java.nio.file.NoSuchFileException, message=/.../jig/build/resources/main)
読み取りで警告があります。処理は続行しますが、必要に応じて設定を確認してください。
- SQLが見つかりませんでした。SQLを実装していない場合やMyBatisを使用していない場合は正常です。このメッセージが出る場合、データソース一覧にCRUDが出力されません。
サービスメソッドが見つからないため、サービス関連図やサービス一覧が出力されません。
ビジネスルールが識別できないため、パッケージ関連図を出力できません。パッケージ構成を確認してください。
リクエストハンドラメソッドが見つからないため、コントローラー一覧が出力されません。
サービスメソッドが見つからないため、サービス関連図やサービス一覧が出力されません。
Repositoryのメソッドが見つからないため、データソース一覧が出力されません。
サービスメソッドが見つからないため、サービス関連図やサービス一覧が出力されません。

BUILD SUCCESSFUL in 9s
3 actionable tasks: 2 executed, 1 up-to-date
```

今回は`gradle init`しただけのプロジェクトで実行しました。これらのメッセージは出力対象がない場合に出るものです。（ちょっと不親切なメッセージですね。改善します！）

## JIGドキュメントの出力先
JIGが生成する図や一覧をJIGドキュメントと呼んでいます。これは `./build/jig` に出力されています。
空で実行してもいくつかの空ファイルはできています。

# JIGと一緒に開発してみよう
JIGでの開発は以下のようになります。

- 頭の中やホワイトボードなどで描く
- コードで書いてみる
- JIGドキュメントを眺める
- フィードバックをコードに反映する
- JIGドキュメントを眺める
- ...（以下ループ）

範囲や粒度、深さ、精度に制限はありません。

## 機能とビジネスルール
JIGが想定しているアーキテクチャは[isolating the domain(三層＋ドメインモデル)](https://github.com/system-sekkei/isolating-the-domain)です。このアーキテクチャは大きく機能とビジネスルールに分けられます。

パッケージ構成は次のようになります。
```
.
+-- presentation
|    +-- controller
|    +-- view
+-- application
|    +-- service
|    +-- repository
+-- infrastructure
|    +-- datasource
|    +-- transfer
+-- domain
     +-- type
     +-- model
```

機能（`presentation`, `application`, `repository`）には機能一覧、サービスメソッド呼び出し図。ビジネスルール（`domain`）にはビジネスルール一覧、パッケージ関連図、区分図などが使用できます。

## JIGによる機能の開発
JIGはSpringMVCを想定しています。他の対応は……PRくれたら考えます！

ではサクサクと作っていきましょう。

### Controller
```java
package jig.presetntation.controller;

import jig.application.service.SampleService;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
@RequestMapping("sample")
public class SampleController {

    SampleService sampleService;

    SampleController(SampleService sampleService) {
        this.sampleService = sampleService;
    }

    @GetMapping
    String index() {
        sampleService.invoke();
        return "index";
    }
}
```
リクエストを処理する子なので `@Controller` や `@RequestMapping` などが重要です。JIGもこれをみています。

### Service
```java
package jig.application.service;

import jig.application.repository.SampleRepository;
import org.springframework.stereotype.Service;

@Service
public class SampleService {

    SampleRepository sampleRepository;

    public SampleService(SampleRepository sampleRepository) {
        this.sampleRepository = sampleRepository;
    }

    public void invoke() {
        sampleRepository.register();
    }
}
```
`@Service` がついてること。

### Repository（インタフェースと実装）
```java
package jig.application.repository;

public interface SampleRepository {

    void register();
}
```

```java
package jig.infrastructure.datasource;

import jig.application.repository.SampleRepository;
import org.springframework.stereotype.Repository;

@Repository
public class SampleDatasource implements SampleRepository {

    @Override
    public void register() {
    }
}
```
MyBatisを使えばDBのCRUDなども見えるのですが、このチュートリアルでは省略します。isolating-the-domainなどをみてください。

Repositoryはインタフェースで、 `infrastructure` パッケージの実装とセットで作られる想定しています。他にも対応したいなーとは思っているのですが、今はできてないですー。

### JIGドキュメントを見てみよう

ここで作ったものが反映されるのは以下の2つです。

- 機能一覧: `application.xlsx`
- サービスメソッド呼び出し図: `service-method-call-hierarchey.svg`

機能を拡充しながらこれらを参照し、構造の改善に使います。

## JIGによるビジネスルールの開発

ビジネスルールは `domain.model` パッケージに格納します。必要に応じて `domain.type` を使用します。
このパッケージはビジネスルールが他のノイズに煩わされないように独立させている場所なので、ビジネスルールをコードで表現することに注力しましょう。

### 用語集
耳にする言葉を片っ端からクラスを作っていきましょう。`business-rule.xlsx` のALLシートが用語集になります。もしクラス名では不十分で別名が欲しければ、Javadocに書いてください。

### 全体を俯瞰した設計をする
現場で使えるシステム設計の原則 P.107のようにパッケージで設計してみましょう。

「顧客」「商品」「受注」だけ抜粋して。

顧客。
```
package jig.domain.model.customer;

public class Customer {
}
```
商品。
```
package jig.domain.model.product;

public class Product {
}
```
そして注文。
```
package jig.domain.model.order;

import jig.domain.model.customer.Customer;
import jig.domain.model.product.Product;

public class Order {
    Customer customer;
    Product product;
}
```

`package-relation-depth4.svg`に想定通りパッケージができていることを確認してください。
パッケージ名、深さ、依存関係で設計していきます。

とりあえず関連がありそうなのはざっくりクラスを作って関連させていきます。で、これは違うんじゃないか？とか思いながら設計を改善していく。そんな感じです。

### 遊んでみよう

ビジネスルールにたくさんのクラスを作っていきましょう。
クラスと関連での設計を体感してみてください。何かお題目があるといいですね。

パッケージ内の設計は `business-rule-relation.svg` で、全体の設計は `package-relation-*.svg` を。`enum`で区分を設計したなら `category.svg` なんかが使えます。

パッケージに相互依存を作り込むと赤矢印で表示されます。可能なら一方向にした方がスッキリするはずです。

# 他のJIGドキュメントを見てみよう
チュートリアルで作るものはどうしても小さくなるため、JIGドキュメントで見なくても脳内とそうズレは無いでしょう。もう少し大きいものを見てみたければ、以下を見てみてください。

- https://github.com/dddjava/Jig
- https://github.com/system-sekkei/isolating-the-domain

知識がない状態でパッと見てわかるようなものではないと思いますが、開発に携わっていればわかる、そういうものになっているはずです。なってなかったら……JIGが合ってないか、認識かコードがおかしいということ。