# dawit-student-manager-v6
Dawit Student Manager Android APK build
name: Build Dawit Student Manager APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: "17"
          distribution: temurin
      - name: Setup Gradle Wrapper
        uses: gradle/wrapper-validation-action@v3
      - name: Build Debug APK
        run: |
          if [ -f ./gradlew ]; then
            chmod +x gradlew
            ./gradlew assembleDebug --stacktrace
          else
            gradle wrapper --gradle-version 8.7 --distribution-type bin --no-daemon
            chmod +x gradlew
            ./gradlew assembleDebug --stacktrace
          fi
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Dawit-Demissie-Student-App-APK
          path: app/build/outputs/apk/debug/*.apk
