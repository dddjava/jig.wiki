## JIGの設定

JIGの設定をは以下の4か所で指定でき、数字の若いほうが優先順位が高くなります。

1. 実行形式固有の設定
2. 実行ディレクトリの設定ファイル {user.dir}/jig.properties
3. ホームディレクトリの設定ファイル {user.home}/.jig/jig.properties
4. デフォルト値（JigPropertyで定義）


- `outputOmitPrefix`
  - 説明: JIGドキュメントのパッケージ表示名から取り除かれるパッケージのプレフィクス部分
  - デフォルト値: `".+\\.(service|domain\\.(model|type))\\."`
- `businessRulePattern`
  - 説明: [ビジネスルールパッケージ](./business-rule-centric-architecture)のパスのパターン
  - デフォルト値: `".+\\.domain\\.(model|type)\\..+"`
- `applicationPattern`
  - 説明: [アプリケーションパッケージ](./business-rule-centric-architecture)のパスのパターン
  - デフォルト値: `".+\\.application\\..+"`
- `infrastructurePattern`
  - 説明: [インフラストラクチャパッケージ](./business-rule-centric-architecture)のパスのパターン
  - デフォルト値: `".+\\.infrastructure\\..+"`
- `presentationPattern`
  - 説明: [プレゼンテーションパッケージ](./business-rule-centric-architecture)のパスのパターン
  - デフォルト値: `".+\\.presentation\\..+"`
- `linkPrefix`
  - 説明: JIGドキュメント上でGitHubへのリンクを貼る際に利用されるURLのプレフィクス部分
  - デフォルト値: `<disable>`
- `outputDirectory`
  - 説明: JIGドキュメントが保存されるディレクトリのパス
  - デフォルト値: `""`
- `outputDiagramFormat`
  - 説明: JIGダイアグラムのフォーマット
  - デフォルト値: `"SVG"`
