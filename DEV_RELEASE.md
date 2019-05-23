# リリース

毎週リリース。土曜日の0:00（Asia/Tokyo）以降。

バージョンは `{年}.{月}.{週}` で、週は土曜日基準です。2018年4月第4週なら `2018.4.4` になります。

```
var バージョン = LocalDate.now(ZoneId.of("Asia/Tokyo"))
    .with(TemporalAdjusters.previousOrSame(DayOfWeek.SATURDAY))
    .format(DateTimeFormatter.ofPattern("uuuu.M.W"))
```

該当バージョンがリリース済みの場合、連番を付与した `{年}.{月}.{週}.{連番}` になります。
連番付きのリリースタイミングは不定です。

## 手順

- `git tag {バージョン}`
- `git push origin {バージョン}`
    - CircleCIのリリースビルドにて `version=タグ名` でビルドされ、 jcenterにpublishされる。
- GitHubでタグからリリースページを作成し、リリースノート記述。
- リリースページにCLIを追加（自動化したい）
    - [CircleCI](https://circleci.com/gh/dddjava/Jig)のリリースビルドから `jig-cli.jar` を取得
    - リリースページのEdit releaseからjarをアップロード

## リリースノート

前バージョン（連番なし）からの変更点を記述します。

- 実行方法の追加、削除、変更
- 出力ファイルの追加、削除、変更
- 対応されたissue

以下は記述しません。コミットログを参照ください。

- 実行方法および出力ファイルに影響しない変更
