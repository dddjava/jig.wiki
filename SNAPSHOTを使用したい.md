SNAPSHOTリポジトリは https://s01.oss.sonatype.org/content/repositories/snapshots/ です。

- https://s01.oss.sonatype.org/content/repositories/snapshots/org/dddjava/jig/jig-core/
- https://s01.oss.sonatype.org/content/repositories/snapshots/org/dddjava/jig/jig-gradle-plugin/

# Gradleプラグイン版のSNAPSHOT使用例

バージョンは `0.0.0-SNAPSHOT` 固定です。

```gradle
buildscript {
  repositories {
    maven {
      url 'https://s01.oss.sonatype.org/content/repositories/snapshots'
      mavenContent {
          snapshotsOnly()
      }
    }
  }
  dependencies {
    classpath 'org.dddjava.jig:jig-gradle-plugin:0.0.0-SNAPSHOT'
  }
}
apply plugin: "org.dddjava.jig-gradle-plugin"
```