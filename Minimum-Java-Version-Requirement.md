Android Gradle Plugin 8.0부터 Java 17 버전이 필요합니다.

기본적으로 Android Studio에 포함된 **JetBrains Runtime 17**을 사용하세요.

자세한 내용은 [https://developer.android.com/build/releases/gradle-plugin#compatibility](https://developer.android.com/build/releases/gradle-plugin#compatibility)에서 확인할 수 있습니다.

## Android Studio

- Java 버전을 설정하려면:
  - **Settings** -> **Build, Execution, Deployment** -> **Build Tools** -> **Gradle**로 이동하세요.
  - **Gradle Projects** 섹션의 **Gradle JDK**에서 Java 버전을 설정할 수 있습니다.

## 명령어 (Command Line)

- **JAVA_HOME** 환경 변수를 사용하여 Java 버전을 설정하세요:

```bash
$ export JAVA_HOME=/usr/lib/jvm/java-17-openjdk