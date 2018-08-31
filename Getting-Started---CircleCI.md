`.circleci/config.yml` に次を追加してbuildすると、artifactに成果物が格納されます。

```
      - run: gradle jig

      - store_artifacts:
          path: build/jig
          destination: jig
```

# 確認環境

- Circle CI 2.0
- Gradle 4.10
- JIG Gradle Plugin 2018.8.4
