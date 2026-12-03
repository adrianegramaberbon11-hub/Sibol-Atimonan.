name: Build Android APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Hanapin ang project
        run: |
          ZIP=$(ls *.zip 2>/dev/null | head -n1 || true)
          if [ -n "$ZIP" ]; then unzip -q "$ZIP" -d _proj; fi
          CFG=$(find . -name capacitor.config.json -not -path "*/node_modules/*" | head -n1)
          if [ -z "$CFG" ]; then echo "Walang nahanap na capacitor.config.json"; ls -R | head -50; exit 1; fi
          echo "APP=$(dirname "$CFG")" >> $GITHUB_ENV
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - run: npm install && npm run android
        working-directory: ${{ env.APP }}
      - run: chmod +x gradlew && ./gradlew assembleDebug
        working-directory: ${{ env.APP }}/android
      - uses: actions/upload-artifact@v4
        with:
          name: Sibol-Atimonan-APK
          path: ${{ env.APP }}/android/app/build/outputs/apk/debug/app-debug.apk
