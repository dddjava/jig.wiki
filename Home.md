
# リリース

毎週末にリリース。

リリースモジュールは [リリースページ](https://github.com/dddjava/Jig/releases) からダウンロードできます。

バージョン番号は `{年}.{月}.{週}` で、週は土曜日基準です。2018年4月第4週なら `2018.4.4` になります。

## 手順

- `build.gradle` のバージョン番号を更新
  - version: `{年}.{月}.{週}`
- `git commit -am"chore: {年}.{月}.{週} RELEASE"`
- `git tag {年}.{月}.{週}`
- `git push origin {年}.{月}.{週}`
- [GitHubでリリースページを作成](https://github.com/dddjava/Jig/releases/new)
- [CircleCI](https://circleci.com/gh/dddjava/Jig)のリリースビルドから `jig-cli.jar` を取得
- リリースページのEdit releaseからjarをアップロード
- `build.gradle` のバージョン番号を更新
  - version: `{年}.{月}.{週}-SNAPSHOT`
- `git commit -am"chore: {年}.{月}.{週}-SNAPSHOT"`
- `git push origin master`

## リリースノート

前バージョンからの以下の変更点を記述します。

- 実行方法の追加、削除、変更
- 出力ファイルの追加、削除、変更
- 対応されたissue

以下は記述しません。コミットログを参照ください。

- 実行方法および出力ファイルに影響しない変更

# 使用しているライブラリ

- Spring Framework
  - https://spring.io/
  - Apache License 2.0
- JavaParser
  - http://javaparser.org/
  - LGPL / Apache License 2.0
- ASM
  - http://asm.ow2.org/
  - BSD License
- MyBatis
  - http://www.mybatis.org/mybatis-3/
  - Apache License 2.0
- Logback
  - https://logback.qos.ch/
  - EPL v1.0 / LGPL 2.1
- SLF4J
  - https://www.slf4j.org/
  - MIT
- Apache POI
  - https://poi.apache.org/
  - Apache License 2.0
- graphviz-java
  - https://github.com/nidi3/graphviz-java
  - Apache License 2.0