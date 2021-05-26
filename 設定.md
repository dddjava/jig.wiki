JIGの設定は以下の4か所で指定でき、数字の若いほうが優先順位が高くなります。

1. 実行形式固有の設定
2. 実行ディレクトリの設定ファイル `{user.dir}/jig.properties`
3. ホームディレクトリの設定ファイル `{user.home}/.jig/jig.properties`
4. デフォルト値

## 例

`~/.jig/jig.properties` に以下を記述

```jig.properties
jig.pattern.domain=example.*
```