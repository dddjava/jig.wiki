## 機能一覧

機能一覧は[ビジネスルール中心アーキテクチャ](./business-rule-centric-architecture)の中で、ビジネスルールパッケージ以外の部分を網羅するExcel形式のドキュメントです。

![2020-12-28_06h23_20](https://user-images.githubusercontent.com/7414320/103180039-42bf4f80-48d5-11eb-9696-dcf76c87dcb0.png)

[サービスメソッド呼び出しダイアグラム](./service-method-call-hierarchy-diagram)とともに、アプリケーション全体の構成を把握するのに役立ちます。また[新規開発](./from-scratch)では開発の進捗の確認にもつかえます。

## 機能説明

機能一覧は複数のタブを持ち、プレゼンテーション部分にあたるコントローラー、アプリケーション部分にあたるサービス、データソース部分にあたるレポジトリ、最後に文字列比較箇所をまとめたタブに分かれています。

![2020-12-28_06h10_33](https://user-images.githubusercontent.com/7414320/103179850-68e3f000-48d3-11eb-9f06-29b1669d3887.png)

### コントローラー

![2020-12-28_06h08_45 (2)](https://user-images.githubusercontent.com/7414320/103179911-e3147480-48d3-11eb-9549-cb27a3f2dbca.png)

`@Controller`アノテーションがついたクラスのメソッドのうち、`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping`のついたものを網羅します。一覧に含まれる列は以下の通りです。

- Package name: パッケージ名
  - 例) example.presentation.controller.attendance
- Class name: Javaクラス名
  - 例) AttendanceController
- Signature: メソッドのシグネチャ
  - 例) list(Model, EmployeeNumber, WorkMonth)
- Return type: メソッドの戻り値型
  - 例) String
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 勤務時間の一覧
- Using field types: メソッド内で使われているフィールドの型
  - 例) [AttendanceQueryService, EmployeeQueryService]
  - 以下のようなソースコードがあった場合、クラス内のフィールドは3つありますが、そのうち2つしかlistメソッド内では使われていないので、表示は上記の例のとおりになります

```java
@Controller
public class AttendanceController {
    EmployeeQueryService employeeQueryService;
    TimeRecordRecordService timeRecordRecordService;
    AttendanceQueryService attendanceQueryService;

    String list(...) {
        Employee employee = employeeQueryService.choose(...);
        ...
        Attendance attendance = attendanceQueryService.findAttendance(employee, workMonth);
        return ...;
    }
}
```
- Number of divisions: メソッド内のifもしくはswitchによる分岐の出現回数
  - 例) 2	
- パス: `@RequestMapping`および`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping`アノテーションで指定されたパス
  - 例) employees/register/input/again
  - 上記例は以下のコードの`showFormToModify`メソッドの場合

```java
@Controller
@RequestMapping("employees/register")
class EmployeeRegisterController {

   @GetMapping("input/again")
    String showFormToModify() {
        return ...;
    }
  ...
}
```
### サービス

![2020-12-28_06h16_05](https://user-images.githubusercontent.com/7414320/103179938-2ec71e00-48d4-11eb-87c8-988ddea31979.png)

`@Service`アノテーションがついたクラスのメソッドを網羅します。一覧に含まれる列は以下の通りです。

- Package name: パッケージ名
  - 例) example.application.service.attendance
- Class name: Javaクラス名
  - 例) AttendanceQueryService
- Signature: メソッドのシグネチャ
  - 例) findAttendance(Employee, WorkMonth)
- Return type: メソッドの戻り値型
  - 例) Attendance
- Event handler: 〇か空白のいずれか。〇になるのはそのメソッドが、`@Controller`アノテーションがついたクラスのメソッドのうち、`@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping`のついたものから直接呼ばれている時
- Class name: クラスのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 契約参照サービス
- Method name: メソッドのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 契約取得
- Return type: メソッドの戻り値型がもつJavaDoccコメントに記載した名前、日本語名が使える
  - 例) 従業員
- Argument types: メソッドの引数型がもつJavaDoccコメントに記載した名前、日本語名が使える
  - 例)[従業員番号]
- Using field types: メソッド内で使われているフィールドの型
  - 例)[EmployeeRepository]
  - 以下のようなソースコードがあった場合、クラスの1つだけあるフィールドがメソッド内でも使われているので、表示は上記の例のとおりになります

```java
/**
 * 従業員参照サービス
 */
@Service
public class EmployeeQueryService {
    EmployeeRepository employeeRepository;

    public Employee choose(EmployeeNumber employeeNumber) {
        return employeeRepository.choose(employeeNumber);
    }
}
```

- 使用しているサービスのメソッド
  - 例) [findAttendance(Employee, WorkMonth):Attendance]
- 使用しているリポジトリのメソッド
  - 例) [ContractRepository.registerHourlyWage(Employee, ContractEffectiveDate, WageCondition)]
- null使用
- stream使用

### レポジトリ

![2020-12-28_06h09_12 (2)](https://user-images.githubusercontent.com/7414320/103179910-e0b21a80-48d3-11eb-9ba4-1468e074bf94.png)

`@Repository`アノテーションをもつクラスが実装するレポジトリ・インターフェースのメソッドを網羅します。`@Repository`アノテーションを持つクラスは、Repositoryインターフェースを以下のような形で実装します。

```java
package example.application.repository;

/**
 * 従業員リポジトリ
 */
public interface EmployeeRepository {
  ///
}
```
```java
package example.infrastructure.datasource.employee;

@Repository
public class EmployeeDataSource implements EmployeeRepository {
  ...
}
```

一覧に含まれる列は以下の通りです。

- Package name: `@Repository`アノテーションをもつクラスではなく、そのクラスが実装するインターフェースが属するパッケージ
  - 例) example.application.repository
- Class name: `@Repository`アノテーションをもつクラスではなく、そのクラスが実装するインターフェースの名前
  - 例) EmployeeRepository
- Signature: メソッドのシグネチャ
  - 例) choose(EmployeeNumber)
- Return type: メソッドの戻り値型
  - 例) String
- Class name: `@Repository`アノテーションをもつクラスではなく、そのクラスが実装するインターフェースのJavaDocコメントに記載した名前、日本語名が使える
  - 例) 従業員リポジトリ
- Return type: メソッドの戻り値型がもつJavaDoccコメントに記載した名前、日本語名が使える
  - 例) 契約中従業員一覧
- Argument types: メソッドの引数型がもつJavaDoccコメントに記載した名前、日本語名が使える
  - 例)[従業員番号]
- Number of divisions: メソッド内のifもしくはswitchによる分岐の出現回数
  - 例) 2	
- INSERT: MyBatisを使っている時のみ抽出される、INSERTを行うユースケース名
  - 例) [給与.時給契約, 給与.時給契約履歴]
- SELECT: MyBatisを使っている時のみ抽出される、SELECTを行うユースケース名
  - 例) [nextval('給与.時給ID')]
- UPDATE: MyBatisを使っている時のみ抽出される、UPDATEを行うユースケース名
  - 例) []
- DELETE: MyBatisを使っている時のみ抽出される、DELETEを行うユースケース名
  - 例) [給与.時給契約]
- 関連元クラス数:
- 関連元メソッド数:

### 文字列の比較
![2020-12-28_06h09_23](https://user-images.githubusercontent.com/7414320/103179833-4520aa00-48d3-11eb-8a58-775686eb8afe.png)

