CIで出力する場合も特別な環境は必要ありません。
[[Getting-Started]] の動作環境に準じた設定を行ってください。

一部のCI環境では日本語フォントが入っていないため、ダイアグラムをPNGで出力しようとするとエラーになります。
SVGやDOT形式で出力するか、環境に日本語フォントをインストールして実行してください。


# CIでの使用例

- JIG
    - https://github.com/dddjava/jig/blob/main/.github/workflows/
- system-sekkei/isolating-the-domain
    - https://github.com/system-sekkei/isolating-the-domain/blob/master/.circleci/config.yml