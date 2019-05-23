もしプロダクトがGradleを使用しているなら、Gradleプラグインが手軽です。

それ以外の場合、コマンドラインを使用してください。

- [コマンドラインの使い方](https://github.com/dddjava/Jig/blob/master/jig-cli/README.md)
- [Gradleプラグインの使い方](https://github.com/dddjava/Jig/blob/master/jig-gradle-plugin/README.md
)

# Gradleプラグインを使ってCircleCIで出力する

Gradleプラグインを使用する場合、 `.circleci/config.yml` に次を追加してbuildすると、artifactに成果物が格納されます。

例:
```
      - run: gradle jig
      - store_artifacts:
          path: build/jig
          destination: jig
```

## 確認環境

- Circle CI 2.0
- Gradle 4.10
- JIG Gradle Plugin 2018.8.4
