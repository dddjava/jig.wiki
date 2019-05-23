もしプロダクトがGradleを使用しているなら、Gradleプラグインが手軽です。

それ以外の場合、コマンドライン版

- [コマンドラインGettingStarted](https://github.com/dddjava/Jig/blob/master/jig-cli/README.md)
- [Gradleぷらぐいn]

# Gradleプラグインで使ってみる

https://github.com/dddjava/Jig/blob/master/jig-gradle-plugin/README.md

## Circle CIでGradleプラグインを使ってみる

`.circleci/config.yml` に次を追加してbuildすると、artifactに成果物が格納されます。

例:
```
      - run: gradle jig

      - store_artifacts:
          path: build/jig
          destination: jig
```

### 確認環境

- Circle CI 2.0
- Gradle 4.10
- JIG Gradle Plugin 2018.8.4
