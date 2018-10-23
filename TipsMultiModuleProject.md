複数モジュールで構成される場合の適用

# 上位ディレクトリで jig-cli を使用する

jig-cli は実行ディレクトリ以下全てを対象にします。
取り込みたい対象を同一ディレクトリ配下に置いて実行してください。

- 前提: 対象のソース／ビルドディレクトリが同じ構成であること

# 使用プロジェクトの方で jig-gradle-plugin を使用する

```
[root]
+-- api-module
+-- domain-module
+-- infrastructure-module
```

`api-module` に `presentation` と `application` があり、 `infrastructure-module` に `infrastructure` 、 `domain-module` に `domain` が存在する場合です。モジュール間の依存は次のようになるはずです。

- `api-module` -> `domain-module`
- `api-module` -> `infrastructure-module`
- `infrastructure-module` -> `domain-module`

このようなマルチモジュールプロジェクトの場合、 `jig-gradle-plugin` は `api-module` に適用してください。 `domain-module` や `infrastructure-module` の情報も取り込んで出力されます。

- 制限事項: 複数の `api-module` をまたぐものはこの方法では出力されません。
- 制限事項: `project`参照を使用した場合のみです。 `jar`参照などには対応していません。