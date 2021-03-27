## ビジネスルール一覧

ビジネスルール一覧は[ビジネスルール中心アーキテクチャ](./business-rule-centric-architecture)に属するクラスを網羅するExcel形式のドキュメントです。

ビジネスルール関連ダイアグラムとともに、ビジネスルールパッケージ以下の構成を把握するのに役立ちます。

## 機能説明

ビジネスルール一覧は複数のタブを持ちます。

![2021-01-03_15h15_10](https://user-images.githubusercontent.com/7414320/103472958-c21db900-4dd6-11eb-8f32-f06cfd0f8f73.png)

ここからはタブごとに表示される内容を説明します。

## PACKAGE

![2021-01-03_15h15_26](https://user-images.githubusercontent.com/7414320/103472965-c518a980-4dd6-11eb-8fe9-162a84cfd0b7.png)

ビジネスルールパッケージ配下のパッケージの一覧です。

- Package name: パッケージ名
  - 例) example.domain.model.attendance
- Package alias: packageInfo.javaのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 給与単位の勤怠
- Number of classes: パッケージに属するクラス数
  - 例) 5

## ALL

![2021-01-03_15h15_55](https://user-images.githubusercontent.com/7414320/103472964-c4801300-4dd6-11eb-8c03-a5a47a976a5f.png)

ビジネスルールパッケージ配下のクラス一覧です。enumも含まれます。

- Package name: パッケージ名
  - 例) example.domain.model.attendance
- Class name: Javaクラス名
  - 例) AttendanceStatus
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 勤怠状況
- ビジネスルールの種類: クラスの持つフィールドの型によって以下いずれかの種類に分類されます
  - 文字列、数値、日付、期間、区分、コレクション、不明
- 型の傾向: 以下のいずれかの傾向にクラスを分類
  - ドメイン特化型、混合型A、混合型B、汎用部品、混合型C、混合型D、自立型、該当なし
  - それぞれの定義はこちらを参考に https://www.slideshare.net/masuda220/ss-236187485/6
- 関連元ビジネスルール数: 当該クラス **「に」** 依存する、ビジネスルールパッケージ配下の他のクラスの数
- 関連先ビジネスルール数: 当該クラス **「が」** 依存する、ビジネスルールパッケージ配下の他のクラスの数
- 関連元クラス数: 当該クラスに依存する他のクラスの数
- 非PUBLIC: 〇か空白のいずれか
  - 〇になるのはクラスのアクセス修飾子がpublic以外の時
- 同パッケージからのみ参照: 〇か空白のいずれか
- 関連元クラス: 当該クラスに依存する他のクラスのリスト
  -  例)  [OverTimeExtraRate, WageCondition]

## ENUM

![2021-01-03_15h16_26](https://user-images.githubusercontent.com/7414320/103472963-c4801300-4dd6-11eb-9065-2eae34b94b6e.png)

ビジネスルールパッケージ配下のenum一覧です

- Package name: パッケージ名
  - 例) example.domain.model.payroll
- Class name: Javaクラス名
  - 例) PayrollStatus
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 勤怠状況
- 定数宣言: enumの列挙子一覧
  - 例) [有効, 時給登録無し, 稼働登録無し]
- フィールド: enumの持つフィールド
  - 例) [String messageKey, ContractStatus contractStatus]
- Number of usage: 当該enumを使用している箇所の数
- Usage types:当該enumをフィールドの型、メソッドの引数、戻り値型、メソッドの内部で使用しているクラスの一覧
  - 例) [Payroll]
- パラメーター有り:  〇か空白のいずれか
- 振る舞い有り:  〇か空白のいずれか
  - 〇になるのはメソッドを持つ場合
- 多態:  〇か空白のいずれか
  - 〇になるのは抽象列挙型の場合

## COLLECTION

![2021-01-03_15h16_39](https://user-images.githubusercontent.com/7414320/103472962-c3e77c80-4dd6-11eb-85ed-ba44ca9b6a95.png)

コレクション型をフィールドに持つクラスの一覧です。

- Package name: パッケージ名
  - 例) example.domain.model.contract
- Class name: Javaクラス名
  - 例) ContractConditions
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 労働条件一覧
- Field type: 当該クラスがもつコレクション型のフィールド
  - 例) List<ContractCondition>
- Number of usage: 当該クラスを使用している箇所の数
- Usage types当該クラスをフィールドの型、メソッドの引数、戻り値型、メソッドの内部で使用しているクラスの一覧
  - 例) [Contract, ContractDataSource, ContractQueryService, ContractRepository, PayrollQueryCoordinator, WageListController]
- Number of methods: メソッドの数
- List of methods: メソッドの一覧
  - 例) [list():List]


## VALIDATION

![2021-01-03_15h16_49](https://user-images.githubusercontent.com/7414320/103472961-c34ee600-4dd6-11eb-9da9-196f769324e7.png)

@Validアノテーションとともに利用されているアノテーション一覧です。

- Package name: パッケージ名
  - 例) example.domain.model.contract
- Class name: Javaクラス名
  - 例) ContractCondition
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) ContractCondition
- メンバ名: メンバの名前です
  - 例) ContractCondition
- メンバクラス名: メンバのクラス名です
  - 例) ContractCondition
- アノテーションクラス名
  - 例) ContractCondition
- アノテーション記述: アノテーションに渡されるパラメタです
  - 例) ContractCondition


## 注意メソッド

![2021-01-03_15h17_00](https://user-images.githubusercontent.com/7414320/103472959-c2b64f80-4dd6-11eb-9740-f3d703f8b653.png)

「メンバを使用していない」、「基本型の授受を行なっている」、「NULLリテラルを使用している」、「NULL判定をしている」、「真偽値を返している」、「voidを返している」のいずれかに当てはまるメソッドの一覧です。ビジネスルールを表現する型に置き換えることを検討してください。

- Package name: パッケージ名
  - 例) example.domain.model.contract
- Class name: Javaクラス名
  - 例) ContractCondition
- Signature: メソッドのシグネチャ
  - 例) availableAt(LocalDate)
- Return type: メソッドの戻り値型
  - 例) boolean
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 労働条件
- Number of usage: メソッドの呼び出し箇所の数
- メンバを使用していない: 〇か空白のいずれか
- 基本型の授受を行なっている	: 〇か空白のいずれか
- NULLリテラルを使用している: 〇か空白のいずれか
- NULL判定をしている: 〇か空白のいずれか
- 真偽値を返している: 〇か空白のいずれか
- voidを返している: 〇か空白のいずれか

