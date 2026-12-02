# 📱 React Native — The Complete Commands Guide (A → Z)

### Beginner ➜ Advanced · Development ➜ Testing ➜ Production ➜ Updates

[React Native](https://img.shields.io/badge/React%20Native-0.88%2B-61DAFB?logo=react&logoColor=white) [Node](https://img.shields.io/badge/Node.js-22.11%2B-339933?logo=node.js&logoColor=white) [Expo](https://img.shields.io/badge/Expo-SDK%20latest-000020?logo=expo&logoColor=white) [Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS-blue) [License](https://img.shields.io/badge/License-MIT-green)

> **Last updated:** December 2026 · React Native 0.88 stable (0.89 in RC) · New Architecture only · Hermes V1 default

---

## 📚 Table of Contents

1. [📅 Daily Use Master Guide (Roz ka kaam — sab ek jagah)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#0--daily-use-master-guide-roz-ka-kaam--sab-ek-jagah)
2. [How To Use This Guide](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#1-how-to-use-this-guide)
3. [Release Lifecycle Overview](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2-release-lifecycle-overview)
4. [Environment Setup (macOS / Windows / Linux)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3-environment-setup)
5. [Verify Your Environment](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#4-verify-your-environment)
6. [Create a New Project](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#5-create-a-new-project)
7. [Project Structure](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#6-project-structure)
8. [Running the App (Development)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#7-running-the-app-development)
9. [Metro Bundler Commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#8-metro-bundler-commands)
10. [Package Management (npm / Yarn / pnpm / Bun)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#9-package-management)
11. [Essential Libraries — Install Commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#10-essential-libraries--install-commands)
12. [iOS Commands (Xcode, CocoaPods, simctl)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#11-ios-commands)
13. [Android Commands (Gradle, ADB, Emulator, SDK)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#12-android-commands)
14. [Debugging & Logging](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#13-debugging--logging)
15. [Code Quality (TypeScript, ESLint, Prettier, Husky)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#14-code-quality)
16. [Testing (Unit, Component, E2E)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#15-testing)
17. [Environments & Configuration (dev / staging / prod)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#16-environments--configuration)
18. [Builds for Testing (QA / Beta Distribution)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#17-builds-for-testing-qa--beta-distribution)
19. [Production Builds (Signing & Release)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#18-production-builds)
20. [Publishing to the Stores](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#19-publishing-to-the-stores)
21. [Fastlane Automation](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#20-fastlane-automation)
22. [Expo & EAS — Complete Commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#21-expo--eas--complete-commands)
    - [21.3 Expo Dev Build — Daily Workflow (Kab rebuild chahiye, kab nahi)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#213-expo-dev-build--daily-workflow-kab-rebuild-chahiye-kab-nahi)
    - [21.4 Expo vs React Native CLI — Command Mapping](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#214-expo-vs-react-native-cli--command-mapping)
    - [21.5 Expo Lifecycle: Development → Testing → Production → Updates](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#215-expo-lifecycle-development--testing--production--updates)
    - [21.6 Expo Project Structure](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#216-expo-project-structure)
    - [21.7 app.json / app.config.ts — Complete Reference](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#217-appjson--appconfigts--complete-reference)
    - [21.8 Environments & App Variants (dev / staging / prod)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#218-environments--app-variants-dev--staging--prod)
    - [21.9 Expo Router — Complete Guide](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#219-expo-router--complete-guide)
    - [21.10 Expo SDK Components & Modules (install + code)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2110-expo-sdk-components--modules-install--code)
    - [21.11 Push Notifications with Expo](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2111-push-notifications-with-expo)
    - [21.12 Config Plugins](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2112-config-plugins)
    - [21.13 Testing in Expo](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2113-testing-in-expo)
    - [21.14 Debugging in Expo](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2114-debugging-in-expo)
    - [21.15 Production Builds with EAS](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2115-production-builds-with-eas)
    - [21.16 Store Submission with EAS Submit](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2116-store-submission-with-eas-submit)
    - [21.17 Updates: EAS Update, Runtime Versions & Rollouts](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2117-updates-eas-update-runtime-versions--rollouts)
    - [21.18 Upgrading Expo SDK](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2118-upgrading-expo-sdk)
    - [21.19 Expo Modules API (Native Code in Expo)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2119-expo-modules-api-native-code-in-expo)
    - [21.20 CI/CD: EAS Workflows & GitHub Actions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2120-cicd-eas-workflows--github-actions)
    - [21.21 Expo Web & EAS Hosting](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2121-expo-web--eas-hosting)
    - [21.22 Expo Troubleshooting](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#2122-expo-troubleshooting)
23. [Updates: Versioning, OTA & Upgrading React Native](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#22-updates-versioning-ota--upgrading-react-native)
24. [Native Modules, Turbo Modules & Fabric Components](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#23-native-modules-turbo-modules--fabric-components)
25. [Performance, Bundling & Profiling](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#24-performance-bundling--profiling)
26. [CI/CD with GitHub Actions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#25-cicd-with-github-actions)
27. [Git Workflow for React Native Projects](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#26-git-workflow-for-react-native-projects)
28. [Clean, Reset & Troubleshooting](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#27-clean-reset--troubleshooting)
29. [Out-of-Tree Platforms (Web, Windows, macOS, TV)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#28-out-of-tree-platforms)
30. [Keyboard Shortcuts](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#29-keyboard-shortcuts)
31. [A → Z Command Index (Cheat Sheet)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#30-a--z-command-index-cheat-sheet)
32. [🎯 Interview Guidebook (2–6 Years Experience)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#31--interview-guidebook-26-years-experience)
33. [Useful Links](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#32-useful-links)

---

## 0\. 📅 Daily Use Master Guide \(Roz ka kaam — sab ek jagah\)

> Ye section **roz** kaam aata hai. Subah se shaam tak jo commands aur code chahiye — sab yahan hai. Detail chahiye to neeche ke sections dekho.

### 0.1 Contents

- [0.2 Subah ka start (Morning routine)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#02-subah-ka-start-morning-routine)
- [0.3 Daily commands — kaam ke hisaab se](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#03-daily-commands--kaam-ke-hisaab-se)
- [0.4 Kab rebuild chahiye — Expo + Bare CLI dono](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#04-kab-rebuild-chahiye--expo--bare-cli-dono)
- [0.5 Terminal basics (Windows / Mac / Linux)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#05-terminal-basics-windows--mac--linux)
- [0.6 Git — roz ke commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#06-git--roz-ke-commands)
- [0.7 ADB & Emulator — roz ke commands](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#07-adb--emulator--roz-ke-commands)
- [0.8 Debugging — roz ka tareeka](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#08-debugging--roz-ka-tareeka)
- [0.9 Dost / client / tester ko app bhejna](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#09-dost--client--tester-ko-app-bhejna)
- [0.10 Daily use code snippets (copy-paste ready)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#010-daily-use-code-snippets-copy-paste-ready)
- [0.11 VS Code shortcuts & extensions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#011-vs-code-shortcuts--extensions)
- [0.12 Shaam ka end (End-of-day routine)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#012-shaam-ka-end-end-of-day-routine)
- [0.13 Weekly / monthly maintenance](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#013-weekly--monthly-maintenance)
- [0.14 Emergency fixes — jab kuch na chale](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#014-emergency-fixes--jab-kuch-na-chale)

---

### 0.2 Subah ka start (Morning routine)

#### 🅰️ Expo project (dev build)

```
cd ~/projects/NutriTrack              # project folder mein jao
git pull                              # team ka latest code lo
npm install                           # agar package.json badla ho
npx expo install --check              # versions theek hain?
npx expo start --dev-client           # server start
# Phone mein dev app kholo → server tap karo / QR scan karo
```

#### 🅱️ Bare React Native CLI project

```
cd ~/projects/MyApp
git pull
npm install
cd ios && bundle exec pod install && cd ..   # 🍎 sirf agar Podfile / native package badla
npm start                                    # Terminal 1: Metro
npm run android                              # Terminal 2: Android
npm run ios                                  # Terminal 2: iOS 🍎
```

#### 🅲 Agar git pull mein native changes aaye (package.json / app.json / android / ios badle)

```
# Expo
npm install
npx expo prebuild --clean          # CNG use karte ho to
npx expo run:android               # dev app rebuild

# Bare
npm install
npx pod-install
npx react-native run-android
npx react-native run-ios
```

> 💡 **Check karo kya badla:** `git diff HEAD@{1} --stat` — agar `package.json`, `app.json`, `android/`, `ios/` dikhe to rebuild karo.

---

### 0.3 Daily commands — kaam ke hisaab se

| Kaam                    | Expo                                                         | Bare RN CLI                                             |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| Server start            | `npx expo start --dev-client`                                | `npm start`                                             |
| Cache clear karke start | `npx expo start --dev-client -c`                             | `npm start -- --reset-cache`                            |
| Android par chalao      | `npx expo run:android` / terminal mein `a`                   | `npm run android`                                       |
| Specific Android device | `npx expo run:android --device`                              | `npx react-native run-android --list-devices`           |
| iOS par chalao 🍎       | `npx expo run:ios` / `i`                                     | `npm run ios`                                           |
| Specific simulator 🍎   | `npx expo run:ios --device`                                  | `npx react-native run-ios --simulator "iPhone 17 Pro"`  |
| Expo Go mein chalao     | `npx expo start --go`                                        | —                                                       |
| Reload                  | `r`                                                          | `r`                                                     |
| Dev menu                | `m` / shake                                                  | `d` / shake                                             |
| Debugger                | `j`                                                          | `j`                                                     |
| Package add (JS)        | `npx expo install axios`                                     | `npm i axios`                                           |
| Package add (native)    | `npx expo install expo-camera` → rebuild                     | `npm i react-native-mmkv` → `npx pod-install` → rebuild |
| Dev dependency add      | `npm i -D <pkg>`                                             | `npm i -D <pkg>`                                        |
| Package hatao           | `npm uninstall <pkg>`                                        | `npm uninstall <pkg>` → `npx pod-install`               |
| Version mismatch fix    | `npx expo install --fix`                                     | `npm outdated`                                          |
| Health check            | `npx expo-doctor`                                            | `npx react-native doctor`                               |
| Lint                    | `npx expo lint` / `npm run lint`                             | `npm run lint`                                          |
| Type check              | `npx tsc --noEmit`                                           | `npx tsc --noEmit`                                      |
| Format                  | `npx prettier --write .`                                     | `npx prettier --write .`                                |
| Tests                   | `npx jest` / `npx jest --watch`                              | `npx jest`                                              |
| Logs Android            | terminal mein hi dikhte hain / `adb logcat -s ReactNativeJS` | `npx react-native log-android`                          |
| Logs iOS 🍎             | terminal                                                     | `npx react-native log-ios`                              |
| Native folders fresh    | `npx expo prebuild --clean`                                  | —                                                       |
| Clean Android           | `cd android && ./gradlew clean && cd ..`                     | same                                                    |
| Port busy               | `npx kill-port 8081`                                         | same                                                    |
| Server band             | `Ctrl + C`                                                   | `Ctrl + C`                                              |
| Test APK banao          | `eas build -p android --profile preview`                     | `cd android && ./gradlew assembleRelease`               |
| JS update push (OTA)    | `eas update --branch preview -m "msg"`                       | (EAS Update / hot-updater)                              |

**Package.json scripts jo roz kaam aate hain (Expo):**

```
{
  "scripts": {
    "start": "expo start --dev-client",
    "start:clear": "expo start --dev-client -c",
    "start:go": "expo start --go",
    "start:tunnel": "expo start --dev-client --tunnel",
    "android": "expo run:android",
    "android:device": "expo run:android --device",
    "ios": "expo run:ios",
    "prebuild": "expo prebuild --clean",
    "lint": "expo lint",
    "typecheck": "tsc --noEmit",
    "format": "prettier --write .",
    "test": "jest --watch",
    "doctor": "npx expo-doctor",
    "fix": "npx expo install --fix",
    "build:dev": "eas build --profile development --platform android",
    "build:preview": "eas build --profile preview --platform android",
    "build:prod": "eas build --profile production --platform all",
    "update:preview": "eas update --branch preview",
    "usb": "adb reverse tcp:8081 tcp:8081"
  }
}
```

Phir bas: `npm start`, `npm run start:clear`, `npm run android`, `npm run usb` ...

---

### 0.4 Kab rebuild chahiye — Expo + Bare CLI dono

| Kya badla                             | Expo (dev build)                                              | Bare RN CLI                                                                                             |
| ------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| JS/TSX code, styles, screens, hooks   | Kuch nahi (Fast Refresh)                                      | Kuch nahi (Fast Refresh)                                                                                |
| Pure JS package (axios, zustand, zod) | `npx expo install <pkg>` + `r`                                | `npm i <pkg>` + `r`                                                                                     |
| `.env` value                          | `npx expo start --dev-client -c`                              | `react-native-config`: **rebuild** (native mein jaata hai) · babel-dotenv: `npm start -- --reset-cache` |
| babel / metro config                  | `npx expo start --dev-client -c`                              | `npm start -- --reset-cache`                                                                            |
| Native package                        | `npx expo run:android`                                        | `npx pod-install` + `npm run android` / `npm run ios`                                                   |
| Permissions                           | app.json → `npx expo prebuild --clean` → run                  | `AndroidManifest.xml` / `Info.plist` → rebuild                                                          |
| App name / icon / splash              | app.json → prebuild --clean → run                             | native files → rebuild                                                                                  |
| Package name / bundle id              | app.json → prebuild --clean → run (purana app uninstall karo) | build.gradle / Xcode → rebuild                                                                          |
| Fonts (expo-font / useFonts)          | Kuch nahi                                                     | —                                                                                                       |
| Fonts (native linked)                 | plugin → prebuild → run                                       | `npx react-native-asset` → rebuild                                                                      |
| RN / SDK upgrade                      | `npx expo install expo@latest --fix` → prebuild --clean → run | Upgrade Helper → `npm i` → pods → rebuild                                                               |

---

### 0.5 Terminal basics (Windows / Mac / Linux)

| Kaam                       | Mac / Linux (bash/zsh)                         | Windows (PowerShell)                          | Windows (CMD)                 |
| -------------------------- | ---------------------------------------------- | --------------------------------------------- | ----------------------------- | -------------- |
| Current folder             | `pwd`                                          | `pwd` / `Get-Location`                        | `cd`                          |
| Files list                 | `ls` / `ls -la`                                | `ls` / `dir`                                  | `dir`                         |
| Folder mein jao            | `cd folder`                                    | `cd folder`                                   | `cd folder`                   |
| Ek level upar              | `cd ..`                                        | `cd ..`                                       | `cd ..`                       |
| Home                       | `cd ~`                                         | `cd ~`                                        | `cd %USERPROFILE%`            |
| Folder banao               | `mkdir src/components` / `mkdir -p a/b/c`      | `mkdir a\b\c`                                 | `mkdir a\b\c`                 |
| File banao                 | `touch App.tsx`                                | `New-Item App.tsx`                            | `type nul > App.tsx`          |
| File delete                | `rm file.txt`                                  | `Remove-Item file.txt`                        | `del file.txt`                |
| Folder delete              | `rm -rf node_modules`                          | `Remove-Item -Recurse -Force node_modules`    | `rmdir /s /q node_modules`    |
| Copy                       | `cp a.txt b.txt` / `cp -r src dst`             | `Copy-Item a.txt b.txt`                       | `copy a.txt b.txt`            |
| Move / rename              | `mv old new`                                   | `Move-Item old new`                           | `move old new`                |
| File padho                 | `cat file.txt`                                 | `Get-Content file.txt`                        | `type file.txt`               |
| Search text                | `grep -rn "useState" src/`                     | `Select-String -Path src\* -Pattern useState` | `findstr /s "useState" src\*` |
| File dhundo                | `find . -name "*.tsx"`                         | `Get-ChildItem -Recurse -Filter *.tsx`        | `dir /s *.tsx`                |
| VS Code mein kholo         | `code .`                                       | `code .`                                      | `code .`                      |
| Finder/Explorer mein kholo | `open .` (Mac) / `xdg-open .`                  | `explorer .`                                  | `explorer .`                  |
| Screen clear               | `clear` / `Cmd+K`                              | `cls` / `clear`                               | `cls`                         |
| Pichla command             | `↑` arrow · `history`                          | `↑` · `Get-History`                           | `↑` · `doskey /history`       |
| Command search             | `Ctrl + R`                                     | `Ctrl + R` (PSReadLine)                       | —                             |
| Command roko               | `Ctrl + C`                                     | `Ctrl + C`                                    | `Ctrl + C`                    |
| Port pe kaun hai           | `lsof -i :8081`                                | `Get-NetTCPConnection -LocalPort 8081`        | `netstat -ano                 | findstr :8081` |
| Process kill               | `kill -9 <PID>`                                | `Stop-Process -Id <PID> -Force`               | `taskkill /PID <PID> /F`      |
| IP address dekho           | `ipconfig getifaddr en0` (Mac) / `hostname -I` | `ipconfig`                                    | `ipconfig`                    |
| Env variable set (temp)    | `export API_URL=x`                             | `$env:API_URL="x"`                            | `set API_URL=x`               |
| Env variable dekho         | `echo $ANDROID_HOME`                           | `echo $env:ANDROID_HOME`                      | `echo %ANDROID_HOME%`         |
| Shell config reload        | `source ~/.zshrc`                              | `. $PROFILE`                                  | terminal restart              |
| Command ka path            | `which node`                                   | `Get-Command node`                            | `where node`                  |
| Disk space                 | `df -h`                                        | `Get-PSDrive`                                 | `dir`                         |
| Folder size                | `du -sh node_modules`                          | `(gci node_modules -r                         | measure Length -s).Sum/1MB`   | —              |

---

### 0.6 Git — roz ke commands

```
# ── Setup (ek baar) ─────────────────────────────
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.autocrlf input          # Mac/Linux
git config --global core.autocrlf true           # Windows
git config --list

# ── Naya repo / clone ───────────────────────────
git init
git clone https://github.com/user/repo.git
git clone git@github.com:user/repo.git           # SSH
git remote add origin https://github.com/user/repo.git
git remote -v

# ── Roz ka flow ─────────────────────────────────
git status                                       # kya badla
git pull                                         # latest lo
git checkout -b feature/login                    # naya branch
git switch -c feature/login                      # same (naya tareeka)
git add .                                        # sab stage
git add src/screens/Login.tsx                    # ek file
git commit -m "feat: add login screen"
git push -u origin feature/login                 # pehli baar push
git push                                         # baad mein

# ── Dekhna ──────────────────────────────────────
git diff                                         # unstaged changes
git diff --staged                                # staged changes
git log --oneline --graph --all
git log -5
git show <commit>
git blame src/App.tsx                            # kis line ko kisne likha

# ── Branch ──────────────────────────────────────
git branch                                       # local branches
git branch -a                                    # sab (remote bhi)
git switch main
git checkout main
git merge feature/login
git rebase main
git branch -d feature/login                      # delete (merged)
git branch -D feature/login                      # force delete
git push origin --delete feature/login           # remote branch delete
git fetch --prune                                # deleted remote branches saaf

# ── Galti theek karna ───────────────────────────
git restore src/App.tsx                          # file ke changes discard
git restore --staged src/App.tsx                 # unstage
git commit --amend -m "new message"              # last commit message badlo
git commit --amend --no-edit                     # last commit mein aur changes add
git reset --soft HEAD~1                          # last commit undo (changes rakho)
git reset --hard HEAD~1                          # ⚠️ last commit + changes delete
git revert <commit>                              # safe undo (naya commit)
git reflog                                       # kho gaya commit wapas dhundo
git clean -fd                                    # ⚠️ untracked files delete

# ── Stash (kaam side mein rakho) ────────────────
git stash
git stash -u                                     # untracked bhi
git stash list
git stash pop
git stash apply stash@{1}
git stash drop

# ── Tags / releases ─────────────────────────────
git tag v1.2.0
git push origin v1.2.0
git push --tags

# ── Cherry-pick / conflicts ─────────────────────
git cherry-pick <commit>
git merge --abort
git rebase --abort
git rebase --continue

# ── GitHub CLI ──────────────────────────────────
gh auth login
gh repo create MyApp --private --source=. --push
gh pr create --fill
gh pr list
gh pr checkout 42
gh pr merge 42 --squash
gh issue list
gh release create v1.2.0 --generate-notes
gh run list                                      # GitHub Actions runs
gh run watch
```

**Commit message prefixes:** `feat:` · `fix:` · `chore:` · `refactor:` · `style:` · `docs:` · `test:` · `perf:` · `build:` · `ci:`

---

### 0.7 ADB & Emulator — roz ke commands

```
adb devices                                      # phone connected hai?
adb kill-server && adb start-server              # device offline / unauthorized ho to
adb reverse tcp:8081 tcp:8081                    # USB se Metro
adb install -r app.apk                           # APK install / update
adb uninstall com.yourname.nutritrack            # app hatao
adb shell pm clear com.yourname.nutritrack       # app data clear (fresh login test)
adb shell input keyevent 82                      # dev menu
adb logcat -s ReactNativeJS                      # JS logs
adb logcat *:E                                   # sirf errors
adb exec-out screencap -p > screen.png           # screenshot
adb shell screenrecord /sdcard/demo.mp4          # screen record (Ctrl+C to stop)
adb pull /sdcard/demo.mp4                        # PC par lao
adb shell am start -a android.intent.action.VIEW -d "nutritrack://home"   # deep link test
adb pair <IP>:<PORT> && adb connect <IP>:<PORT>  # wireless debugging

emulator -list-avds                              # emulators list
emulator -avd Pixel_9_API_36                     # emulator start
emulator -avd Pixel_9_API_36 -wipe-data          # factory reset
emulator -avd Pixel_9_API_36 -no-snapshot-load   # cold boot
emulator -avd Pixel_9_API_36 -dns-server 8.8.8.8 # internet na chale to
adb emu kill                                     # emulator band

# 🍎 iOS Simulator
open -a Simulator
xcrun simctl list devices booted
xcrun simctl openurl booted "nutritrack://home"
xcrun simctl io booted screenshot shot.png
xcrun simctl erase all
```

---

### 0.8 Debugging — roz ka tareeka

| Problem                      | Kya karo                                                  |
| ---------------------------- | --------------------------------------------------------- |
| Variable ki value dekhni hai | `console.log('user', user)` → terminal / DevTools Console |
| Object achhe se dekhna       | `console.log(JSON.stringify(data, null, 2))`              |
| Table mein dekhna            | `console.table(list)`                                     |
| Code rokna hai               | `debugger;` likho + `j` se DevTools kholo                 |
| Breakpoint                   | DevTools → Sources → line number click                    |
| Component props/state        | DevTools → Components tab                                 |
| Slow screen                  | DevTools → Profiler → record                              |
| API request dekhni           | DevTools → Network tab (recent RN versions)               |
| FPS / memory                 | Dev menu → Perf Monitor                                   |
| UI element inspect           | Dev menu → Element Inspector                              |
| Red screen error             | Stack trace padho → file:line pe jao                      |
| Yellow box warning           | Padho, fix karo; temporary: `LogBox.ignoreLogs(['...'])`  |
| Native crash (app band)      | `adb logcat *:E` / Xcode console                          |

```
// Sirf development mein log
if (__DEV__) console.log('debug info', data);

// Warnings chhupana (temporary)
import { LogBox } from 'react-native';
LogBox.ignoreLogs(['Non-serializable values']);
```

---

### 0.9 Dost / client / tester ko app bhejna

```
# ── Expo (sabse aasaan) ─────────────────────────
eas build -p android --profile preview          # APK link milega → share karo
eas build -p ios --profile preview              # internal distribution (registered iPhones)
eas update --branch preview -m "bug fix"        # sirf JS change → bina naye build ke

# ── Bare RN ─────────────────────────────────────
cd android && ./gradlew assembleRelease && cd ..
# APK: android/app/build/outputs/apk/release/app-release.apk → WhatsApp/Drive par bhejo

# ── Firebase App Distribution ───────────────────
firebase appdistribution:distribute app-release.apk --app <APP_ID> --groups testers

# ── Play Store internal testing ────────────────
cd android && ./gradlew bundleRelease && cd ..  # AAB upload karo Play Console mein
```

---

### 0.10 Daily use code snippets (copy-paste ready)

#### 1\. Basic screen component

```
import { View, Text, StyleSheet } from 'react-native';

export default function HomeScreen() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Hello NutriTrack 👋</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#fff' },
  title: { fontSize: 24, fontWeight: '700' },
});
```

#### 2\. useState \+ Pressable button

```
import { useState } from 'react';
import { Pressable, Text } from 'react-native';

const [count, setCount] = useState(0);

<Pressable
  onPress={() => setCount(c => c + 1)}
  style={({ pressed }) => ({ padding: 12, borderRadius: 8, backgroundColor: pressed ? '#ddd' : '#eee' })}
>
  <Text>Count: {count}</Text>
</Pressable>
```

#### 3\. API call with loading & error \(useEffect\)

```
import { useEffect, useState } from 'react';
import { ActivityIndicator, Text } from 'react-native';

type Food = { id: number; name: string; calories: number };

export function useFoods() {
  const [data, setData] = useState<Food[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    (async () => {
      try {
        const res = await fetch(`${process.env.EXPO_PUBLIC_API_URL}/foods`, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        setData(await res.json());
      } catch (e: any) {
        if (e.name !== 'AbortError') setError(e.message);
      } finally {
        setLoading(false);
      }
    })();
    return () => controller.abort();
  }, []);

  return { data, loading, error };
}

// Use:
// const { data, loading, error } = useFoods();
// if (loading) return <ActivityIndicator />;
// if (error) return <Text>{error}</Text>;
```

#### 4\. FlatList

```
<FlatList
  data={data}
  keyExtractor={item => String(item.id)}
  renderItem={({ item }) => <Text>{item.name} — {item.calories} kcal</Text>}
  ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: '#eee' }} />}
  ListEmptyComponent={<Text>Kuch nahi mila</Text>}
  refreshing={refreshing}
  onRefresh={onRefresh}
  onEndReached={loadMore}
  onEndReachedThreshold={0.5}
/>
```

#### 5\. TextInput \(form\)

```
const [email, setEmail] = useState('');

<TextInput
  value={email}
  onChangeText={setEmail}
  placeholder="Email"
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
  style={{ borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 12 }}
/>
<TextInput placeholder="Password" secureTextEntry />
```

#### 6\. Image \(local \+ remote\)

```
<Image source={require('../assets/logo.png')} style={{ width: 100, height: 100 }} />
<Image source={{ uri: 'https://picsum.photos/200' }} style={{ width: 200, height: 200 }} resizeMode="cover" />

// Expo (better caching):
import { Image } from 'expo-image';
<Image source="https://picsum.photos/200" style={{ width: 200, height: 200 }} contentFit="cover" transition={200} />
```

#### 7\. Alert\, Modal\, ActivityIndicator

```
import { Alert, Modal, ActivityIndicator } from 'react-native';

Alert.alert('Delete?', 'Pakka delete karna hai?', [
  { text: 'Cancel', style: 'cancel' },
  { text: 'Delete', style: 'destructive', onPress: () => remove() },
]);

<Modal visible={open} animationType="slide" transparent onRequestClose={() => setOpen(false)}>
  {/* content */}
</Modal>

<ActivityIndicator size="large" />
```

#### 8\. Safe area \+ ScrollView \+ Keyboard

```
import { SafeAreaView } from 'react-native-safe-area-context';
import { KeyboardAvoidingView, Platform, ScrollView } from 'react-native';

<SafeAreaView style={{ flex: 1 }}>
  <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === 'ios' ? 'padding' : undefined}>
    <ScrollView keyboardShouldPersistTaps="handled" contentContainerStyle={{ padding: 16 }}>
      {/* form */}
    </ScrollView>
  </KeyboardAvoidingView>
</SafeAreaView>
```

#### 9\. Expo Router navigation

```
// app/_layout.tsx
import { Stack } from 'expo-router';
export default function Layout() {
  return <Stack />;
}

// navigate
import { Link, router, useLocalSearchParams } from 'expo-router';
<Link href="/profile">Profile</Link>
<Link href={{ pathname: '/food/[id]', params: { id: '42' } }}>Food 42</Link>
router.push('/settings');
router.replace('/login');
router.back();

// app/food/[id].tsx
const { id } = useLocalSearchParams<{ id: string }>();
```

#### 10\. React Navigation \(bare RN\)

```
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

type RootStack = { Home: undefined; Details: { id: string } };
const Stack = createNativeStackNavigator<RootStack>();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} />
        <Stack.Screen name="Details" component={DetailsScreen} />
      </Stack.Navigator>
    </NavigationContainer>
  );
}

// navigation.navigate('Details', { id: '42' });  route.params.id
```

#### 11\. AsyncStorage / MMKV / SecureStore

```
import AsyncStorage from '@react-native-async-storage/async-storage';
await AsyncStorage.setItem('user', JSON.stringify(user));
const user = JSON.parse((await AsyncStorage.getItem('user')) ?? 'null');
await AsyncStorage.removeItem('user');

import { createMMKV } from 'react-native-mmkv';   // v4 API (older versions: new MMKV())
const storage = createMMKV();
storage.set('theme', 'dark');
const theme = storage.getString('theme');

import * as SecureStore from 'expo-secure-store';      // tokens ke liye
await SecureStore.setItemAsync('token', token);
const token = await SecureStore.getItemAsync('token');
```

#### 12\. Zustand global store

```
import { create } from 'zustand';

type CartState = { items: string[]; add: (id: string) => void; clear: () => void };

export const useCart = create<CartState>(set => ({
  items: [],
  add: id => set(s => ({ items: [...s.items, id] })),
  clear: () => set({ items: [] }),
}));

// const items = useCart(s => s.items);   const add = useCart(s => s.add);
```

#### 13\. Axios API client with token

```
import axios from 'axios';
import * as SecureStore from 'expo-secure-store';

export const api = axios.create({ baseURL: process.env.EXPO_PUBLIC_API_URL, timeout: 15000 });

api.interceptors.request.use(async config => {
  const token = await SecureStore.getItemAsync('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(
  r => r,
  err => {
    if (err.response?.status === 401) { /* logout / refresh token */ }
    return Promise.reject(err);
  },
);
```

#### 14\. TanStack Query

```
import { QueryClient, QueryClientProvider, useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
const queryClient = new QueryClient();
// <QueryClientProvider client={queryClient}><App /></QueryClientProvider>

const { data, isLoading, error, refetch } = useQuery({
  queryKey: ['foods'],
  queryFn: () => api.get('/foods').then(r => r.data),
});

const qc = useQueryClient();
const addFood = useMutation({
  mutationFn: (food: Food) => api.post('/foods', food),
  onSuccess: () => qc.invalidateQueries({ queryKey: ['foods'] }),
});
```

#### 15\. Platform / Dimensions / Linking / Share

```
import { Platform, useWindowDimensions, Linking, Share } from 'react-native';

const isIOS = Platform.OS === 'ios';
const padding = Platform.select({ ios: 20, android: 16 });
const { width, height } = useWindowDimensions();

Linking.openURL('https://nutritrack.app');
Linking.openURL('tel:+919999999999');
Linking.openURL('mailto:help@nutritrack.app');
Linking.openSettings();

await Share.share({ message: 'Try NutriTrack! https://nutritrack.app' });
```

#### 16\. App foreground / background\, internet status

```
import { AppState } from 'react-native';
import NetInfo from '@react-native-community/netinfo';

useEffect(() => {
  const sub = AppState.addEventListener('change', s => {
    if (s === 'active') refetch();
  });
  return () => sub.remove();
}, []);

useEffect(() => NetInfo.addEventListener(state => setOnline(!!state.isConnected)), []);
```

#### 17\. Dark mode

```
import { useColorScheme } from 'react-native';
const scheme = useColorScheme();   // 'light' | 'dark'
const colors = scheme === 'dark' ? { bg: '#000', text: '#fff' } : { bg: '#fff', text: '#000' };
```

#### 18\. Environment variables

```
# .env  (Expo)
EXPO_PUBLIC_API_URL=https://api.nutritrack.app
```

```
const url = process.env.EXPO_PUBLIC_API_URL;   // change ke baad: npx expo start --dev-client -c
```

#### 19\. Custom fonts \(Expo\)

```
import { useFonts } from 'expo-font';
import * as SplashScreen from 'expo-splash-screen';
SplashScreen.preventAutoHideAsync();

const [loaded] = useFonts({ Inter: require('../assets/fonts/Inter.ttf') });
useEffect(() => { if (loaded) SplashScreen.hideAsync(); }, [loaded]);
if (!loaded) return null;
```

#### 20\. Permissions \(Expo example — camera / location\)

```
import { useCameraPermissions } from 'expo-camera';
import * as Location from 'expo-location';

const [permission, requestPermission] = useCameraPermissions();
if (!permission?.granted) await requestPermission();

const { status } = await Location.requestForegroundPermissionsAsync();
if (status === 'granted') {
  const loc = await Location.getCurrentPositionAsync({});
}
```

```
// app.json → permissions badle to: npx expo prebuild --clean → npx expo run:android
{
  "expo": {
    "plugins": [
      ["expo-camera", { "cameraPermission": "Food photo lene ke liye camera chahiye" }],
      ["expo-location", { "locationWhenInUsePermission": "Nearby restaurants dikhane ke liye" }]
    ]
  }
}
```

#### 21\. Debounce search \(custom hook\)

```
function useDebounce<T>(value: T, delay = 400) {
  const [v, setV] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setV(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return v;
}
// const q = useDebounce(search);  useEffect(() => { fetchResults(q) }, [q]);
```

#### 22\. Basic test \(Jest \+ RNTL\)

```
import { render, screen, fireEvent } from '@testing-library/react-native';
import Counter from '../Counter';

test('count badhta hai', () => {
  render(<Counter />);
  fireEvent.press(screen.getByText(/Count/));
  expect(screen.getByText('Count: 1')).toBeOnTheScreen();
});
```

---

### 0.11 VS Code shortcuts & extensions

| Kaam                      | Windows / Linux        | Mac                    |
| ------------------------- | ---------------------- | ---------------------- |
| File dhundo               | `Ctrl + P`             | `Cmd + P`              |
| Command palette           | `Ctrl + Shift + P`     | `Cmd + Shift + P`      |
| Poore project mein search | `Ctrl + Shift + F`     | `Cmd + Shift + F`      |
| Terminal kholo            | `` Ctrl + ` ``         | `` Ctrl + ` ``         |
| Naya terminal             | `` Ctrl + Shift + ` `` | `` Ctrl + Shift + ` `` |
| Format document           | `Shift + Alt + F`      | `Shift + Option + F`   |
| Line copy neeche          | `Shift + Alt + ↓`      | `Shift + Option + ↓`   |
| Line move                 | `Alt + ↑/↓`            | `Option + ↑/↓`         |
| Multi-cursor (same word)  | `Ctrl + D`             | `Cmd + D`              |
| Comment                   | `Ctrl + /`             | `Cmd + /`              |
| Definition pe jao         | `F12`                  | `F12`                  |
| Rename symbol             | `F2`                   | `F2`                   |
| Quick fix / auto import   | `Ctrl + .`             | `Cmd + .`              |
| Sidebar toggle            | `Ctrl + B`             | `Cmd + B`              |
| Save all                  | `Ctrl + K S`           | `Cmd + Option + S`     |

**Recommended extensions:** ESLint · Prettier · Expo Tools · React Native Tools · Error Lens · GitLens · Path IntelliSense · Auto Rename Tag · Tailwind CSS IntelliSense (NativeWind) · DotENV · Pretty TypeScript Errors
`.vscode/settings.json`:

```
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": { "source.fixAll.eslint": "explicit", "source.organizeImports": "explicit" },
  "typescript.preferences.importModuleSpecifier": "non-relative"
}
```

---

### 0.12 Shaam ka end (End-of-day routine)

```
npx tsc --noEmit                      # type errors?
npm run lint                          # lint errors?
npx jest                              # tests pass?
git status
git add .
git commit -m "feat: food log screen + API integration"
git push
# Ctrl + C → Metro / Expo server band
adb emu kill                          # emulator band (optional)
```

> 💡 Kaam adhoora hai? `git stash` ya WIP commit: `git commit -m "wip: food search"` (baad mein `git commit --amend`).

---

### 0.13 Weekly / monthly maintenance

```
# Weekly
npm outdated                          # purane packages
npx expo install --check              # Expo: compatible versions
npm audit                             # security issues
npm audit fix
npx expo-doctor                       # Expo health
git fetch --prune                     # deleted branches saaf
git branch --merged | grep -v main    # merged branches → delete karo

# Monthly
npx npm-check-updates -i              # interactive updates
nvm install --lts && nvm use --lts    # Node update
sdkmanager --update                   # Android SDK update
brew upgrade                          # 🍎 tools update
xcrun simctl delete unavailable       # 🍎 purane simulators hatao
npm cache verify
cd android && ./gradlew --stop && cd ..
rm -rf ~/Library/Developer/Xcode/DerivedData   # 🍎 disk space wapas
# Release notes padho: React Native blog + Expo changelog
```

---

### 0.14 Emergency fixes — jab kuch na chale

Step by step try karo (upar se neeche):

```
# 1️⃣ Reload
#    terminal mein r

# 2️⃣ Cache clear
npx expo start --dev-client -c                 # Expo
npm start -- --reset-cache                     # Bare

# 3️⃣ Port / process issue
npx kill-port 8081
adb kill-server && adb start-server
adb reverse tcp:8081 tcp:8081

# 4️⃣ node_modules fresh
rm -rf node_modules && npm install             # Mac/Linux
Remove-Item -Recurse -Force node_modules; npm install   # 🪟 PowerShell
npx expo install --fix                         # Expo

# 5️⃣ Native fresh
npx expo prebuild --clean && npx expo run:android            # Expo
cd android && ./gradlew clean && cd .. && npm run android    # Bare
cd ios && rm -rf Pods Podfile.lock && bundle exec pod install && cd ..   # 🍎

# 6️⃣ App uninstall + reinstall
adb uninstall com.yourname.nutritrack
npx expo run:android

# 7️⃣ Nuclear 🔥
watchman watch-del-all
rm -rf node_modules android/app/build ios/Pods ios/build $TMPDIR/metro-*
npm install
npx expo prebuild --clean       # Expo
npx expo run:android
```

> Phir bhi na chale → error message **poora** copy karo → Google / GitHub Issues / Expo Discord / Stack Overflow par search karo. Section [27](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#27-clean-reset--troubleshooting) mein common errors ki table bhi hai.

---

## 1\. How To Use This Guide

| Symbol      | Meaning                                        |
| ----------- | ---------------------------------------------- |
| 🟢          | Beginner — start here                          |
| 🟡          | Intermediate                                   |
| 🔴          | Advanced                                       |
| 🍎          | macOS / iOS only                               |
| 🤖          | Android only                                   |
| 🪟          | Windows specific                               |
| `MyApp`     | Replace with **your** project name             |
| `com.myapp` | Replace with **your** bundle ID / package name |

> 💡 All commands assume you are in the **project root** unless stated otherwise. On Windows, replace `./gradlew` with `gradlew` or `.\gradlew.bat`.

---

## 2\. Release Lifecycle Overview

```
┌─────────────┐    ┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ DEVELOPMENT │ ─▶ │   TESTING   │ ─▶ │  PRODUCTION  │ ─▶ │   UPDATES   │
└─────────────┘    └─────────────┘    └──────────────┘    └─────────────┘
 init, start,       jest, detox,        sign, bundle,       version bump,
 run-ios/android,   maestro, QA APK,    AAB / IPA,          OTA updates,
 debug, lint        TestFlight,         store upload        RN upgrades,
                    Firebase Dist.                          hotfixes
```

---

## 3\. Environment Setup

### 3.1 Common (all OS) 🟢

```
# Node.js (LTS, 22.11+ required by recent RN versions) — via nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
nvm install --lts
nvm use --lts
nvm alias default node
node -v
npm -v

# Enable Yarn / pnpm through Corepack (ships with Node)
corepack enable
corepack prepare yarn@stable --activate
corepack prepare pnpm@latest --activate
yarn -v
pnpm -v

# Java Development Kit 17 (required for Android builds)
java -version
javac -version
```

### 3.2 macOS 🍎

```
# Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core tools
brew install node
brew install watchman
brew install --cask zulu@17          # JDK 17
brew install cocoapods               # or: sudo gem install cocoapods
brew install ruby                    # optional, newer Ruby for Bundler
brew install --cask android-studio

# Xcode command-line tools
xcode-select --install
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
xcodebuild -version
xcrun simctl list                    # confirm simulators exist

# Bundler (Ruby gem manager used by RN iOS template)
gem install bundler
```

Add to `~/.zshrc` (or `~/.bash_profile`):

```
export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

```
source ~/.zshrc
echo $ANDROID_HOME
```

### 3.3 Windows 🪟

```
# Using Chocolatey (run PowerShell as Administrator)
choco install -y nodejs-lts microsoft-openjdk17

# Or using winget
winget install OpenJS.NodeJS.LTS
winget install Microsoft.OpenJDK.17
winget install Google.AndroidStudio

# Environment variables (PowerShell, user scope)
[Environment]::SetEnvironmentVariable("ANDROID_HOME", "$env:LOCALAPPDATA\Android\Sdk", "User")
# Add to PATH: %LOCALAPPDATA%\Android\Sdk\platform-tools
#              %LOCALAPPDATA%\Android\Sdk\emulator
#              %LOCALAPPDATA%\Android\Sdk\cmdline-tools\latest\bin

# Verify
echo $env:ANDROID_HOME
adb --version
```

> ⚠️ iOS apps **cannot** be built on Windows/Linux locally. Use a Mac, a cloud Mac, or **EAS Build**.

### 3.4 Linux 🐧

```
sudo apt update
sudo apt install -y openjdk-17-jdk watchman unzip git curl
sudo snap install android-studio --classic

# ~/.bashrc
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator:$ANDROID_HOME/platform-tools:$ANDROID_HOME/cmdline-tools/latest/bin

# KVM acceleration for emulator
sudo apt install -y qemu-kvm
sudo adduser $USER kvm
```

### 3.5 Android SDK packages (all OS) 🤖

```
sdkmanager --list
sdkmanager "platform-tools" "emulator"
sdkmanager "platforms;android-36" "build-tools;36.0.0"
sdkmanager "system-images;android-36;google_apis;x86_64"     # Intel/AMD
sdkmanager "system-images;android-36;google_apis;arm64-v8a"  # Apple Silicon
sdkmanager "ndk;27.1.12297006"                                # match your RN version's ndkVersion
sdkmanager "cmake;3.22.1"
sdkmanager --update
sdkmanager --licenses
```

> 💡 Check `android/build.gradle` → `compileSdkVersion`, `buildToolsVersion`, `ndkVersion` and install exactly those.

---

## 4\. Verify Your Environment

```
npx react-native doctor            # interactive health check + auto-fix
npx react-native info              # prints versions of OS, Node, SDKs, Xcode, etc. (paste into bug reports)
npx react-native config            # prints resolved project + dependency config (JSON)
npx expo-doctor                    # for Expo projects
```

---

## 5\. Create a New Project

### 5.1 React Native Community CLI (bare / "vanilla") 🟢

```
# Latest stable (TypeScript by default)
npx @react-native-community/cli@latest init MyApp

# Specific version
npx @react-native-community/cli@latest init MyApp --version 0.88.1
npx @react-native-community/cli@latest init MyApp --version latest
npx @react-native-community/cli@latest init MyApp --version next        # release candidate

# Useful flags
npx @react-native-community/cli@latest init MyApp \
  --package-name com.mycompany.myapp \   # Android package / iOS bundle id
  --title "My App" \                     # display name
  --directory ./my-app \                 # custom folder
  --pm yarn \                            # npm | yarn | bun
  --skip-install \                       # don't install node_modules
  --install-pods true \                  # install CocoaPods now
  --skip-git-init \                      # don't run git init
  --template <npm-package-or-url>        # custom template

cd MyApp
```

> ⚠️ `npx react-native init` (old global command) is **deprecated** — use the command above. ⚠️ Never install `react-native-cli` globally. Uninstall it: `npm uninstall -g react-native-cli @react-native-community/cli`

### 5.2 Expo (recommended framework by the RN team) 🟢

```
npx create-expo-app@latest MyApp
npx create-expo-app@latest MyApp --template                 # pick interactively
npx create-expo-app@latest MyApp --template blank
npx create-expo-app@latest MyApp --template blank-typescript
npx create-expo-app@latest MyApp --template tabs
npx create-expo-app@latest MyApp --template bare-minimum
npx create-expo-app@latest MyApp --example with-router
npx create-expo-app@latest MyApp --no-install
npx create-expo-app@latest MyApp --yes

cd MyApp
npx expo start
```

### 5.3 Library / Module scaffold 🔴

```
npx create-react-native-library@latest my-awesome-module
```

---

## 6\. Project Structure

```
MyApp/
├── android/                 # Native Android project (Gradle)
│   ├── app/
│   │   ├── build.gradle     # applicationId, versionCode, versionName, signing
│   │   └── src/main/AndroidManifest.xml
│   ├── gradle.properties    # newArchEnabled, hermesEnabled, signing vars
│   └── gradlew              # Gradle wrapper
├── ios/                     # Native iOS project (Xcode)
│   ├── MyApp/               # AppDelegate, Info.plist
│   ├── MyApp.xcworkspace    # ⚠️ ALWAYS open this, not .xcodeproj
│   └── Podfile
├── __tests__/               # Jest tests
├── App.tsx                  # Root component
├── index.js                 # AppRegistry entry
├── app.json                 # App name / display name
├── babel.config.js
├── metro.config.js
├── jest.config.js
├── tsconfig.json
├── .eslintrc.js / eslint.config.js
├── .prettierrc.js
├── .watchmanconfig
├── Gemfile                  # Ruby deps (CocoaPods version pin)
└── package.json
```

---

## 7\. Running the App \(Development\)

### 7.1 Start everything 🟢

```
npm start                      # = npx react-native start  (Metro)
npm run android                # = npx react-native run-android
npm run ios                    # = npx react-native run-ios
```

### 7.2 `run-android` — all useful flags 🤖

```
npx react-native run-android
npx react-native run-android --list-devices                 # pick from list
npx react-native run-android --interactive                  # -i : choose device / build type
npx react-native run-android --deviceId emulator-5554       # specific device (see `adb devices`)
npx react-native run-android --mode debug
npx react-native run-android --mode release                 # needs signing config
npx react-native run-android --mode stagingDebug            # flavor + type
npx react-native run-android --appId com.myapp.staging      # with applicationIdSuffix
npx react-native run-android --appIdSuffix staging
npx react-native run-android --main-activity MainActivity
npx react-native run-android --active-arch-only             # build only for connected device ABI (faster)
npx react-native run-android --port 8082                    # Metro on custom port
npx react-native run-android --no-packager                  # don't auto-start Metro
npx react-native run-android --tasks clean,installDebug     # custom Gradle tasks
npx react-native run-android --extra-params "--offline"
npx react-native run-android --binary-path ./app.apk        # install prebuilt APK
npx react-native run-android --user 10                      # Android work profile / user id
```

### 7.3 `run-ios` — all useful flags 🍎

```
npx react-native run-ios
npx react-native run-ios --list-devices
npx react-native run-ios --interactive                      # -i : choose scheme/device
npx react-native run-ios --simulator "iPhone 17 Pro"
npx react-native run-ios --simulator "iPad Pro 13-inch (M4)"
npx react-native run-ios --udid <SIMULATOR_OR_DEVICE_UDID>
npx react-native run-ios --device                           # first connected physical device
npx react-native run-ios --device "Rahul's iPhone"
npx react-native run-ios --mode Release
npx react-native run-ios --mode Debug
npx react-native run-ios --scheme MyApp-Staging
npx react-native run-ios --target MyAppStaging
npx react-native run-ios --port 8082
npx react-native run-ios --no-packager
npx react-native run-ios --verbose
npx react-native run-ios --binary-path ./build/MyApp.app
npx react-native run-ios --extra-params "-UseModernBuildSystem=YES"
npx react-native run-ios --force-pods                       # re-run pod install
```

### 7.4 Build without running

```
npx react-native build-android --mode release               # 🤖 runs Gradle assemble/bundle
npx react-native build-android --tasks bundleRelease
npx react-native build-ios --mode Release                   # 🍎 runs xcodebuild
npx react-native build-ios --scheme MyApp --mode Release
```

### 7.5 Running on a physical Android device 🤖

```
# 1. Enable Developer options + USB debugging on the phone
adb devices                                   # device must show "device", not "unauthorized"
adb reverse tcp:8081 tcp:8081                 # lets phone reach Metro over USB
npx react-native run-android

# Wireless debugging (Android 11+)
adb pair <IP>:<PAIR_PORT>                     # enter the pairing code from phone
adb connect <IP>:<PORT>
adb devices
```

### 7.6 Running on a physical iPhone 🍎

```
# 1. Open ios/MyApp.xcworkspace → Signing & Capabilities → pick your Team
# 2. Enable Developer Mode on iPhone (Settings → Privacy & Security)
xcrun xctrace list devices                    # list connected devices
xcrun devicectl list devices                  # Xcode 15+
npx react-native run-ios --device
```

---

## 8\. Metro Bundler Commands

```
npx react-native start                        # start Metro (port 8081)
npx react-native start --reset-cache          # 🔥 fixes most "weird" bundling errors
npx react-native start --port 8088
npx react-native start --host 0.0.0.0
npx react-native start --config ./metro.config.js
npx react-native start --max-workers 4
npx react-native start --no-interactive
npx react-native start --https --key ./key.pem --cert ./cert.pem
npx react-native start --client-logs          # stream console.log to terminal (where supported)

# Kill a stuck Metro / port 8081
lsof -i :8081                                 # macOS/Linux — find PID
kill -9 <PID>
npx kill-port 8081                            # cross-platform
netstat -ano | findstr :8081                  # 🪟
taskkill /PID <PID> /F                        # 🪟
```

### Metro interactive keys (while Metro is running)

| Key        | Action                         |
| ---------- | ------------------------------ |
| `r`        | Reload app                     |
| `d`        | Open Dev Menu on device        |
| `j`        | Open **React Native DevTools** |
| `i`        | Run on iOS                     |
| `a`        | Run on Android                 |
| `c`        | Clear terminal                 |
| `Ctrl + C` | Stop Metro                     |

---

## 9\. Package Management

| Task               | npm                           | Yarn                                              | pnpm                             | Bun                             |
| ------------------ | ----------------------------- | ------------------------------------------------- | -------------------------------- | ------------------------------- |
| Install all        | `npm install`                 | `yarn`                                            | `pnpm install`                   | `bun install`                   |
| Clean install (CI) | `npm ci`                      | `yarn install --immutable`                        | `pnpm install --frozen-lockfile` | `bun install --frozen-lockfile` |
| Add dep            | `npm i pkg`                   | `yarn add pkg`                                    | `pnpm add pkg`                   | `bun add pkg`                   |
| Add dev dep        | `npm i -D pkg`                | `yarn add -D pkg`                                 | `pnpm add -D pkg`                | `bun add -d pkg`                |
| Specific version   | `npm i pkg@1.2.3`             | `yarn add pkg@1.2.3`                              | `pnpm add pkg@1.2.3`             | `bun add pkg@1.2.3`             |
| Remove             | `npm uninstall pkg`           | `yarn remove pkg`                                 | `pnpm remove pkg`                | `bun remove pkg`                |
| Update             | `npm update`                  | `yarn up`                                         | `pnpm update`                    | `bun update`                    |
| Outdated           | `npm outdated`                | `yarn outdated` (v1) / `yarn upgrade-interactive` | `pnpm outdated`                  | `bun outdated`                  |
| Run script         | `npm run x`                   | `yarn x`                                          | `pnpm x`                         | `bun run x`                     |
| Why installed      | `npm explain pkg`             | `yarn why pkg`                                    | `pnpm why pkg`                   | `bun pm why pkg`                |
| Audit              | `npm audit` / `npm audit fix` | `yarn npm audit`                                  | `pnpm audit`                     | —                               |
| Dedupe             | `npm dedupe`                  | `yarn dedupe`                                     | `pnpm dedupe`                    | —                               |
| Cache clean        | `npm cache clean --force`     | `yarn cache clean`                                | `pnpm store prune`               | `bun pm cache rm`               |

```
# Expo projects: ALWAYS install native libs through expo so versions match the SDK
npx expo install react-native-reanimated react-native-gesture-handler
npx expo install --check        # list mismatched versions
npx expo install --fix          # fix them

# Patch a broken node_module
npm i -D patch-package
npx patch-package some-package  # creates patches/some-package+x.y.z.patch
# add "postinstall": "patch-package" to package.json scripts

# After adding ANY native library (bare RN):
cd ios && pod install && cd ..   # or: npx pod-install
```

---

## 10\. Essential Libraries — Install Commands

> Bare RN: run `npx pod-install` after each native library. Expo: use `npx expo install`.

```
# ── Navigation ──────────────────────────────────────────
npm i @react-navigation/native
npm i react-native-screens react-native-safe-area-context
npm i @react-navigation/native-stack
npm i @react-navigation/bottom-tabs
npm i @react-navigation/drawer react-native-gesture-handler react-native-reanimated
npx expo install expo-router                     # Expo file-based routing

# ── State management ────────────────────────────────────
npm i @reduxjs/toolkit react-redux
npm i zustand
npm i jotai
npm i mobx mobx-react-lite

# ── Data fetching / API ─────────────────────────────────
npm i @tanstack/react-query
npm i axios
npm i @apollo/client graphql

# ── Storage ─────────────────────────────────────────────
npm i @react-native-async-storage/async-storage
npm i react-native-mmkv
npm i react-native-keychain                       # secure credentials
npx expo install expo-secure-store
npx expo install expo-sqlite
npm i @op-engineering/op-sqlite

# ── Animations & gestures ───────────────────────────────
npm i react-native-reanimated react-native-worklets
npm i react-native-gesture-handler
npm i lottie-react-native
npm i @shopify/react-native-skia

# ── UI kits / styling ───────────────────────────────────
npm i nativewind tailwindcss
npm i react-native-paper
npm i tamagui
npm i @gluestack-ui/themed
npm i react-native-vector-icons
npx expo install @expo/vector-icons
npm i react-native-svg
npm i @shopify/flash-list                         # fast lists
npm i @gorhom/bottom-sheet

# ── Forms & validation ──────────────────────────────────
npm i react-hook-form zod @hookform/resolvers
npm i formik yup

# ── Device features ─────────────────────────────────────
npm i react-native-vision-camera
npx expo install expo-camera expo-image-picker expo-location expo-notifications
npm i react-native-permissions
npm i @react-native-community/netinfo
npm i react-native-device-info
npm i react-native-config                         # .env files
npm i react-native-bootsplash                     # splash screen
npm i react-native-webview
npm i react-native-maps

# ── Firebase ────────────────────────────────────────────
npm i @react-native-firebase/app
npm i @react-native-firebase/auth @react-native-firebase/firestore
npm i @react-native-firebase/messaging @react-native-firebase/analytics
npm i @react-native-firebase/crashlytics

# ── Monitoring ──────────────────────────────────────────
npx @sentry/wizard@latest -i reactNative          # Sentry auto-setup
npm i @bugsnag/react-native

# ── i18n ────────────────────────────────────────────────
npm i i18next react-i18next
npx expo install expo-localization
```

---

## 11\. iOS Commands 🍎

### 11.1 CocoaPods

```
cd ios
bundle install                                    # install Ruby gems from Gemfile
bundle exec pod install                           # ✅ preferred (uses pinned CocoaPods)
pod install
pod install --repo-update                         # refresh spec repo
pod update                                        # update all pods
pod update <PodName>
pod deintegrate                                   # remove pods from project
pod cache clean --all
pod repo update
pod outdated
pod --version
cd ..

npx pod-install                                   # from project root (runs pod install)

# New Architecture / Hermes toggles (env vars before pod install)
RCT_NEW_ARCH_ENABLED=1 bundle exec pod install
USE_FRAMEWORKS=static bundle exec pod install     # needed by e.g. Firebase
NO_FLIPPER=1 bundle exec pod install              # legacy projects only (Flipper removed in 0.74+)
```

### 11.2 Simulators (`xcrun simctl`)

```
xcrun simctl list                                 # all
xcrun simctl list devices
xcrun simctl list devices available
xcrun simctl list runtimes
xcrun simctl boot "iPhone 17 Pro"
xcrun simctl shutdown all
xcrun simctl erase all                            # factory reset all simulators
xcrun simctl erase <UDID>
xcrun simctl delete unavailable                   # remove broken sims
xcrun simctl create "Test iPhone" "iPhone 17" <runtime-id>
xcrun simctl install booted ./MyApp.app
xcrun simctl uninstall booted com.myapp
xcrun simctl launch booted com.myapp
xcrun simctl terminate booted com.myapp
xcrun simctl openurl booted "myapp://profile/42"  # test deep links
xcrun simctl io booted screenshot ~/Desktop/shot.png
xcrun simctl io booted recordVideo ~/Desktop/video.mov
xcrun simctl push booted com.myapp payload.apns   # test push notification
xcrun simctl location booted set 28.6139,77.2090  # fake GPS
xcrun simctl privacy booted grant photos com.myapp
xcrun simctl status_bar booted override --time "9:41" --batteryLevel 100
xcrun simctl addmedia booted ~/Pictures/photo.jpg
xcrun simctl spawn booted log stream --predicate 'process == "MyApp"'
open -a Simulator
```

### 11.3 xcodebuild

```
# List schemes / targets / configurations
xcodebuild -list -workspace ios/MyApp.xcworkspace

# Debug build for simulator
xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp \
  -configuration Debug -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' build

# Clean
xcodebuild clean -workspace ios/MyApp.xcworkspace -scheme MyApp

# Run native (XCTest) tests
xcodebuild test -workspace ios/MyApp.xcworkspace -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro'

# Archive (production) — see section 18.2
xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp \
  -configuration Release -archivePath build/MyApp.xcarchive archive

# Export IPA
xcodebuild -exportArchive -archivePath build/MyApp.xcarchive \
  -exportOptionsPlist ios/ExportOptions.plist -exportPath build/ipa

# Show build settings
xcodebuild -showBuildSettings -workspace ios/MyApp.xcworkspace -scheme MyApp
```

### 11.4 Misc iOS

```
open ios/MyApp.xcworkspace                        # open in Xcode
rm -rf ~/Library/Developer/Xcode/DerivedData      # 🔥 clear Xcode build cache
xcrun xcode-select --print-path
security find-identity -v -p codesigning          # list signing certificates
ls ~/Library/MobileDevice/Provisioning\ Profiles/ # installed provisioning profiles
agvtool what-version                              # build number (run inside ios/)
agvtool what-marketing-version                    # version string
```

---

## 12\. Android Commands 🤖

### 12.1 Gradle (run inside `android/`)

```
cd android

./gradlew tasks                                   # list all tasks
./gradlew clean                                   # 🔥 clean build
./gradlew assembleDebug                           # debug APK
./gradlew assembleRelease                         # release APK
./gradlew bundleRelease                           # release AAB (Play Store)
./gradlew installDebug                            # build + install debug on device
./gradlew installRelease
./gradlew uninstallAll
./gradlew app:dependencies                        # dependency tree
./gradlew app:dependencies --configuration releaseRuntimeClasspath
./gradlew signingReport                           # SHA-1 / SHA-256 (Firebase, Google Sign-In, Maps)
./gradlew lint                                    # Android lint
./gradlew test                                    # JVM unit tests
./gradlew connectedAndroidTest                    # instrumented tests on device
./gradlew --stop                                  # kill Gradle daemons
./gradlew --version
./gradlew build --scan                            # build performance report
./gradlew assembleRelease --stacktrace --info     # verbose errors
./gradlew assembleRelease --offline
./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a   # single ABI, faster

# Flavors (dev / staging / prod)
./gradlew assembleDevDebug
./gradlew assembleStagingRelease
./gradlew bundleProdRelease

# Upgrade Gradle wrapper
./gradlew wrapper --gradle-version <version>

cd ..
```

Output locations:

```
android/app/build/outputs/apk/debug/app-debug.apk
android/app/build/outputs/apk/release/app-release.apk
android/app/build/outputs/bundle/release/app-release.aab
```

### 12.2 ADB (Android Debug Bridge)

```
adb devices                                       # list connected devices
adb devices -l                                    # with model info
adb kill-server && adb start-server               # 🔥 fixes "device offline"
adb -s <serial> <command>                         # target specific device
adb reverse tcp:8081 tcp:8081                     # Metro over USB
adb reverse --list
adb reverse --remove-all

# Install / uninstall
adb install app-release.apk
adb install -r app-release.apk                    # reinstall keep data
adb install -d app.apk                            # allow version downgrade
adb uninstall com.myapp
adb shell pm list packages | grep myapp
adb shell pm clear com.myapp                      # clear app data

# Launch / stop
adb shell am start -n com.myapp/.MainActivity
adb shell monkey -p com.myapp -c android.intent.category.LAUNCHER 1
adb shell am force-stop com.myapp
adb shell am start -W -a android.intent.action.VIEW -d "myapp://profile/42" com.myapp   # deep link

# Dev menu & reload
adb shell input keyevent 82                       # open RN Dev Menu
adb shell input text "RR"                         # double-R reload (when supported)

# Logs
adb logcat
adb logcat *:E                                    # errors only
adb logcat -s ReactNativeJS                       # JS logs only
adb logcat | grep -i "myapp"
adb logcat -c                                     # clear log buffer
adb logcat --pid=$(adb shell pidof -s com.myapp)

# Files, screen, info
adb shell                                         # interactive shell
adb push local.txt /sdcard/
adb pull /sdcard/file.txt .
adb exec-out screencap -p > screen.png
adb shell screenrecord /sdcard/demo.mp4
adb shell getprop ro.build.version.release        # Android version
adb shell getprop ro.product.cpu.abi              # CPU ABI
adb shell wm size                                 # screen size
adb shell wm density
adb shell dumpsys meminfo com.myapp               # memory usage
adb shell dumpsys gfxinfo com.myapp               # frame rendering stats
adb shell settings put global window_animation_scale 0   # disable animations (E2E)
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
adb emu geo fix 77.2090 28.6139                   # fake GPS on emulator
adb bugreport ./bugreport.zip
```

### 12.3 Emulator & AVD Manager

```
emulator -list-avds
emulator -avd Pixel_9_API_36
emulator -avd Pixel_9_API_36 -wipe-data           # factory reset
emulator -avd Pixel_9_API_36 -no-snapshot-load    # cold boot
emulator -avd Pixel_9_API_36 -no-window -no-audio # headless (CI)
emulator -avd Pixel_9_API_36 -dns-server 8.8.8.8  # fix emulator internet

avdmanager list avd
avdmanager list device
avdmanager create avd -n Pixel_9_API_36 -k "system-images;android-36;google_apis;x86_64" -d pixel_9
avdmanager delete avd -n Pixel_9_API_36

adb -s emulator-5554 emu kill                     # close emulator
```

### 12.4 Keystore & signing (`keytool`)

```
# Generate upload keystore (run once, store SAFELY, never commit)
keytool -genkeypair -v -storetype PKCS12 \
  -keystore my-upload-key.keystore -alias my-key-alias \
  -keyalg RSA -keysize 2048 -validity 10000

# Inspect
keytool -list -v -keystore my-upload-key.keystore -alias my-key-alias
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android

# Export certificate (e.g., for Play App Signing upload key reset)
keytool -export -rfc -keystore my-upload-key.keystore -alias my-key-alias -file upload_certificate.pem

# Verify signed APK / AAB
apksigner verify --print-certs app-release.apk
jarsigner -verify -verbose -certs app-release.aab

# Base64 a keystore for CI secrets
base64 -i my-upload-key.keystore | pbcopy         # macOS
base64 -w 0 my-upload-key.keystore                # Linux
```

### 12.5 bundletool (AAB → APKs for testing) 🔴

```
bundletool build-apks --bundle=app-release.aab --output=app.apks \
  --ks=my-upload-key.keystore --ks-key-alias=my-key-alias --mode=universal
bundletool install-apks --apks=app.apks
bundletool get-size total --apks=app.apks
```

---

## 13\. Debugging & Logging

### 13.1 React Native DevTools (default debugger) 🟢

```
npx react-native start
# press  j  in Metro terminal  → opens React Native DevTools (Chrome/Edge)
# or Dev Menu → "Open DevTools"
```

Features: Console, Sources & breakpoints, React Components tree, Profiler, Memory, Network inspection.

> ⚠️ **Flipper** is no longer bundled (removed in 0.74). The legacy "Remote JS Debugging" in Chrome is gone. Use React Native DevTools.

### 13.2 Open the Dev Menu

| Platform         | How                                                                       |
| ---------------- | ------------------------------------------------------------------------- |
| iOS Simulator    | `Cmd + D` or `Ctrl + Cmd + Z`                                             |
| Android Emulator | `Cmd + M` (mac) / `Ctrl + M` (Win/Linux) or `adb shell input keyevent 82` |
| Physical device  | Shake the device                                                          |
| Any              | Press `d` in Metro                                                        |

### 13.3 CLI logs

```
npx react-native log-android                      # stream Android JS logs
npx react-native log-ios                          # stream iOS JS logs
adb logcat -s ReactNativeJS:V                     # raw Android JS log
xcrun simctl spawn booted log stream --level debug --predicate 'subsystem == "com.facebook.react.log"'
```

### 13.4 Other debugging tools 🟡

```
npm i -D reactotron-react-native                  # Reactotron (state, API, logs)
npx react-devtools                                # standalone React DevTools
npm i -D why-did-you-render                       # find unnecessary re-renders
```

### 13.5 Symbolicate a crash 🔴

```
npx react-native bundle --platform android --dev false --entry-file index.js \
  --bundle-output out.bundle --sourcemap-output out.map
npx metro-symbolicate out.map < stacktrace.txt
```

---

## 14\. Code Quality

```
# TypeScript
npx tsc --noEmit                                  # type-check only
npx tsc --noEmit --watch

# ESLint (template ships @react-native/eslint-config)
npx eslint .
npx eslint . --fix
npx eslint "src/**/*.{js,jsx,ts,tsx}"

# Prettier
npx prettier --check .
npx prettier --write .

# Husky + lint-staged (pre-commit hooks)
npm i -D husky lint-staged
npx husky init
echo "npx lint-staged" > .husky/pre-commit

# Commit message linting
npm i -D @commitlint/cli @commitlint/config-conventional
echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg

# Find unused files / deps / exports
npx knip
npx depcheck

# Check for dependency compatibility with New Architecture
npx react-native-directory-check      # or browse reactnative.directory
```

Recommended `package.json` scripts:

```
{
  "scripts": {
    "start": "react-native start",
    "start:reset": "react-native start --reset-cache",
    "android": "react-native run-android",
    "ios": "react-native run-ios",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "pods": "cd ios && bundle exec pod install && cd ..",
    "clean:android": "cd android && ./gradlew clean && cd ..",
    "clean:ios": "rm -rf ios/build ios/Pods ~/Library/Developer/Xcode/DerivedData",
    "build:android": "cd android && ./gradlew bundleRelease && cd ..",
    "build:apk": "cd android && ./gradlew assembleRelease && cd .."
  }
}
```

---

## 15\. Testing

### 15.1 Unit & component tests — Jest + React Native Testing Library 🟢

```
npm i -D jest @testing-library/react-native @testing-library/jest-native
npm i -D react-test-renderer                      # match your React version

npx jest                                          # run all
npx jest --watch                                  # watch mode
npx jest --watchAll
npx jest --coverage                               # coverage report → coverage/
npx jest path/to/file.test.tsx                    # single file
npx jest -t "renders login button"                # by test name
npx jest --updateSnapshot                         # -u : update snapshots
npx jest --clearCache
npx jest --runInBand                              # -i : serial (CI / debugging)
npx jest --ci --reporters=default --reporters=jest-junit
npx jest --detectOpenHandles
npx jest --onlyChanged                            # -o
npx jest --bail
npx jest --verbose
node --inspect-brk node_modules/.bin/jest --runInBand   # debug tests
```

Minimal test:

```
import { render, screen, fireEvent } from '@testing-library/react-native';
import Counter from '../src/Counter';

test('increments', () => {
  render(<Counter />);
  fireEvent.press(screen.getByText('+'));
  expect(screen.getByText('1')).toBeOnTheScreen();
});
```

### 15.2 API mocking 🟡

```
npm i -D msw                                      # Mock Service Worker
npm i -D jest-fetch-mock
```

### 15.3 End-to-End — Detox 🔴

```
npm i -D detox jest
brew tap wix/brew && brew install applesimutils   # 🍎
npx detox init

npx detox build --configuration ios.sim.debug
npx detox test  --configuration ios.sim.debug
npx detox build --configuration android.emu.debug
npx detox test  --configuration android.emu.debug
npx detox test  -c ios.sim.release --cleanup --headless
npx detox test  --record-logs all --take-screenshots failing --record-videos failing
npx detox clean-framework-cache && npx detox build-framework-cache
```

### 15.4 End-to-End — Maestro (simple YAML flows) 🟡

```
curl -fsSL "https://get.maestro.mobile.dev" | bash
maestro --version
maestro test .maestro/login.yaml
maestro test .maestro/                            # whole folder
maestro test --format junit --output report.xml .maestro/
maestro studio                                    # visual inspector / recorder
maestro record .maestro/login.yaml                # record video
maestro cloud --apiKey $KEY app.apk .maestro/     # run in Maestro Cloud
```

```
# .maestro/login.yaml
appId: com.myapp
---
- launchApp
- tapOn: "Email"
- inputText: "test@example.com"
- tapOn: "Login"
- assertVisible: "Welcome"
```

### 15.5 Native tests

```
cd android && ./gradlew test connectedAndroidTest && cd ..                # 🤖
xcodebuild test -workspace ios/MyApp.xcworkspace -scheme MyApp \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro'               # 🍎
```

### 15.6 Testing pyramid checklist

- [ ] Unit tests for utils / hooks / reducers (Jest)
- [ ] Component tests (RNTL)
- [ ] Snapshot tests for stable UI (sparingly)
- [ ] E2E for critical flows: signup, login, checkout (Detox / Maestro)
- [ ] Manual QA on real low-end Android + oldest supported iOS
- [ ] Accessibility check (VoiceOver / TalkBack)
- [ ] Release-mode smoke test **before** store submit

---

## 16\. Environments & Configuration

### 16.1 `.env` files with react-native-config 🟡

```
npm i react-native-config
npx pod-install
```

```
.env.development   API_URL=https://dev.api.myapp.com
.env.staging       API_URL=https://staging.api.myapp.com
.env.production    API_URL=https://api.myapp.com
```

```
# Android
ENVFILE=.env.staging npx react-native run-android
cd android && ENVFILE=.env.production ./gradlew bundleRelease && cd ..

# 🪟 Windows
set ENVFILE=.env.staging && npx react-native run-android

# iOS — set ENVFILE in the Scheme's pre-action, or:
ENVFILE=.env.staging npx react-native run-ios --scheme MyApp-Staging
```

```
import Config from 'react-native-config';
console.log(Config.API_URL);
```

> Expo uses `EXPO_PUBLIC_*` variables in `.env` automatically: `process.env.EXPO_PUBLIC_API_URL`. 🔐 Never put secrets in the JS bundle — anything in the app can be extracted.

### 16.2 Android product flavors

```
// android/app/build.gradle
android {
    flavorDimensions "env"
    productFlavors {
        dev     { dimension "env"; applicationIdSuffix ".dev";     resValue "string", "app_name", "MyApp Dev" }
        staging { dimension "env"; applicationIdSuffix ".staging"; resValue "string", "app_name", "MyApp Staging" }
        prod    { dimension "env" }
    }
}
```

```
npx react-native run-android --mode devDebug --appIdSuffix dev
cd android && ./gradlew bundleProdRelease && cd ..
```

### 16.3 iOS schemes & configurations

Xcode → Project → Info → Configurations → duplicate `Debug`/`Release` → `Staging`. Product → Scheme → Manage Schemes → duplicate → `MyApp-Staging`.

```
cd ios && bundle exec pod install && cd ..        # regenerate after adding configs
npx react-native run-ios --scheme MyApp-Staging --mode Staging
```

---

## 17\. Builds for Testing \(QA / Beta Distribution\)

### 17.1 Android test builds 🤖

```
# Debug APK (needs Metro) — for developers
cd android && ./gradlew assembleDebug && cd ..

# Standalone APK with embedded JS — share with testers
cd android && ./gradlew assembleRelease && cd ..
# → android/app/build/outputs/apk/release/app-release.apk
adb install android/app/build/outputs/apk/release/app-release.apk

# Build a debug APK that does NOT need Metro (bundle JS manually)
mkdir -p android/app/src/main/assets
npx react-native bundle --platform android --dev false \
  --entry-file index.js \
  --bundle-output android/app/src/main/assets/index.android.bundle \
  --assets-dest android/app/src/main/res
cd android && ./gradlew assembleDebug && cd ..
```

### 17.2 Firebase App Distribution 🟡

```
npm i -g firebase-tools
firebase login
firebase appdistribution:distribute android/app/build/outputs/apk/release/app-release.apk \
  --app <FIREBASE_ANDROID_APP_ID> \
  --groups "qa-team" \
  --release-notes "Build 42 – login fixes"

firebase appdistribution:distribute build/ipa/MyApp.ipa \
  --app <FIREBASE_IOS_APP_ID> --testers "a@x.com,b@x.com"
```

### 17.3 Google Play Internal Testing track 🤖

```
cd android && ./gradlew bundleRelease && cd ..
# Upload app-release.aab → Play Console → Testing → Internal testing → Create release
# or with fastlane:  fastlane supply --aab app-release.aab --track internal
```

### 17.4 iOS TestFlight 🍎

```
# Archive + export (see 18.2), then upload:
xcrun altool --upload-app -f build/ipa/MyApp.ipa -t ios \
  --apiKey <KEY_ID> --apiIssuer <ISSUER_ID>
# or use Apple "Transporter" app, Xcode Organizer, or:
fastlane pilot upload --ipa build/ipa/MyApp.ipa
```

### 17.5 Expo test builds

```
eas build --profile preview --platform android      # installable APK
eas build --profile preview --platform ios          # ad-hoc / internal
eas device:create                                   # register test iPhones (UDID)
eas build --profile development --platform all      # dev client
eas update --branch preview --message "QA build"    # push JS to testers instantly
```

---

## 18\. Production Builds

### 18.1 Android — signed AAB / APK 🤖

**Step 1 — Generate keystore** (once): see [12.4](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#124-keystore--signing-keytool). Move it to `android/app/`.
**Step 2 — Add credentials** to `~/.gradle/gradle.properties` (safer) or `android/gradle.properties`:

```
MYAPP_UPLOAD_STORE_FILE=my-upload-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=*****
MYAPP_UPLOAD_KEY_PASSWORD=*****
```

**Step 3 — Signing config** in `android/app/build.gradle`:

```
android {
    defaultConfig {
        versionCode 1          // ⬆️ increment for EVERY upload
        versionName "1.0.0"
    }
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true                 // R8 code shrinking
            shrinkResources true
            proguardFiles getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro"
        }
    }
}
```

**Step 4 — Build:**

```
cd android
./gradlew clean
./gradlew bundleRelease          # → app/build/outputs/bundle/release/app-release.aab  (Play Store)
./gradlew assembleRelease        # → app/build/outputs/apk/release/app-release.apk     (direct install)
cd ..

npx react-native run-android --mode release      # test release build on device
```

> 🔐 Add `*.keystore`, `*.jks`, and passwords to `.gitignore`. Back up the keystore — lose it and (without Play App Signing) you can't update the app.

### 18.2 iOS — Archive & IPA 🍎

**Option A — Xcode GUI**

1. Open `ios/MyApp.xcworkspace`
2. Select **Any iOS Device (arm64)** as destination
3. Set Version + Build in target → General
4. **Product → Archive**
5. Organizer → **Distribute App** → App Store Connect → Upload

**Option B — Command line**

```
cd ios && bundle exec pod install && cd ..

xcodebuild -workspace ios/MyApp.xcworkspace \
  -scheme MyApp -configuration Release \
  -destination 'generic/platform=iOS' \
  -archivePath build/MyApp.xcarchive \
  clean archive

xcodebuild -exportArchive \
  -archivePath build/MyApp.xcarchive \
  -exportOptionsPlist ios/ExportOptions.plist \
  -exportPath build/ipa
```

`ios/ExportOptions.plist`:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>method</key><string>app-store-connect</string>   <!-- or: release-testing, debugging, enterprise -->
  <key>teamID</key><string>ABCDE12345</string>
  <key>uploadSymbols</key><true/>
  <key>signingStyle</key><string>automatic</string>
</dict>
</plist>
```

### 18.3 Production checklist ✅

- [ ] `versionCode` / build number incremented
- [ ] `versionName` / marketing version updated
- [ ] Release API URLs / `.env.production` used
- [ ] `console.log` removed (`babel-plugin-transform-remove-console`)
- [ ] Hermes enabled (default)
- [ ] R8/ProGuard enabled and tested
- [ ] App icons + splash screen for all sizes
- [ ] Permissions strings in `Info.plist` / `AndroidManifest.xml`
- [ ] Crash reporting (Sentry/Crashlytics) + source maps uploaded
- [ ] Privacy manifest (`PrivacyInfo.xcprivacy`) for iOS
- [ ] Target SDK meets Google Play's current requirement
- [ ] Tested release build on a real device

---

## 19\. Publishing to the Stores

### 19.1 Google Play 🤖

1. Create app in **Google Play Console** (one-time developer fee).
2. Enroll in **Play App Signing** (default for new apps).
3. Upload `app-release.aab` → Testing (Internal/Closed/Open) → **Production**.
4. Complete store listing, content rating, Data safety, target audience.
5. Review → Roll out (staged rollout e.g. 10% → 50% → 100%).

```
fastlane supply --aab android/app/build/outputs/bundle/release/app-release.aab --track production
fastlane supply --track production --rollout 0.1                  # 10% staged rollout
fastlane supply --track internal --track_promote_to production    # promote
```

### 19.2 Apple App Store 🍎

1. Apple Developer Program membership (annual fee).
2. Create App ID / bundle ID in developer portal.
3. Create app in **App Store Connect**.
4. Upload build (Xcode Organizer / Transporter / `xcrun altool` / fastlane).
5. TestFlight → add testers.
6. Fill metadata, screenshots, privacy "nutrition labels" → **Submit for Review**.

```
xcrun altool --validate-app -f build/ipa/MyApp.ipa -t ios --apiKey <KEY> --apiIssuer <ISSUER>
xcrun altool --upload-app   -f build/ipa/MyApp.ipa -t ios --apiKey <KEY> --apiIssuer <ISSUER>
fastlane deliver --ipa build/ipa/MyApp.ipa --submit_for_review --automatic_release
```

---

## 20\. Fastlane Automation 🔴

```
# Install
brew install fastlane                          # or: gem install fastlane / bundle add fastlane

cd android && fastlane init && cd ..
cd ios && fastlane init && cd ..

# Common actions
fastlane lanes                                 # list your lanes
fastlane <lane_name>                           # run lane, e.g. fastlane beta
fastlane match init                            # 🍎 shared certificates via git
fastlane match development
fastlane match appstore
fastlane match nuke development                # revoke & delete certs (careful!)
fastlane cert                                  # create signing cert
fastlane sigh                                  # provisioning profiles
fastlane gym                                   # build IPA
fastlane pilot upload                          # TestFlight
fastlane deliver                               # App Store metadata + submit
fastlane snapshot                              # automated iOS screenshots
fastlane screengrab                            # automated Android screenshots
fastlane supply init                           # download Play metadata
fastlane supply                                # upload to Play
fastlane run increment_build_number
fastlane run increment_version_number bump_type:patch
fastlane update_fastlane
```

`ios/fastlane/Fastfile` example:

```
default_platform(:ios)
platform :ios do
  lane :beta do
    increment_build_number(xcodeproj: "MyApp.xcodeproj")
    match(type: "appstore", readonly: true)
    build_app(workspace: "MyApp.xcworkspace", scheme: "MyApp")
    upload_to_testflight(skip_waiting_for_build_processing: true)
  end
end
```

`android/fastlane/Fastfile` example:

```
default_platform(:android)
platform :android do
  lane :beta do
    gradle(task: "clean bundleRelease")
    upload_to_play_store(track: "internal", aab: "app/build/outputs/bundle/release/app-release.aab")
  end
end
```

---

## 21\. Expo & EAS — Complete Commands

### 21.1 Expo CLI (`npx expo …`)

```
npx expo start                         # dev server
npx expo start --clear                 # -c : clear Metro cache
npx expo start --tunnel                # access from any network
npx expo start --lan | --localhost
npx expo start --dev-client            # use custom dev build instead of Expo Go
npx expo start --go                    # force Expo Go
npx expo start --android | --ios | --web
npx expo start --port 8082
npx expo start --no-dev --minify       # production-like JS

npx expo run:android                   # compile native + run (generates android/)
npx expo run:android --variant release
npx expo run:android --device
npx expo run:ios
npx expo run:ios --configuration Release
npx expo run:ios --device

npx expo prebuild                      # generate android/ & ios/ from app.json (CNG)
npx expo prebuild --clean              # wipe & regenerate native dirs
npx expo prebuild --platform ios

npx expo install <pkg>                 # SDK-compatible version
npx expo install --check
npx expo install --fix
npx expo install expo@latest           # upgrade SDK (then --fix)

npx expo export                        # export static JS bundles (dist/)
npx expo export --platform web
npx expo export:embed                  # embed bundle for native release builds
npx expo config                        # show resolved config
npx expo config --type public
npx expo customize                     # generate metro/babel/etc. config files
npx expo lint                          # set up / run ESLint
npx expo login | logout | whoami | register
npx expo-doctor                        # project health check
npx expo serve                         # serve exported web build locally
```

### 21.2 EAS CLI (Expo Application Services)

```
npm i -g eas-cli
eas --version
eas login
eas whoami
eas init                               # link project to EAS (projectId)
eas build:configure                    # create eas.json

# ── Build ───────────────────────────────
eas build --platform android
eas build --platform ios
eas build --platform all
eas build --profile development
eas build --profile preview
eas build --profile production
eas build --local                      # build on your own machine
eas build --auto-submit                # build + submit to stores
eas build --non-interactive --no-wait  # CI
eas build:list
eas build:view <BUILD_ID>
eas build:cancel
eas build:run -p android --latest      # install latest build on emulator/sim
eas build:version:set                  # remote version management
eas build:version:sync

# ── Submit ──────────────────────────────
eas submit --platform android
eas submit --platform ios
eas submit -p ios --latest
eas submit -p android --path ./app.aab

# ── Updates (OTA) ───────────────────────
eas update:configure
eas update --branch production --message "Fix crash on login"
eas update --channel production --message "..."
eas update --auto                      # branch = git branch, message = last commit
eas update:list
eas update:view <GROUP_ID>
eas update:rollback                    # roll back to previous update / embedded
eas update:republish --group <GROUP_ID>
eas update:delete <GROUP_ID>
eas channel:create staging
eas channel:list
eas channel:edit production --branch release-1.2
eas channel:rollout production --branch release-1.3 --percent 10
eas branch:list
eas branch:create

# ── Credentials, devices, secrets ───────
eas credentials                        # manage keystores / certs / profiles
eas device:create                      # register iOS devices for ad-hoc
eas device:list
eas env:create --name API_KEY --value xyz --environment production
eas env:list
eas env:pull --environment development # write to .env.local
eas metadata:pull                      # App Store metadata as code
eas metadata:push
eas workflow:run .eas/workflows/build.yml
eas project:info
eas open                               # open project dashboard
```

`eas.json` example:

```
{
  "cli": { "appVersionSource": "remote" },
  "build": {
    "development": { "developmentClient": true, "distribution": "internal", "channel": "development" },
    "preview":     { "distribution": "internal", "android": { "buildType": "apk" }, "channel": "preview" },
    "production":  { "autoIncrement": true, "channel": "production" }
  },
  "submit": { "production": {} }
}
```

### 21.3 Expo Dev Build — Daily Workflow (Kab rebuild chahiye, kab nahi)

> Ye section un logon ke liye hai jo **development build** (`expo-dev-client`) use karte hain — yaani phone mein tumhara apna dev app (jaise **NutriTrack (dev)**), Expo Go nahi.

#### A. Expo Go vs Development Build — pehle ye samjho

|                                                          | Expo Go                                    | Development Build (`expo-dev-client`)                       |
| -------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------- |
| Kya hai                                                  | Play Store / App Store wala ready-made app | Tumhara khud ka debug app, tumhare native packages ke saath |
| Custom native packages (MMKV, VisionCamera, Firebase...) | ❌ Nahi chalte                             | ✅ Sab chalte hain                                          |
| app.json permissions / plugins                           | ❌ Apply nahi hote                         | ✅ Apply hote hain                                          |
| Build banana padta hai?                                  | Nahi                                       | Haan, ek baar (aur native change par dobara)                |
| Start command                                            | `npx expo start --go`                      | `npx expo start --dev-client`                               |
| Kab use karein                                           | Sirf learning / quick prototype            | Real project ke liye ✅                                     |

#### B. One-time setup (sirf pehli baar)

```
# 1. Dev client install karo
npx expo install expo-dev-client

# 2. Native dev app build karke phone/emulator par install karo
npx expo run:android                       # emulator ya connected phone
npx expo run:android --device              # list se device choose karo
npx expo run:ios                           # 🍎 sirf Mac par
npx expo run:ios --device

# ── Ya cloud par build (Mac/Android Studio nahi chahiye) ──
npm i -g eas-cli
eas login
eas build:configure
eas build --profile development --platform android     # APK milega → phone mein install karo
eas build --profile development --platform ios
eas device:create                                      # 🍎 iPhone register (ad-hoc dev build ke liye)
eas build:run -p android --latest                      # latest build emulator par install
```

> ✅ Ye build ho gaya to phone mein **"NutriTrack"** (ya tumhare app ka naam) naam ka dev app aa jayega. Ab roz rebuild ki zarurat **nahi** hai — sirf jab native cheez badle.

#### C. 🔑 Kya badla → Kya karna hai (MOST IMPORTANT TABLE)

| Kya badla                                                                                                                                                | Kya karna hai                                                                                     | Rebuild? |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------- |
| TSX/JS code, styles, screens, components, hooks                                                                                                          | Kuch nahi — **Fast Refresh** khud update karega (save karo bas)                                   | ❌       |
| API URL / logic / Redux / Zustand / navigation code                                                                                                      | Kuch nahi, Fast Refresh                                                                           | ❌       |
| Nayi image / font jo JS se `require()` ya `expo-font` se load hoti hai                                                                                   | Save karo; na dikhe to terminal mein `r` dabao (reload)                                           | ❌       |
| **Pure JS package** add kiya (axios, zustand, date-fns, zod, lodash...)                                                                                  | `npx expo install <pkg>` → zarurat ho to `r` se reload                                            | ❌       |
| `.env` ki value (`EXPO_PUBLIC_*`)                                                                                                                        | Server band karo → `npx expo start --dev-client -c`                                               | ❌       |
| `babel.config.js` / `metro.config.js` / `tsconfig` paths                                                                                                 | `npx expo start --dev-client -c` (cache clear)                                                    | ❌       |
| `app.json` mein sirf `extra` values                                                                                                                      | Server restart: `npx expo start --dev-client`                                                     | ❌       |
| **Naya native package** (expo-camera, react-native-mmkv, Firebase, maps, reanimated...)                                                                  | `npx expo install <pkg>` → `npx expo run:android`                                                 | ✅       |
| `app.json` / `app.config.ts` mein **plugins**, **permissions**, `android.package`, `ios.bundleIdentifier`, `scheme`, icon, splash, app name, orientation | `npx expo prebuild --clean` → `npx expo run:android`                                              | ✅       |
| Config plugin ke options badle                                                                                                                           | `npx expo prebuild --clean` → `npx expo run:android`                                              | ✅       |
| `android/` ya `ios/` folder mein seedha native code badla                                                                                                | `npx expo run:android` / `npx expo run:ios`                                                       | ✅       |
| `google-services.json` / `GoogleService-Info.plist` badla                                                                                                | `npx expo prebuild --clean` → rebuild                                                             | ✅       |
| Expo SDK / React Native version upgrade                                                                                                                  | `npx expo install expo@latest` → `npx expo install --fix` → `npx expo prebuild --clean` → rebuild | ✅       |
| Package ka version update kiya jisme native code hai                                                                                                     | Rebuild                                                                                           | ✅       |

**Shortcut yaad rakhne ke liye:**

```
JS/TS badla          → kuch nahi (Fast Refresh)
.env / config badla  → npx expo start --dev-client -c
Native cheez badli   → npx expo run:android  (ya eas build --profile development)
```

**Kaise pata karein package native hai ya nahi?**

- Package ke `node_modules/<pkg>/` mein `android/`, `ios/` folder ya `expo-module.config.json` hai → **native** hai.
- Docs mein likha ho _"not available in Expo Go"_ / _"requires a development build"_ / _"config plugin"_ → **native**.
- Advanced: fingerprint compare karo — badla to rebuild chahiye:

```
npx @expo/fingerprint@latest .              # project ka native fingerprint (hash)
```

#### D. 📅 Roz kaise kaam karna hai (Daily Workflow)

**1\. PC par project folder mein ye chalao:**

```
npx expo start --dev-client
```

**2\. Phone mein NutriTrack \(dev app\) kholo\.**
**3.** App list mein tumhara server dikhega — usse tap karo, **ya** terminal ka QR code scan karo.
**4.** Code badlo aur save karo — app mein changes apne aap dikh jayenge. ✨

> ⚠️ PC aur phone **same WiFi** par hone chahiye.

**Agar WiFi par connect na ho, to USB se (Android):**

```
adb devices                                 # phone "device" dikhna chahiye
adb reverse tcp:8081 tcp:8081
npx expo start --dev-client
# ya seedha:
npx expo start --dev-client --localhost
```

**Agar alag network ho / office WiFi block kare, to tunnel:**

```
npx expo start --dev-client --tunnel        # pehli baar @expo/ngrok install karne ko bolega
```

#### E. 📱 Dev menu kaise kholo

| Tarika                                                     | Kya hota hai                                |
| ---------------------------------------------------------- | ------------------------------------------- |
| Phone ko **hilao (shake)**                                 | Dev menu khulta hai                         |
| Terminal mein **`m`** dabao                                | Dev menu khulta hai                         |
| Terminal mein **`r`** dabao                                | App reload                                  |
| Terminal mein **`j`** dabao                                | Debugger (React Native DevTools) khulta hai |
| Android emulator: `Ctrl + M` (Win/Linux) / `Cmd + M` (Mac) | Dev menu                                    |
| iOS simulator: `Cmd + D`                                   | Dev menu                                    |
| `adb shell input keyevent 82`                              | Android dev menu (USB se)                   |

**Expo terminal ke saare shortcut keys:**

| Key         | Kaam                                   |
| ----------- | -------------------------------------- |
| `a`         | Android par kholo                      |
| `i`         | iOS simulator par kholo                |
| `w`         | Web par kholo                          |
| `r`         | Reload app                             |
| `m`         | Dev menu toggle                        |
| `j`         | Debugger kholo                         |
| `s`         | **Expo Go ↔ development build** switch |
| `o`         | Project code editor mein kholo         |
| `shift + m` | More tools                             |
| `?`         | Saare commands dikhao                  |
| `Ctrl + C`  | Server band karo                       |

#### F. 🧰 Saare useful commands (dev build wale)

```
# ── Start server ─────────────────────────────────
npx expo start                              # default (dev build installed ho to wahi use karega)
npx expo start --dev-client                 # development build ke liye
npx expo start --go                         # Expo Go ke liye
npx expo start --dev-client -c              # cache clear karke (.env / config change ke baad)
npx expo start --dev-client --clear         # same as -c
npx expo start --dev-client --tunnel        # alag network / WiFi issue
npx expo start --dev-client --lan           # local network (default)
npx expo start --dev-client --localhost     # USB + adb reverse ke saath
npx expo start --dev-client --port 8082     # port 8081 busy ho to
npx expo start --dev-client --android       # start + Android par kholo
npx expo start --dev-client --ios           # start + iOS par kholo
npx expo start --no-dev --minify            # production jaisa JS test karo

# ── Packages ─────────────────────────────────────
npx expo install expo-dev-client            # dev client
npx expo install <package>                  # SDK-compatible version install
npx expo install --check                    # galat versions dikhao
npx expo install --fix                      # galat versions theek karo
npx expo-doctor                             # project health check

# ── Build & run (local) ─────────────────────────
npx expo run:android                        # build + install + run
npx expo run:android --device               # device list se choose karo
npx expo run:android --device "Pixel_9"     # specific device / emulator
npx expo run:android --variant release      # release build test karo
npx expo run:android --no-build-cache       # fresh build
npx expo run:android --no-bundler           # Metro start mat karo
npx expo run:android --port 8082
npx expo run:ios                            # 🍎
npx expo run:ios --device                   # 🍎 physical iPhone
npx expo run:ios --configuration Release    # 🍎 release build

# ── Native folders (Prebuild / CNG) ─────────────
npx expo prebuild                           # android/ & ios/ banao app.json se
npx expo prebuild --clean                   # purane delete karke fresh banao
npx expo prebuild --platform android        # sirf Android
npx expo prebuild --platform ios            # sirf iOS

# ── Cloud dev builds (EAS) ──────────────────────
eas build --profile development --platform android
eas build --profile development --platform ios
eas build --profile development --platform all
eas build --profile development --local     # apne PC par EAS build
eas build:list                              # purane builds
eas build:run -p android --latest           # latest build install
eas device:create                           # 🍎 iPhone register karo

# ── Install APK manually ────────────────────────
adb install -r app-development.apk          # dev APK phone mein daalo
adb uninstall com.yourname.nutritrack       # purana app hatao (signature conflict ho to)

# ── Config check ────────────────────────────────
npx expo config                             # final resolved app config dekho
npx expo config --type prebuild             # prebuild ke time kya apply hoga
```

`eas.json` mein development profile:

```
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "android": { "buildType": "apk" }
    }
  }
}
```

#### G. 🛠️ Common problems → Solution

| Problem                                                      | Solution                                                                                                                    |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Dev app mein server list mein nahi dikh raha                 | Same WiFi check karo · Windows Firewall mein Node allow karo · QR scan karo · `--tunnel` try karo                           |
| "No development build installed"                             | Pehle `npx expo run:android` ya `eas build --profile development` se dev app install karo                                   |
| Naya package add kiya, app crash / "native module not found" | Native package hai → `npx expo run:android` se rebuild karo                                                                 |
| `.env` change ka asar nahi dikh raha                         | `Ctrl + C` → `npx expo start --dev-client -c`                                                                               |
| Permission / icon / app name change nahi hua                 | `npx expo prebuild --clean` → `npx expo run:android`                                                                        |
| Expo Go khul raha hai, dev app nahi                          | Terminal mein `s` dabao ya `--dev-client` flag use karo                                                                     |
| "Unable to load script" (Android USB)                        | `adb reverse tcp:8081 tcp:8081` phir app reload                                                                             |
| Port 8081 busy                                               | `npx kill-port 8081` ya `--port 8082`                                                                                       |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE`                         | `adb uninstall <package-name>` phir dobara install                                                                          |
| Package version mismatch warning                             | `npx expo install --fix`                                                                                                    |
| Sab kuch ajeeb behave kar raha hai                           | `npx expo start --dev-client -c` → na chale to `rm -rf node_modules && npm install` → `npx expo prebuild --clean` → rebuild |

#### H. ✅ Quick decision flow

```
Maine kya badla?
│
├── Sirf JS / TS / styles?            ──▶  Save karo. Done ✅ (Fast Refresh)
│
├── .env / babel / metro config?      ──▶  npx expo start --dev-client -c
│
├── npm package add kiya?
│     ├── Pure JS package?            ──▶  npx expo install <pkg>  (rebuild nahi)
│     └── Native code wala package?   ──▶  npx expo install <pkg> → npx expo run:android
│
├── app.json plugins / permissions /
│   package name / icon / splash?     ──▶  npx expo prebuild --clean → npx expo run:android
│
└── Expo SDK upgrade?                 ──▶  npx expo install expo@latest → npx expo install --fix
                                           → npx expo prebuild --clean → rebuild
```

### 21.4 Expo vs React Native CLI — Command Mapping

> Jo kaam CLI mein karte ho, Expo mein uska command kya hai — side by side.

| Kaam                      | React Native CLI                                    | Expo                                                            |
| ------------------------- | --------------------------------------------------- | --------------------------------------------------------------- |
| Naya project              | `npx @react-native-community/cli@latest init MyApp` | `npx create-expo-app@latest MyApp`                              |
| Health check              | `npx react-native doctor`                           | `npx expo-doctor`                                               |
| Info                      | `npx react-native info`                             | `npx expo config` · `npx expo-env-info`                         |
| Server start              | `npx react-native start`                            | `npx expo start`                                                |
| Cache clear               | `npx react-native start --reset-cache`              | `npx expo start -c`                                             |
| Android run               | `npx react-native run-android`                      | `npx expo run:android`                                          |
| iOS run                   | `npx react-native run-ios`                          | `npx expo run:ios`                                              |
| Device choose             | `--list-devices` / `--deviceId`                     | `--device`                                                      |
| Release run               | `--mode release`                                    | `--variant release` (Android) · `--configuration Release` (iOS) |
| Package install           | `npm i <pkg>`                                       | `npx expo install <pkg>`                                        |
| Pods                      | `npx pod-install`                                   | automatic (`run:ios` / `prebuild`)                              |
| Native folders            | hamesha commit hote hain                            | `npx expo prebuild` se generate (CNG)                           |
| Permissions / icon / name | native files edit                                   | `app.json` + `npx expo prebuild --clean`                        |
| Env variables             | `react-native-config`                               | `.env` + `EXPO_PUBLIC_*` · `eas env`                            |
| Navigation                | React Navigation                                    | Expo Router (file-based)                                        |
| Debug                     | `j` → DevTools                                      | `j` → DevTools                                                  |
| Logs                      | `log-android` / `log-ios`                           | Expo terminal mein hi                                           |
| Test                      | Jest preset `react-native`                          | Jest preset `jest-expo`                                         |
| Debug APK                 | `./gradlew assembleDebug`                           | `eas build --profile development -p android`                    |
| Test APK                  | `./gradlew assembleRelease`                         | `eas build --profile preview -p android`                        |
| Store AAB                 | `./gradlew bundleRelease`                           | `eas build --profile production -p android`                     |
| iOS IPA                   | Xcode Archive / `xcodebuild`                        | `eas build --profile production -p ios`                         |
| Signing                   | keytool + Xcode                                     | `eas credentials` (automatic)                                   |
| Store upload              | Play Console / Transporter / fastlane               | `eas submit`                                                    |
| OTA update                | hot-updater / self-hosted                           | `eas update`                                                    |
| Version bump              | `build.gradle` + Xcode                              | `app.json` / `autoIncrement` / `eas build:version:set`          |
| RN upgrade                | Upgrade Helper                                      | `npx expo install expo@latest --fix`                            |
| Native module             | TurboModule / Codegen                               | Expo Modules API (`create-expo-module`)                         |
| CI/CD                     | GitHub Actions + fastlane                           | EAS Workflows / GitHub Actions + EAS                            |
| Web                       | react-native-web manual setup                       | `npx expo start --web` (built-in)                               |
| Web deploy                | manual                                              | `eas deploy`                                                    |

---

### 21.5 Expo Lifecycle: Development → Testing → Production → Updates

```
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│   DEVELOPMENT    │──▶│     TESTING      │──▶│   PRODUCTION     │──▶│     UPDATES      │
├──────────────────┤   ├──────────────────┤   ├──────────────────┤   ├──────────────────┤
│ create-expo-app  │   │ jest-expo        │   │ eas build        │   │ eas update       │
│ expo install     │   │ maestro          │   │  --profile       │   │  --channel prod  │
│ expo-dev-client  │   │ eas build        │   │  production      │   │ update:rollback  │
│ expo run:android │   │  --profile       │   │ eas submit       │   │ channel:rollout  │
│ expo start       │   │  preview         │   │ autoIncrement    │   │ SDK upgrade      │
│  --dev-client    │   │ eas update       │   │ eas credentials  │   │ new store build  │
│ Expo Router      │   │  --branch preview│   │                  │   │  (native change) │
└──────────────────┘   └──────────────────┘   └──────────────────┘   └──────────────────┘
```

**Complete flow ek nazar mein:**

```
# ═══════════ 1. DEVELOPMENT ═══════════
npx create-expo-app@latest NutriTrack
cd NutriTrack
npx expo install expo-dev-client
npm i -g eas-cli && eas login && eas init
eas build:configure
npx expo run:android                                  # ya: eas build --profile development -p android
npx expo start --dev-client                           # roz yahi

# ═══════════ 2. TESTING ═══════════
npx expo install jest-expo jest @types/jest -- --save-dev
npx jest
npx tsc --noEmit && npx expo lint
eas build --profile preview -p android                # testers ko APK
eas build --profile preview -p ios                    # registered iPhones
eas update --branch preview -m "QA fixes"             # testers ko JS fix turant
maestro test .maestro/

# ═══════════ 3. PRODUCTION ═══════════
eas build --profile production -p all                 # AAB + IPA
eas submit -p android --latest                        # Play Store
eas submit -p ios --latest                            # App Store / TestFlight
# ya ek saath:
eas build --profile production -p all --auto-submit

# ═══════════ 4. UPDATES ═══════════
eas update --channel production -m "Fix: calorie total bug"    # JS-only fix
eas update:rollback                                           # galti ho gayi to wapas
npx expo install expo@latest && npx expo install --fix        # SDK upgrade
eas build --profile production -p all --auto-submit           # native change → naya store build
```

---

### 21.6 Expo Project Structure

```
NutriTrack/
├── app/                        # 📁 Expo Router — har file ek screen/route
│   ├── _layout.tsx             # Root layout (providers, Stack)
│   ├── index.tsx               # "/" home screen
│   ├── +not-found.tsx          # 404 screen
│   ├── (auth)/                 # Route group (URL mein nahi aata)
│   │   ├── _layout.tsx
│   │   ├── login.tsx           # "/login"
│   │   └── register.tsx
│   ├── (tabs)/                 # Bottom tabs
│   │   ├── _layout.tsx         # <Tabs />
│   │   ├── index.tsx           # Tab 1
│   │   ├── log.tsx             # Tab 2
│   │   └── profile.tsx         # Tab 3
│   ├── food/
│   │   └── [id].tsx            # Dynamic route "/food/42"
│   ├── modal.tsx               # Modal screen
│   └── api/
│       └── foods+api.ts        # API route (server)
├── components/                 # Reusable UI
├── hooks/                      # Custom hooks
├── constants/                  # Colors, config
├── services/                   # API client, storage
├── store/                      # Zustand / Redux
├── assets/
│   ├── images/                 # icon.png, splash-icon.png, adaptive-icon.png
│   └── fonts/
├── android/  ios/              # ⚠️ CNG use karte ho to .gitignore mein (prebuild se bante hain)
├── app.json / app.config.ts    # App config (name, icon, permissions, plugins)
├── eas.json                    # EAS build/submit profiles
├── .env / .env.local           # EXPO_PUBLIC_* variables
├── babel.config.js             # (optional) npx expo customize
├── metro.config.js             # (optional) npx expo customize
├── tsconfig.json
├── expo-env.d.ts
└── package.json                # "main": "expo-router/entry"
```

```
npx expo customize                    # babel.config.js, metro.config.js, etc. generate karo
npm run reset-project                 # template ka example code hatao (create-expo-app template)
```

---

### 21.7 app.json / app.config.ts — Complete Reference

```
{
  "expo": {
    "name": "NutriTrack",
    "slug": "nutritrack",
    "version": "1.0.0",
    "scheme": "nutritrack",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "userInterfaceStyle": "automatic",
    "newArchEnabled": true,
    "runtimeVersion": { "policy": "appVersion" },
    "updates": { "url": "https://u.expo.dev/<PROJECT_ID>" },

    "ios": {
      "bundleIdentifier": "com.yourname.nutritrack",
      "buildNumber": "1",
      "supportsTablet": true,
      "infoPlist": {
        "NSCameraUsageDescription": "Food photos lene ke liye camera chahiye",
        "NSHealthShareUsageDescription": "Steps padhne ke liye",
        "ITSAppUsesNonExemptEncryption": false
      },
      "associatedDomains": ["applinks:nutritrack.app"],
      "googleServicesFile": "./GoogleService-Info.plist"
    },

    "android": {
      "package": "com.yourname.nutritrack",
      "versionCode": 1,
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      },
      "edgeToEdgeEnabled": true,
      "permissions": ["CAMERA", "ACTIVITY_RECOGNITION"],
      "blockedPermissions": ["android.permission.RECORD_AUDIO"],
      "googleServicesFile": "./google-services.json",
      "intentFilters": [
        {
          "action": "VIEW",
          "autoVerify": true,
          "data": [{ "scheme": "https", "host": "nutritrack.app" }],
          "category": ["BROWSABLE", "DEFAULT"]
        }
      ]
    },

    "web": { "bundler": "metro", "output": "static", "favicon": "./assets/images/favicon.png" },

    "plugins": [
      "expo-router",
      ["expo-splash-screen", {
        "image": "./assets/images/splash-icon.png",
        "imageWidth": 200,
        "resizeMode": "contain",
        "backgroundColor": "#ffffff",
        "dark": { "backgroundColor": "#000000" }
      }],
      ["expo-camera", { "cameraPermission": "Food photos lene ke liye camera chahiye" }],
      ["expo-location", { "locationWhenInUsePermission": "Nearby restaurants dikhane ke liye" }],
      ["expo-notifications", { "icon": "./assets/images/notification-icon.png", "color": "#22c55e" }],
      ["expo-build-properties", {
        "android": { "minSdkVersion": 24 },
        "ios": { "deploymentTarget": "15.1", "useFrameworks": "static" }
      }],
      "expo-font",
      "expo-secure-store"
    ],

    "experiments": { "typedRoutes": true, "reactCompiler": true },

    "extra": {
      "eas": { "projectId": "<PROJECT_ID>" }
    },
    "owner": "your-expo-username"
  }
}
```

| Field                                      | Kya karta hai                            | Change ke baad                 |
| ------------------------------------------ | ---------------------------------------- | ------------------------------ |
| `name`                                     | Phone par app ka naam                    | Rebuild                        |
| `slug`                                     | Expo URL name                            | —                              |
| `version`                                  | User ko dikhne wala version              | Rebuild (store build)          |
| `scheme`                                   | Deep link `nutritrack://`                | Rebuild                        |
| `icon` / `splash`                          | App icon & splash                        | Rebuild                        |
| `ios.bundleIdentifier` / `android.package` | Unique app ID (store mein fix)           | Rebuild + purana app uninstall |
| `ios.buildNumber` / `android.versionCode`  | Har store upload par badhao              | Rebuild                        |
| `plugins`                                  | Native config change                     | `prebuild --clean` + rebuild   |
| `extra`                                    | Custom values (`expo-constants`)         | Server restart                 |
| `runtimeVersion`                           | Kaunse OTA updates is build par chalenge | Rebuild                        |
| `experiments.typedRoutes`                  | Expo Router type-safe links              | Server restart                 |

```
npx expo config                       # final config dekho
npx expo config --type public         # app ke andar kya jaata hai
npx expo config --type prebuild       # native generation ke time
```

---

### 21.8 Environments & App Variants (dev / staging / prod)

**1. `.env` files (EXPO_PUBLIC\_)**

```
# .env                      → sabke liye default
# .env.local                → sirf tumhare PC (gitignore)
# .env.development / .env.production   → NODE_ENV ke hisaab se
EXPO_PUBLIC_API_URL=https://dev.api.nutritrack.app
EXPO_PUBLIC_SENTRY_DSN=...
```

```
const api = process.env.EXPO_PUBLIC_API_URL;   // ✅ sirf EXPO_PUBLIC_ wale app mein aate hain
```

> ⚠️ `EXPO_PUBLIC_*` app bundle mein dikhte hain — **secret keys mat daalo**. Change ke baad: `npx expo start --dev-client -c`

**2\. EAS Environment Variables \(cloud builds ke liye\)**

```
eas env:create --name EXPO_PUBLIC_API_URL --value https://api.nutritrack.app --environment production --visibility plaintext
eas env:create --name SENTRY_AUTH_TOKEN --value xxx --environment production --visibility secret
eas env:list --environment production
eas env:update --name EXPO_PUBLIC_API_URL --environment preview
eas env:delete --name OLD_VAR
eas env:pull --environment development        # .env.local mein download
eas env:exec production "node scripts/check.js"
```

**3\. App variants — dev / preview / prod ek hi phone par alag\-alag install**
`app.config.ts`:

```
import { ExpoConfig, ConfigContext } from 'expo/config';

const IS_DEV = process.env.APP_VARIANT === 'development';
const IS_PREVIEW = process.env.APP_VARIANT === 'preview';

const getId = () =>
  IS_DEV ? 'com.yourname.nutritrack.dev' : IS_PREVIEW ? 'com.yourname.nutritrack.preview' : 'com.yourname.nutritrack';

const getName = () => (IS_DEV ? 'NutriTrack (Dev)' : IS_PREVIEW ? 'NutriTrack (Preview)' : 'NutriTrack');

export default ({ config }: ConfigContext): ExpoConfig => ({
  ...config,
  name: getName(),
  slug: 'nutritrack',
  ios: { ...config.ios, bundleIdentifier: getId() },
  android: { ...config.android, package: getId() },
});
```

`eas.json`:

```
{
  "cli": { "version": ">= 16.0.0", "appVersionSource": "remote" },
  "build": {
    "base": { "node": "22.11.0" },
    "development": {
      "extends": "base",
      "developmentClient": true,
      "distribution": "internal",
      "environment": "development",
      "env": { "APP_VARIANT": "development" },
      "channel": "development",
      "android": { "buildType": "apk" },
      "ios": { "simulator": false }
    },
    "development-simulator": {
      "extends": "development",
      "ios": { "simulator": true }
    },
    "preview": {
      "extends": "base",
      "distribution": "internal",
      "environment": "preview",
      "env": { "APP_VARIANT": "preview" },
      "channel": "preview",
      "android": { "buildType": "apk" }
    },
    "production": {
      "extends": "base",
      "environment": "production",
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "android": { "serviceAccountKeyPath": "./play-service-account.json", "track": "internal" },
      "ios": { "ascAppId": "1234567890" }
    }
  }
}
```

```
APP_VARIANT=development npx expo run:android            # local dev variant
APP_VARIANT=development npx expo start --dev-client
$env:APP_VARIANT="development"; npx expo run:android    # 🪟 PowerShell
```

---

### 21.9 Expo Router — Complete Guide

**File → URL mapping**

| File                     | URL                              |
| ------------------------ | -------------------------------- |
| `app/index.tsx`          | `/`                              |
| `app/settings.tsx`       | `/settings`                      |
| `app/food/[id].tsx`      | `/food/42`                       |
| `app/blog/[...slug].tsx` | `/blog/a/b/c` (catch-all)        |
| `app/(tabs)/profile.tsx` | `/profile` (group URL mein nahi) |
| `app/_layout.tsx`        | Layout (screen nahi)             |
| `app/+not-found.tsx`     | 404                              |
| `app/api/foods+api.ts`   | API route `/api/foods`           |

**Root layout (`app/_layout.tsx`)**

```
import { Stack } from 'expo-router';
import { StatusBar } from 'expo-status-bar';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { GestureHandlerRootView } from 'react-native-gesture-handler';

const queryClient = new QueryClient();

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <QueryClientProvider client={queryClient}>
        <Stack screenOptions={{ headerShown: false }}>
          <Stack.Screen name="(tabs)" />
          <Stack.Screen name="food/[id]" options={{ headerShown: true, title: 'Food' }} />
          <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
        </Stack>
        <StatusBar style="auto" />
      </QueryClientProvider>
    </GestureHandlerRootView>
  );
}
```

**Tabs (`app/(tabs)/_layout.tsx`)**

```
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: '#22c55e' }}>
      <Tabs.Screen name="index" options={{ title: 'Home', tabBarIcon: ({ color, size }) => <Ionicons name="home" color={color} size={size} /> }} />
      <Tabs.Screen name="log" options={{ title: 'Log', tabBarIcon: ({ color, size }) => <Ionicons name="add-circle" color={color} size={size} /> }} />
      <Tabs.Screen name="profile" options={{ title: 'Profile', tabBarIcon: ({ color, size }) => <Ionicons name="person" color={color} size={size} /> }} />
    </Tabs>
  );
}
```

**Protected routes (login ke bina andar nahi)**

```
// app/_layout.tsx
import { Stack } from 'expo-router';
import { useAuth } from '@/store/auth';

export default function RootLayout() {
  const { isLoggedIn } = useAuth();
  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Protected guard={isLoggedIn}>
        <Stack.Screen name="(tabs)" />
      </Stack.Protected>
      <Stack.Protected guard={!isLoggedIn}>
        <Stack.Screen name="(auth)" />
      </Stack.Protected>
    </Stack>
  );
}
```

> Purane SDK mein `Stack.Protected` nahi hai → `<Redirect href="/login" />` use karo.

**Navigation API**

```
import { Link, router, useRouter, useLocalSearchParams, useGlobalSearchParams,
         usePathname, useSegments, useFocusEffect, Redirect, useNavigation } from 'expo-router';

<Link href="/settings">Settings</Link>
<Link href="/food/42">Food 42</Link>
<Link href={{ pathname: '/food/[id]', params: { id: '42', from: 'home' } }}>Food</Link>
<Link href="/modal" asChild><Pressable><Text>Open</Text></Pressable></Link>
<Link href="/login" replace>Login</Link>

router.push('/food/42');                 // naya screen stack mein
router.navigate('/profile');             // agar already hai to wahi jao
router.replace('/login');                // current screen badlo (back nahi jaa sakte)
router.back();
router.canGoBack();
router.dismiss();                        // modal band
router.dismissAll();
router.setParams({ filter: 'veg' });

const { id } = useLocalSearchParams<{ id: string }>();
const pathname = usePathname();          // "/food/42"
const segments = useSegments();          // ["food", "[id]"]

useFocusEffect(useCallback(() => { refetch(); }, []));   // screen focus par
```

**Screen options inside a screen**

```
import { Stack } from 'expo-router';

export default function FoodDetail() {
  return (
    <>
      <Stack.Screen options={{ title: 'Apple', headerRight: () => <ShareButton /> }} />
      {/* content */}
    </>
  );
}
```

**Deep link test**

```
npx uri-scheme open "nutritrack://food/42" --android
npx uri-scheme open "nutritrack://food/42" --ios
adb shell am start -a android.intent.action.VIEW -d "nutritrack://food/42"
xcrun simctl openurl booted "nutritrack://food/42"
```

**API route (`app/api/foods+api.ts`)** — web output `server` ke saath:

```
export async function GET(request: Request) {
  return Response.json([{ id: 1, name: 'Apple', calories: 52 }]);
}
export async function POST(request: Request) {
  const body = await request.json();
  return Response.json({ ok: true, body }, { status: 201 });
}
```

**Drawer**

```
npx expo install @react-navigation/drawer react-native-gesture-handler react-native-reanimated
```

```
import { Drawer } from 'expo-router/drawer';
export default function Layout() {
  return <Drawer><Drawer.Screen name="index" options={{ title: 'Home' }} /></Drawer>;
}
```

---

### 21.10 Expo SDK Components & Modules (install + code)

> ✅ Hamesha `npx expo install` se install karo. 🔨 = native package → dev build **rebuild** chahiye (Expo Go mein most pehle se hote hain).

#### Master list

| Category          | Package                           | Kaam                                             |
| ----------------- | --------------------------------- | ------------------------------------------------ |
| **UI**            | `expo-image`                      | Fast image + caching                             |
|                   | `expo-linear-gradient`            | Gradient background                              |
|                   | `expo-blur`                       | Blur effect                                      |
|                   | `expo-status-bar`                 | Status bar style                                 |
|                   | `expo-splash-screen`              | Splash control                                   |
|                   | `expo-system-ui`                  | Root background color                            |
|                   | `expo-navigation-bar`             | Android nav bar                                  |
|                   | `@expo/vector-icons`              | Icons (Ionicons, MaterialIcons...)               |
|                   | `expo-symbols`                    | iOS SF Symbols                                   |
|                   | `expo-font`                       | Custom fonts                                     |
|                   | `expo-haptics`                    | Vibration feedback                               |
| **Media**         | `expo-camera`                     | Camera + barcode scan                            |
|                   | `expo-image-picker`               | Gallery / camera se photo                        |
|                   | `expo-image-manipulator`          | Resize / crop / compress                         |
|                   | `expo-media-library`              | Gallery mein save / padho                        |
|                   | `expo-video`                      | Video player                                     |
|                   | `expo-audio`                      | Audio play / record                              |
|                   | `expo-av`                         | ⚠️ Purana — `expo-video` / `expo-audio` use karo |
| **Files**         | `expo-file-system`                | Files read / write / download                    |
|                   | `expo-document-picker`            | PDF / files choose                               |
|                   | `expo-sharing`                    | Share sheet (file share)                         |
|                   | `expo-print`                      | PDF banao / print                                |
|                   | `expo-asset`                      | Assets load                                      |
| **Storage**       | `expo-secure-store`               | Tokens (Keychain / Keystore)                     |
|                   | `expo-sqlite`                     | Local SQL database (+ key-value store)           |
| **Device**        | `expo-device`                     | Model, OS                                        |
|                   | `expo-constants`                  | App config, `extra` values                       |
|                   | `expo-application`                | App version, build number                        |
|                   | `expo-battery`                    | Battery level                                    |
|                   | `expo-network`                    | Network state                                    |
|                   | `expo-screen-orientation`         | Rotate lock                                      |
|                   | `expo-keep-awake`                 | Screen on rakho                                  |
|                   | `expo-brightness`                 | Brightness                                       |
|                   | `expo-localization`               | Language, region, timezone                       |
|                   | `expo-clipboard`                  | Copy / paste                                     |
| **Sensors**       | `expo-sensors`                    | Pedometer, accelerometer, gyroscope              |
|                   | `expo-location`                   | GPS, geofencing                                  |
| **Auth**          | `expo-local-authentication`       | Fingerprint / Face ID                            |
|                   | `expo-auth-session`               | OAuth (Google, GitHub...)                        |
|                   | `expo-apple-authentication`       | Sign in with Apple                               |
|                   | `expo-web-browser`                | In-app browser (auth / links)                    |
|                   | `expo-crypto`                     | Hash, random UUID                                |
| **Communication** | `expo-notifications`              | Push + local notifications                       |
|                   | `expo-linking`                    | Deep links, URLs                                 |
|                   | `expo-mail-composer`              | Email compose                                    |
|                   | `expo-sms`                        | SMS                                              |
|                   | `expo-contacts`                   | Contacts                                         |
|                   | `expo-calendar`                   | Calendar events                                  |
|                   | `expo-speech`                     | Text-to-speech                                   |
| **Background**    | `expo-task-manager`               | Background tasks                                 |
|                   | `expo-background-task`            | Periodic background work                         |
| **App**           | `expo-updates`                    | OTA updates                                      |
|                   | `expo-store-review`               | Rating popup                                     |
|                   | `expo-tracking-transparency`      | iOS ATT permission                               |
|                   | `expo-dev-client`                 | Development build                                |
|                   | `expo-build-properties`           | minSdk, iOS target, etc.                         |
|                   | `expo-insights`                   | Usage insights                                   |
| **Maps**          | `expo-maps` / `react-native-maps` | Maps                                             |

```
# Ek saath common packages
npx expo install expo-image expo-linear-gradient expo-blur expo-haptics expo-font \
  expo-secure-store expo-sqlite expo-camera expo-image-picker expo-file-system \
  expo-notifications expo-device expo-constants expo-linking expo-location
```

#### Code snippets

**expo-image**

```
import { Image } from 'expo-image';
<Image
  source={{ uri: 'https://cdn.nutritrack.app/apple.jpg' }}
  placeholder={{ blurhash: 'LKO2?U%2Tw=w]~RBVZRi};RPxuwH' }}
  contentFit="cover"
  transition={300}
  cachePolicy="memory-disk"
  style={{ width: '100%', height: 200, borderRadius: 12 }}
/>
```

**expo-camera (photo + barcode scan)**

```
import { CameraView, useCameraPermissions } from 'expo-camera';
import { useRef } from 'react';

export default function ScanFood() {
  const [permission, requestPermission] = useCameraPermissions();
  const cameraRef = useRef<CameraView>(null);

  if (!permission) return null;
  if (!permission.granted) return <Button title="Camera allow karo" onPress={requestPermission} />;

  const takePhoto = async () => {
    const photo = await cameraRef.current?.takePictureAsync({ quality: 0.7 });
    console.log(photo?.uri);
  };

  return (
    <CameraView
      ref={cameraRef}
      style={{ flex: 1 }}
      facing="back"
      barcodeScannerSettings={{ barcodeTypes: ['ean13', 'qr'] }}
      onBarcodeScanned={({ data }) => console.log('Barcode:', data)}
    >
      <Button title="📸" onPress={takePhoto} />
    </CameraView>
  );
}
```

**expo-image-picker**

```
import * as ImagePicker from 'expo-image-picker';

const pickImage = async () => {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    aspect: [1, 1],
    quality: 0.8,
  });
  if (!result.canceled) setImage(result.assets[0].uri);
};

const openCamera = async () => {
  const { granted } = await ImagePicker.requestCameraPermissionsAsync();
  if (!granted) return;
  const result = await ImagePicker.launchCameraAsync({ quality: 0.8 });
  if (!result.canceled) setImage(result.assets[0].uri);
};
```

**expo-image-manipulator (compress before upload)**

```
import { ImageManipulator, SaveFormat } from 'expo-image-manipulator';

const ctx = ImageManipulator.manipulate(uri);
ctx.resize({ width: 800 });
const image = await ctx.renderAsync();
const result = await image.saveAsync({ compress: 0.7, format: SaveFormat.JPEG });
```

**expo-file-system (new API)**

```
import { File, Directory, Paths } from 'expo-file-system';

const file = new File(Paths.document, 'diet-plan.json');
file.write(JSON.stringify({ calories: 2000 }));
const text = await file.text();
console.log(file.exists, file.uri);
file.delete();

const dir = new Directory(Paths.cache, 'images');
dir.create();

const downloaded = await File.downloadFileAsync('https://example.com/report.pdf', Paths.document);
```

> Purana API chahiye to: `import * as FileSystem from 'expo-file-system/legacy';`

**expo-sharing + expo-print (PDF report)**

```
import * as Print from 'expo-print';
import * as Sharing from 'expo-sharing';

const html = `<h1>Weekly Report</h1><p>Avg calories: 1850</p>`;
const { uri } = await Print.printToFileAsync({ html });
await Sharing.shareAsync(uri, { mimeType: 'application/pdf' });
```

**expo-document-picker**

```
import * as DocumentPicker from 'expo-document-picker';
const res = await DocumentPicker.getDocumentAsync({ type: 'application/pdf' });
if (!res.canceled) console.log(res.assets[0].name, res.assets[0].uri);
```

**expo-secure-store**

```
import * as SecureStore from 'expo-secure-store';
await SecureStore.setItemAsync('token', token);
const token = await SecureStore.getItemAsync('token');
await SecureStore.deleteItemAsync('token');
```

**expo-sqlite**

```
import { SQLiteProvider, useSQLiteContext, type SQLiteDatabase } from 'expo-sqlite';

async function migrate(db: SQLiteDatabase) {
  await db.execAsync(`
    PRAGMA journal_mode = WAL;
    CREATE TABLE IF NOT EXISTS meals (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, calories INTEGER, date TEXT);
  `);
}

// app/_layout.tsx
<SQLiteProvider databaseName="nutritrack.db" onInit={migrate}>
  <Stack />
</SQLiteProvider>

// Kisi bhi screen mein
const db = useSQLiteContext();
await db.runAsync('INSERT INTO meals (name, calories, date) VALUES (?, ?, ?)', ['Oats', 150, '2026-12-02']);
const meals = await db.getAllAsync<{ id: number; name: string; calories: number }>('SELECT * FROM meals');
const first = await db.getFirstAsync('SELECT SUM(calories) as total FROM meals WHERE date = ?', ['2026-12-02']);

// Key-value store (AsyncStorage jaisa)
import Storage from 'expo-sqlite/kv-store';
await Storage.setItem('theme', 'dark');
const theme = await Storage.getItem('theme');
```

**expo-location**

```
import * as Location from 'expo-location';

const { status } = await Location.requestForegroundPermissionsAsync();
if (status !== 'granted') return;
const pos = await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced });
console.log(pos.coords.latitude, pos.coords.longitude);

const sub = await Location.watchPositionAsync({ distanceInterval: 50 }, loc => console.log(loc.coords));
sub.remove();

const [address] = await Location.reverseGeocodeAsync(pos.coords);
```

**expo-sensors (Pedometer — steps)**

```
import { Pedometer } from 'expo-sensors';

const available = await Pedometer.isAvailableAsync();
const sub = Pedometer.watchStepCount(r => setSteps(r.steps));
// iOS: aaj ke steps
const start = new Date(); start.setHours(0, 0, 0, 0);
const { steps } = await Pedometer.getStepCountAsync(start, new Date());
sub.remove();
```

**expo-haptics**

```
import * as Haptics from 'expo-haptics';
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
Haptics.selectionAsync();
```

**expo-linear-gradient + expo-blur**

```
import { LinearGradient } from 'expo-linear-gradient';
import { BlurView } from 'expo-blur';

<LinearGradient colors={['#22c55e', '#16a34a']} start={{ x: 0, y: 0 }} end={{ x: 1, y: 1 }} style={{ padding: 20, borderRadius: 16 }}>
  <Text style={{ color: '#fff' }}>1,850 kcal</Text>
</LinearGradient>

<BlurView intensity={50} tint="light" style={{ padding: 16 }}>
  <Text>Blurred card</Text>
</BlurView>
```

**expo-video + expo-audio**

```
import { useVideoPlayer, VideoView } from 'expo-video';
const player = useVideoPlayer('https://cdn.nutritrack.app/workout.mp4', p => { p.loop = true; p.play(); });
<VideoView player={player} style={{ width: '100%', height: 220 }} allowsFullscreen allowsPictureInPicture />

import { useAudioPlayer } from 'expo-audio';
const audio = useAudioPlayer(require('../assets/sounds/done.mp3'));
<Button title="Play" onPress={() => audio.play()} />
```

**expo-local-authentication (fingerprint / Face ID)**

```
import * as LocalAuthentication from 'expo-local-authentication';

const hasHardware = await LocalAuthentication.hasHardwareAsync();
const enrolled = await LocalAuthentication.isEnrolledAsync();
if (hasHardware && enrolled) {
  const res = await LocalAuthentication.authenticateAsync({ promptMessage: 'NutriTrack unlock karo' });
  if (res.success) unlock();
}
```

```
// app.json (iOS Face ID)
["expo-local-authentication", { "faceIDPermission": "App unlock ke liye Face ID" }]
```

**expo-auth-session (Google login) + expo-web-browser**

```
import * as WebBrowser from 'expo-web-browser';
import * as Google from 'expo-auth-session/providers/google';
WebBrowser.maybeCompleteAuthSession();

const [request, response, promptAsync] = Google.useAuthRequest({
  androidClientId: '...', iosClientId: '...', webClientId: '...',
});
useEffect(() => {
  if (response?.type === 'success') console.log(response.authentication?.accessToken);
}, [response]);
<Button disabled={!request} title="Google se login" onPress={() => promptAsync()} />

await WebBrowser.openBrowserAsync('https://nutritrack.app/privacy');
```

**expo-constants / expo-device / expo-application / expo-localization**

```
import Constants from 'expo-constants';
import * as Device from 'expo-device';
import * as Application from 'expo-application';
import { getLocales, getCalendars } from 'expo-localization';

Constants.expoConfig?.name;               // app.json values
Constants.expoConfig?.extra?.eas?.projectId;
Device.modelName;  Device.osVersion;  Device.isDevice;
Application.nativeApplicationVersion;     // "1.0.0"
Application.nativeBuildVersion;           // "12"
getLocales()[0].languageCode;             // "hi" / "en"
getCalendars()[0].timeZone;               // "Asia/Kolkata"
```

**expo-linking**

```
import * as Linking from 'expo-linking';
const url = Linking.createURL('food/42');            // nutritrack://food/42
const parsed = Linking.parse(url);
Linking.openURL('https://wa.me/919999999999');
Linking.openSettings();
const initialUrl = Linking.useURL();
```

**expo-clipboard, expo-crypto, expo-store-review, expo-keep-awake, expo-screen-orientation**

```
import * as Clipboard from 'expo-clipboard';
await Clipboard.setStringAsync('NUTRI50');
const text = await Clipboard.getStringAsync();

import * as Crypto from 'expo-crypto';
const id = Crypto.randomUUID();
const hash = await Crypto.digestStringAsync(Crypto.CryptoDigestAlgorithm.SHA256, 'hello');

import * as StoreReview from 'expo-store-review';
if (await StoreReview.hasAction()) await StoreReview.requestReview();

import { useKeepAwake } from 'expo-keep-awake';
useKeepAwake();                                       // workout timer screen

import * as ScreenOrientation from 'expo-screen-orientation';
await ScreenOrientation.lockAsync(ScreenOrientation.OrientationLock.PORTRAIT_UP);
```

**expo-splash-screen + expo-font (app start)**

```
import * as SplashScreen from 'expo-splash-screen';
import { useFonts } from 'expo-font';

SplashScreen.preventAutoHideAsync();
SplashScreen.setOptions({ duration: 400, fade: true });

export default function RootLayout() {
  const [loaded] = useFonts({ Inter: require('../assets/fonts/Inter.ttf') });
  useEffect(() => { if (loaded) SplashScreen.hideAsync(); }, [loaded]);
  if (!loaded) return null;
  return <Stack />;
}
```

**Background task**

```
import * as TaskManager from 'expo-task-manager';
import * as BackgroundTask from 'expo-background-task';

const TASK = 'sync-meals';
TaskManager.defineTask(TASK, async () => {
  await syncMeals();
  return BackgroundTask.BackgroundTaskResult.Success;
});

await BackgroundTask.registerTaskAsync(TASK, { minimumInterval: 15 });   // minutes
```

---

### 21.11 Push Notifications with Expo

```
npx expo install expo-notifications expo-device expo-constants
# Android: Firebase project → google-services.json → app.json android.googleServicesFile
eas credentials                      # FCM V1 key upload (Android) · APNs key (iOS auto)
```

```
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';
import Constants from 'expo-constants';
import { Platform } from 'react-native';

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true, shouldShowList: true, shouldPlaySound: true, shouldSetBadge: false,
  }),
});

export async function registerForPush() {
  if (!Device.isDevice) return null;                       // simulator par push nahi
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', { name: 'default', importance: Notifications.AndroidImportance.MAX });
  }
  const { status } = await Notifications.requestPermissionsAsync();
  if (status !== 'granted') return null;
  const projectId = Constants.expoConfig?.extra?.eas?.projectId;
  const { data } = await Notifications.getExpoPushTokenAsync({ projectId });
  return data;                                             // "ExponentPushToken[xxxx]" → backend ko bhejo
}

// Notification tap → screen kholo
useEffect(() => {
  const sub = Notifications.addNotificationResponseReceivedListener(res => {
    const url = res.notification.request.content.data?.url;
    if (url) router.push(url as any);
  });
  return () => sub.remove();
}, []);

// Local notification (reminder)
await Notifications.scheduleNotificationAsync({
  content: { title: '💧 Paani piyo!', body: '2 ghante ho gaye', data: { url: '/log' } },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL, seconds: 7200, repeats: true },
});

// Daily 8 baje
await Notifications.scheduleNotificationAsync({
  content: { title: '🍳 Breakfast log karo' },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.DAILY, hour: 8, minute: 0 },
});

await Notifications.cancelAllScheduledNotificationsAsync();
```

**Push bhejna (test):**

```
curl -H "Content-Type: application/json" -X POST https://exp.host/--/api/v2/push/send \
  -d '{ "to": "ExponentPushToken[xxxx]", "title": "Hello", "body": "Test push 🚀", "data": { "url": "/log" } }'
```

Ya browser mein: **expo.dev/notifications** (Push Notifications Tool).

---

### 21.12 Config Plugins

> Config plugin = JS function jo `prebuild` ke time native files (AndroidManifest, Info.plist, Gradle, Podfile) change karta hai. Isse `android/` `ios/` haath se edit nahi karne padte.

```
npx expo install expo-build-properties
npx expo prebuild --clean            # plugin apply karo
npx expo config --type prebuild      # dekho kya apply hoga
```

**Apna plugin (`plugins/withCustomManifest.js`):**

```
const { withAndroidManifest, withInfoPlist } = require('expo/config-plugins');

module.exports = function withCustom(config) {
  config = withAndroidManifest(config, cfg => {
    cfg.modResults.manifest.application[0].$['android:largeHeap'] = 'true';
    return cfg;
  });
  config = withInfoPlist(config, cfg => {
    cfg.modResults.UIBackgroundModes = ['fetch', 'remote-notification'];
    return cfg;
  });
  return config;
};
```

```
{ "expo": { "plugins": ["./plugins/withCustomManifest"] } }
```

Common mod helpers: `withAndroidManifest`, `withAppBuildGradle`, `withProjectBuildGradle`, `withGradleProperties`, `withMainActivity`, `withStringsXml`, `withInfoPlist`, `withEntitlementsPlist`, `withPodfile`, `withAppDelegate`, `withDangerousMod`.

---

### 21.13 Testing in Expo

```
npx expo install jest-expo jest @types/jest -- --save-dev
npx expo install @testing-library/react-native -- --save-dev
```

`package.json`:

```
{
  "scripts": { "test": "jest --watchAll", "test:ci": "jest --ci --coverage" },
  "jest": {
    "preset": "jest-expo",
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@sentry/react-native|native-base|react-native-svg)"
    ]
  }
}
```

```
npx jest                                  # sab tests
npx jest --watch
npx jest --coverage
npx jest app/__tests__/home.test.tsx
```

**Expo Router screen test:**

```
import { renderRouter, screen } from 'expo-router/testing-library';

test('home screen dikhti hai', async () => {
  renderRouter({ index: () => <Text>Home</Text>, settings: () => <Text>Settings</Text> }, { initialUrl: '/' });
  expect(await screen.findByText('Home')).toBeOnTheScreen();
});
```

**Native module mock:**

```
jest.mock('expo-secure-store', () => ({
  getItemAsync: jest.fn(() => Promise.resolve('token')),
  setItemAsync: jest.fn(),
}));
```

**E2E (Maestro) with Expo:**

```
eas build --profile preview -p android          # APK
adb install app.apk
maestro test .maestro/add-meal.yaml
```

```
# .maestro/add-meal.yaml
appId: com.yourname.nutritrack.preview
---
- launchApp
- tapOn: "Log"
- tapOn: "Add meal"
- inputText: "Oats"
- tapOn: "Save"
- assertVisible: "Oats"
```

**Quality checks:**

```
npx tsc --noEmit
npx expo lint
npx expo-doctor
npx expo install --check
```

---

### 21.14 Debugging in Expo

| Kaam                                                           | Tareeka                                                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| DevTools (console, breakpoints, components, profiler, network) | Terminal mein `j`                                                                    |
| Dev menu                                                       | `m` / shake / `Ctrl+M` / `Cmd+D`                                                     |
| Reload                                                         | `r`                                                                                  |
| Element inspector / perf monitor                               | Dev menu → Toggle                                                                    |
| More tools (DevTools plugins)                                  | `shift + m`                                                                          |
| Logs                                                           | Expo terminal mein `console.log` dikhte hain                                         |
| Native logs (Android)                                          | `adb logcat *:E`                                                                     |
| Native logs (iOS)                                              | Xcode → Devices → Console                                                            |
| Production-like JS test                                        | `npx expo start --no-dev --minify`                                                   |
| Release build local test                                       | `npx expo run:android --variant release`                                             |
| Crash reporting                                                | `npx expo install @sentry/react-native` → `npx @sentry/wizard@latest -i reactNative` |
| Build logs                                                     | expo.dev → Project → Builds → log padho                                              |

**Expo DevTools plugins (Metro ke andar):**

```
npx expo install @dev-plugins/react-query @dev-plugins/async-storage @dev-plugins/react-navigation
```

```
import { useReactQueryDevTools } from '@dev-plugins/react-query';
useReactQueryDevTools(queryClient);     // phir terminal mein shift + m
```

---

### 21.15 Production Builds with EAS

```
# ── Ek baar setup ─────────────────────────────
npm i -g eas-cli
eas login
eas init                                   # projectId app.json mein aa jayega
eas build:configure                        # eas.json

# ── Credentials (keystore / certificates) ────
eas credentials                            # interactive: Android keystore, iOS certs, push keys
eas credentials -p android
eas credentials -p ios
# EAS khud keystore / certificates bana kar safe rakhta hai ✅
# Apna purana keystore hai? → eas credentials → "Upload a keystore"

# ── Version management ────────────────────────
eas build:version:get -p android
eas build:version:set -p android           # versionCode manually set
eas build:version:sync                     # remote → local
# eas.json: "appVersionSource": "remote" + "autoIncrement": true → har build par auto +1

# ── Production builds ─────────────────────────
eas build --profile production --platform android       # AAB
eas build --profile production --platform ios           # IPA
eas build --profile production --platform all
eas build -p all --profile production --auto-submit     # build + store upload
eas build -p android --profile production --local       # apne PC par (Android Studio/Xcode chahiye)
eas build --profile production --message "v1.2.0 release"
eas build --profile production --clear-cache

# ── Build manage ──────────────────────────────
eas build:list
eas build:list --status=finished --platform=android --limit 5
eas build:view <BUILD_ID>
eas build:cancel <BUILD_ID>
eas build:resign                           # naye profile/cert se dobara sign
eas build:run -p android --latest          # emulator par install
```

**Production APK chahiye (Play Store ke bina direct share)?**

```
"production-apk": { "extends": "production", "android": { "buildType": "apk" } }
```

```
eas build -p android --profile production-apk
```

**Production checklist (Expo):**

- [ ] `version` badhaya (`app.json`) — `autoIncrement` build number sambhal lega
- [ ] `ios.bundleIdentifier` / `android.package` final hai
- [ ] Icon, adaptive icon, splash, app name final
- [ ] `eas env` mein production variables set
- [ ] `runtimeVersion` policy set (OTA ke liye)
- [ ] Permissions ki descriptions (`infoPlist` / plugins) clear hain
- [ ] `npx expo-doctor` clean
- [ ] `npx expo install --check` clean
- [ ] Preview build par full QA ho chuka
- [ ] Sentry / crash reporting + source maps

---

### 21.16 Store Submission with EAS Submit

```
# ── Google Play ───────────────────────────────
# 1. Pehla AAB Play Console mein MANUALLY upload karo (Google ki requirement)
# 2. Google Cloud → Service account → JSON key → play-service-account.json
# 3. Play Console → Users & permissions → service account ko access do
eas submit -p android --latest
eas submit -p android --id <BUILD_ID>
eas submit -p android --path ./app.aab
eas submit -p android --latest --profile production   # eas.json submit profile (track: internal/alpha/beta/production)

# ── Apple App Store / TestFlight ──────────────
eas submit -p ios --latest                 # Apple ID login maangega / App Store Connect API key
eas submit -p ios --id <BUILD_ID>
# Upload → TestFlight mein aata hai → App Store Connect se "Submit for Review"

# ── Build + submit ek saath ───────────────────
eas build -p all --profile production --auto-submit

# ── Store metadata as code (iOS) ──────────────
eas metadata:pull                          # store.config.json banega
eas metadata:push                          # description, keywords, screenshots info upload
eas metadata:lint
```

`eas.json` submit section:

```
"submit": {
  "production": {
    "android": {
      "serviceAccountKeyPath": "./play-service-account.json",
      "track": "production",
      "releaseStatus": "draft",
      "rollout": 0.1
    },
    "ios": {
      "appleId": "you@example.com",
      "ascAppId": "1234567890",
      "appleTeamId": "ABCDE12345"
    }
  }
}
```

> 🔐 `play-service-account.json` ko `.gitignore` mein daalo — ya EAS par secret file ki tarah upload karo.

---

### 21.17 Updates: EAS Update, Runtime Versions & Rollouts

**Concept:**

```
Build (native)  ──has──▶ channel: "production"  ──points to──▶ branch: "production"  ──has──▶ updates
                         runtimeVersion: "1.0.0"                                              (JS bundles)
```

- **Channel** = build ke andar fix label (eas.json `channel`).
- **Branch** = updates ki list. Channel kisi branch ko point karta hai.
- **runtimeVersion** = update sirf same runtime wale builds par jaata hai (native compatibility).

**Setup:**

```
npx expo install expo-updates
eas update:configure                     # app.json mein updates.url + runtimeVersion
```

**runtimeVersion policies:**

| Policy             | Matlab                        | Kab use karein                                   |
| ------------------ | ----------------------------- | ------------------------------------------------ |
| `"appVersion"`     | `version` field = runtime     | Simple apps — native change par version badhao   |
| `"fingerprint"`    | Native code ka hash automatic | ✅ Safest — native badla to runtime khud badlega |
| `"nativeVersion"`  | version + build number        | Har build alag runtime                           |
| `"1.0.0"` (string) | Manual                        | Full control                                     |

```
"runtimeVersion": { "policy": "fingerprint" }
```

**Update commands:**

```
eas update --channel production -m "Fix: calorie total galat tha"
eas update --branch production -m "..."
eas update --auto                                   # branch = git branch, message = last commit
eas update --channel preview -m "QA"
eas update -p android --channel production -m "Android only fix"
eas update --environment production --channel production -m "..."   # EAS env vars ke saath

eas update:list
eas update:list --branch production
eas update:view <GROUP_ID>
eas update:rollback                                  # pichla update / embedded bundle par wapas
eas update:republish --group <GROUP_ID> --branch production
eas update:delete <GROUP_ID>
eas update:roll-back-to-embedded --branch production

# ── Channels & branches ───────────────────────
eas channel:list
eas channel:view production
eas channel:create staging
eas channel:edit production --branch release-1.3     # channel ko naye branch par point karo
eas branch:list
eas branch:create release-1.3
eas branch:rename --from old --to new
eas branch:delete old

# ── Gradual rollout ───────────────────────────
eas channel:rollout production --action create --branch release-1.3 --percent 10
eas channel:rollout production --action edit --percent 50
eas channel:rollout production --action end --outcome republish-and-revert
eas update --channel production --rollout-percentage 10 -m "..."     # update-level rollout

# ── Fingerprint (rebuild chahiye ya nahi?) ────
npx expo-updates fingerprint:generate
eas fingerprint:compare                              # do builds / local vs build compare
```

**App ke andar update check (custom UI):**

```
import * as Updates from 'expo-updates';

async function checkUpdate() {
  if (__DEV__) return;
  const res = await Updates.checkForUpdateAsync();
  if (res.isAvailable) {
    await Updates.fetchUpdateAsync();
    Alert.alert('Update ready', 'Naya version install karein?', [
      { text: 'Baad mein' },
      { text: 'Restart', onPress: () => Updates.reloadAsync() },
    ]);
  }
}

// Hook version
const { isUpdateAvailable, isUpdatePending } = Updates.useUpdates();
useEffect(() => { if (isUpdatePending) Updates.reloadAsync(); }, [isUpdatePending]);

Updates.channel;          // "production"
Updates.runtimeVersion;   // "1.0.0"
Updates.updateId;         // current update id
```

**OTA vs Store build — decision:**

| Change                                | OTA (`eas update`) | Store build (`eas build` + `submit`) |
| ------------------------------------- | ------------------ | ------------------------------------ |
| JS/TS bug fix, UI change, text        | ✅                 | —                                    |
| Images / fonts (JS se loaded)         | ✅                 | —                                    |
| Naya native package                   | ❌                 | ✅                                   |
| app.json plugins / permissions / icon | ❌                 | ✅                                   |
| Expo SDK upgrade                      | ❌                 | ✅                                   |
| Version number (store mein dikhe)     | ❌                 | ✅                                   |

---

### 21.18 Upgrading Expo SDK

```
git checkout -b upgrade/expo-sdk-next

npx expo install expo@latest             # latest SDK
npx expo install expo@^<SDK_VERSION>.0.0 # specific SDK
npx expo install --fix                   # baaki packages compatible versions par
npx expo-doctor                          # problems check

# Native folders fresh
npx expo prebuild --clean                # CNG
# (bare workflow: native changes Expo changelog / Upgrade Helper se manually)

rm -rf node_modules && npm install
npx expo start --dev-client -c
eas build --profile development -p all   # naya dev build (SDK upgrade = native change)
```

Tips:

- Ek-ek SDK upgrade karo (jump mat karo).
- Expo blog ka SDK release post + "Breaking changes" padho.
- Deprecated packages replace karo (jaise `expo-av` → `expo-video` / `expo-audio`).
- Upgrade ke baad naya store build + naya `runtimeVersion` aata hai.

---

### 21.19 Expo Modules API (Native Code in Expo)

```
npx create-expo-module@latest --local          # app ke andar: modules/my-module
npx create-expo-module@latest expo-my-module   # alag npm library
npx expo run:android                           # rebuild
```

**Swift (`modules/step-counter/ios/StepCounterModule.swift`):**

```
import ExpoModulesCore

public class StepCounterModule: Module {
  public func definition() -> ModuleDefinition {
    Name("StepCounter")
    Function("hello") { (name: String) -> String in
      return "Hello \(name) from iOS"
    }
    AsyncFunction("getSteps") { (promise: Promise) in
      promise.resolve(1234)
    }
    Events("onStep")
  }
}
```

**Kotlin (`modules/step-counter/android/.../StepCounterModule.kt`):**

```
package expo.modules.stepcounter

import expo.modules.kotlin.modules.Module
import expo.modules.kotlin.modules.ModuleDefinition

class StepCounterModule : Module() {
  override fun definition() = ModuleDefinition {
    Name("StepCounter")
    Function("hello") { name: String -> "Hello $name from Android" }
    AsyncFunction("getSteps") { 1234 }
    Events("onStep")
  }
}
```

**JS:**

```
import { requireNativeModule } from 'expo-modules-core';
const StepCounter = requireNativeModule('StepCounter');
StepCounter.hello('Rahul');
const steps = await StepCounter.getSteps();
```

---

### 21.20 CI/CD: EAS Workflows & GitHub Actions

**Option 1 — EAS Workflows (`.eas/workflows/*.yml`)**

```
# .eas/workflows/production.yml
name: Production release

on:
  push:
    branches: ['main']

jobs:
  fingerprint:
    type: fingerprint

  build_android:
    type: build
    params:
      platform: android
      profile: production

  build_ios:
    type: build
    params:
      platform: ios
      profile: production

  submit_android:
    type: submit
    needs: [build_android]
    params:
      build_id: ${{ needs.build_android.outputs.build_id }}

  submit_ios:
    type: submit
    needs: [build_ios]
    params:
      build_id: ${{ needs.build_ios.outputs.build_id }}
```

```
# .eas/workflows/preview-update.yml — har PR par OTA preview
name: Preview update
on:
  pull_request:
    branches: ['*']
jobs:
  publish_update:
    type: update
    params:
      branch: ${{ github.head_ref || github.ref_name }}
```

```
eas workflow:run .eas/workflows/production.yml
eas workflow:runs                  # history
eas workflow:validate .eas/workflows/production.yml
```

> Expo dashboard par GitHub repo connect karo (Project → GitHub) taaki push par workflows chalein.

**Option 2 — GitHub Actions + EAS**

```
# .github/workflows/eas.yml
name: EAS
on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npx expo lint
      - run: npx jest --ci
      - run: npx expo-doctor

  preview-update:
    if: github.event_name == 'pull_request'
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - uses: expo/expo-github-action@v8
        with: { eas-version: latest, token: '${{ secrets.EXPO_TOKEN }}' }
      - run: npm ci
      - run: eas update --auto --non-interactive

  production:
    if: github.ref == 'refs/heads/main'
    needs: check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - uses: expo/expo-github-action@v8
        with: { eas-version: latest, token: '${{ secrets.EXPO_TOKEN }}' }
      - run: npm ci
      - run: eas build --platform all --profile production --non-interactive --no-wait --auto-submit
```

> `EXPO_TOKEN`: expo.dev → Account settings → Access tokens → GitHub repo → Settings → Secrets mein daalo.

---

### 21.21 Expo Web & EAS Hosting

```
npx expo install react-dom react-native-web @expo/metro-runtime
npx expo start --web                         # browser mein chalao (ya terminal mein w)
npx expo export --platform web               # dist/ folder banega
npx expo serve                               # dist locally test karo

# Deploy (EAS Hosting)
eas deploy                                   # preview URL
eas deploy --prod                            # production URL (yourapp.expo.app)
eas deploy --alias staging
```

`app.json` → `"web": { "output": "static" }` (static site) ya `"server"` (API routes ke saath).

---

### 21.22 Expo Troubleshooting

| Problem                                                              | Solution                                                                                                    |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Some dependencies are incompatible with the installed expo version` | `npx expo install --fix`                                                                                    |
| Expo Go mein "native module not found"                               | Package Expo Go mein nahi hai → dev build use karo (`expo-dev-client`)                                      |
| Dev build crash after adding package                                 | Native package → `npx expo run:android` / naya `eas build --profile development`                            |
| app.json change ka asar nahi                                         | `npx expo prebuild --clean` → rebuild                                                                       |
| `.env` value `undefined`                                             | Naam `EXPO_PUBLIC_` se shuru karo → `npx expo start -c`                                                     |
| EAS build fail                                                       | expo.dev par build logs padho → local `npx expo prebuild --clean && npx expo run:android` se reproduce karo |
| `eas build` Node version error                                       | eas.json → `"node": "22.11.0"`                                                                              |
| Duplicate / mismatched native deps                                   | `npx expo-doctor` → suggestions follow karo · `npm dedupe`                                                  |
| OTA update nahi aa raha                                              | `runtimeVersion` match? `channel` sahi? App 2 baar restart karo · `eas update:list` check                   |
| OTA ke baad crash                                                    | `eas update:rollback` turant · native change OTA se nahi jaata                                              |
| iOS credentials error                                                | `eas credentials -p ios` → reset / regenerate                                                               |
| Android "App not installed" (signature)                              | Purana app uninstall karo (dev vs prod keystore alag)                                                       |
| Push token nahi milta                                                | Real device chahiye · `projectId` pass karo · FCM credentials `eas credentials` mein                        |
| Metro "Unable to resolve"                                            | `npx expo start -c` · import path check · `npm install`                                                     |
| Tunnel nahi chalta                                                   | `npm i -g @expo/ngrok` · ya `--lan` / USB + `--localhost`                                                   |
| Sab kuch toot gaya 🔥                                                | `rm -rf node_modules .expo android ios && npm install && npx expo prebuild --clean && npx expo run:android` |

```
npx expo-doctor                     # pehle hamesha ye
npx expo-env-info                   # bug report ke liye environment info
npx expo install --check
npx expo config --type public
```

---

## 22\. Updates: Versioning\, OTA & Upgrading React Native

### 22.1 Semantic versioning 🟢

```
MAJOR.MINOR.PATCH   →   2.4.1
  │     │     └── bug fixes
  │     └──────── new features (backward-compatible)
  └────────────── breaking changes
```

```
npm version patch                     # 1.0.0 → 1.0.1  (+ git tag)
npm version minor                     # 1.0.1 → 1.1.0
npm version major                     # 1.1.0 → 2.0.0
npm version 2.5.0 --no-git-tag-version

# Bump native versions automatically
npx react-native-version              # syncs package.json version → Android + iOS
npx react-native-version --never-amend --increment-build

# iOS manually (in ios/)
agvtool next-version -all             # build number +1
agvtool new-marketing-version 2.5.0

# Android: edit android/app/build.gradle → versionCode (+1) & versionName
```

| Store field                    | Android       | iOS                                              |
| ------------------------------ | ------------- | ------------------------------------------------ |
| User-visible version           | `versionName` | `CFBundleShortVersionString` (Marketing Version) |
| Internal build (must increase) | `versionCode` | `CFBundleVersion` (Build)                        |

### 22.2 Over-the-Air (OTA) JS updates 🟡

> ⚠️ Microsoft **App Center / CodePush was retired (March 2025)**. Use one of the options below. OTA can only change **JS & assets**. Native code changes require a new store build. Follow store policies.

**Expo Updates / EAS Update** (works with bare RN too):

```
npx expo install expo-updates
eas update:configure
eas update --channel production --message "Hotfix: cart total"
eas update:rollback
```

**Self-hosted / alternatives**: `hot-updater`, community `code-push-server` forks, Revopush, Stallion.

```
npm i hot-updater @hot-updater/react-native     # example: self-hosted OTA
npx hot-updater init
npx hot-updater deploy -p ios
npx hot-updater deploy -p android
```

### 22.3 Upgrading React Native versions 🔴

```
# 1. Check current
npx react-native info
npm ls react-native

# 2. See exact file diffs between versions (MOST IMPORTANT)
#    https://react-native-community.github.io/upgrade-helper/?from=0.85.0&to=0.88.1

# 3. Automated attempt
npx react-native upgrade                 # to latest
npx react-native upgrade 0.88.1          # to specific version

# 4. Or manual
npm i react-native@0.88.1 react@<matching> @react-native/babel-preset@0.88.1 \
      @react-native/metro-config@0.88.1 @react-native/typescript-config@0.88.1 \
      @react-native/eslint-config@0.88.1
#   → apply native file changes from Upgrade Helper

# 5. Reinstall & clean
rm -rf node_modules && npm install
cd ios && bundle install && bundle exec pod install --repo-update && cd ..
cd android && ./gradlew clean && cd ..
npx react-native start --reset-cache

# 6. Update other libs
npm outdated
npx npm-check-updates -i                 # interactive upgrade of deps
```

Upgrade tips:

- Upgrade **one minor version at a time** for big jumps.
- Read the release blog post for breaking changes.
- Check libraries on [https://reactnative.directory](https://reactnative.directory/) for New Architecture support.
- Create a branch: `git checkout -b upgrade/rn-0.88`.

### 22.4 Hotfix flow

```
git checkout main && git pull
git checkout -b hotfix/1.4.1
# fix → test
npm version patch
# JS-only? → OTA update.  Native change? → new store build:
cd android && ./gradlew bundleRelease && cd ..
git push origin hotfix/1.4.1 --follow-tags
```

---

## 23\. Native Modules\, Turbo Modules & Fabric Components 🔴

> Since 0.82+ the **New Architecture is the only architecture** (Fabric + TurboModules + JSI, bridgeless).

```
# Scaffold a standalone library
npx create-react-native-library@latest react-native-my-module
#   choose: Turbo module / Fabric view / Nitro module

# Generate codegen artifacts from your spec files
cd android && ./gradlew generateCodegenArtifactsFromSchema && cd ..
cd ios && bundle exec pod install && cd ..          # iOS codegen runs during pod install
npx @react-native-community/cli codegen             # run codegen manually (if available in your CLI version)

# Check new arch flag
grep newArchEnabled android/gradle.properties

# Expo Modules API (Swift / Kotlin, simplest DX)
npx create-expo-module@latest my-module
npx create-expo-module@latest --local               # module inside current app

# Nitro Modules (high performance)
npm i react-native-nitro-modules
npx nitrogen@latest init
npx nitrogen
```

Spec example (`specs/NativeCalculator.ts`):

```
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  add(a: number, b: number): Promise<number>;
}
export default TurboModuleRegistry.getEnforcing<Spec>('NativeCalculator');
```

---

## 24\. Performance\, Bundling & Profiling

```
# Create JS bundles manually
npx react-native bundle --platform android --dev false --entry-file index.js \
  --bundle-output android/app/src/main/assets/index.android.bundle \
  --assets-dest android/app/src/main/res --minify true

npx react-native bundle --platform ios --dev false --entry-file index.js \
  --bundle-output ios/main.jsbundle --assets-dest ios \
  --sourcemap-output ios/main.jsbundle.map

# Bundle size analysis
npx react-native-bundle-visualizer
npx react-native-bundle-visualizer --platform android
npx source-map-explorer ios/main.jsbundle ios/main.jsbundle.map

# Hermes profiling
# 1. Dev Menu → "Enable Sampling Profiler" → use app → disable
npx react-native profile-hermes ./profiles          # pulls & converts .cpuprofile
# open in Chrome DevTools → Performance tab or React Native DevTools

# Compile Hermes bytecode manually (advanced)
node_modules/react-native/sdks/hermesc/osx-bin/hermesc -emit-binary -out index.hbc index.bundle

# Flashlight (Android perf score, like Lighthouse)
curl https://get.flashlight.dev | bash
flashlight measure
flashlight test --bundleId com.myapp --testCommand "maestro test flow.yaml"

# Android systrace / Perfetto
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 10s sched freq gfx view
```

Quick wins: `FlashList` over `FlatList`, `React.memo`/`useCallback`, `react-native-fast-image`/`expo-image`, avoid inline functions in large lists, Reanimated for animations, enable R8, remove `console.*` in release.

---

## 25\. CI/CD with GitHub Actions

`.github/workflows/ci.yml`

```
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npx jest --ci --coverage

  android:
    needs: quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - uses: actions/setup-java@v4
        with: { distribution: zulu, java-version: 17, cache: gradle }
      - run: npm ci
      - name: Decode keystore
        run: echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > android/app/my-upload-key.keystore
      - name: Build AAB
        working-directory: android
        env:
          MYAPP_UPLOAD_STORE_FILE: my-upload-key.keystore
          MYAPP_UPLOAD_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          MYAPP_UPLOAD_STORE_PASSWORD: ${{ secrets.ANDROID_STORE_PASSWORD }}
          MYAPP_UPLOAD_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
        run: ./gradlew bundleRelease -PMYAPP_UPLOAD_STORE_FILE=$MYAPP_UPLOAD_STORE_FILE -PMYAPP_UPLOAD_KEY_ALIAS=$MYAPP_UPLOAD_KEY_ALIAS -PMYAPP_UPLOAD_STORE_PASSWORD=$MYAPP_UPLOAD_STORE_PASSWORD -PMYAPP_UPLOAD_KEY_PASSWORD=$MYAPP_UPLOAD_KEY_PASSWORD
      - uses: actions/upload-artifact@v4
        with:
          name: app-release-aab
          path: android/app/build/outputs/bundle/release/app-release.aab

  ios:
    needs: quality
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - uses: ruby/setup-ruby@v1
        with: { bundler-cache: true }
      - run: npm ci
      - run: cd ios && bundle exec pod install
      - name: Build (simulator, no signing)
        run: |
          xcodebuild -workspace ios/MyApp.xcworkspace -scheme MyApp \
            -configuration Release -sdk iphonesimulator \
            -destination 'generic/platform=iOS Simulator' \
            CODE_SIGNING_ALLOWED=NO build
```

Expo/EAS in CI:

```
      - uses: expo/expo-github-action@v8
        with: { eas-version: latest, token: ${{ secrets.EXPO_TOKEN }} }
      - run: eas build --platform all --profile production --non-interactive --no-wait
      - run: eas update --auto --non-interactive
```

---

## 26\. Git Workflow for React Native Projects

```
git init
git add .
git commit -m "chore: initial React Native project"
git branch -M main
git remote add origin https://github.com/<user>/MyApp.git
git push -u origin main

# Feature flow
git checkout -b feature/login-screen
git add -A && git commit -m "feat(auth): add login screen"
git push -u origin feature/login-screen
gh pr create --fill                       # GitHub CLI

# Release flow
git checkout -b release/1.2.0
npm version minor
git push origin release/1.2.0 --follow-tags
gh release create v1.2.0 --generate-notes
```

**Must-have `.gitignore` entries** (template already includes most):

```
node_modules/
.expo/
dist/
# Android
android/app/build/
android/build/
android/.gradle/
android/local.properties
*.keystore
!debug.keystore
*.jks
# iOS
ios/Pods/
ios/build/
*.xcuserstate
DerivedData/
*.ipa
*.dSYM.zip
# Env & secrets
.env
.env.*
!.env.example
google-services.json        # optional: keep out if repo is public
GoogleService-Info.plist    # optional
# Misc
coverage/
*.log
.DS_Store
```

Conventional commit prefixes: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.

---

## 27\. Clean\, Reset & Troubleshooting

### 27.1 The "Nuclear Clean" 🔥

```
# Watchman
watchman watch-del-all
watchman shutdown-server

# Metro / temp caches
rm -rf $TMPDIR/metro-* $TMPDIR/haste-map-* $TMPDIR/react-*
npx react-native start --reset-cache

# Node modules
rm -rf node_modules package-lock.json   # (or yarn.lock / pnpm-lock.yaml — only if needed!)
npm cache clean --force
npm install

# iOS
cd ios
rm -rf Pods Podfile.lock build
pod cache clean --all
bundle exec pod install --repo-update
cd ..
rm -rf ~/Library/Developer/Xcode/DerivedData

# Android
cd android
./gradlew clean
./gradlew --stop
rm -rf .gradle app/build build
cd ..
rm -rf ~/.gradle/caches                 # heavy: re-downloads everything

# Built-in helper (interactive: choose what to clean)
npx react-native clean
npx react-native clean --include metro,watchman,android,cocoapods,npm
```

One-liner:

```
watchman watch-del-all; rm -rf node_modules ios/Pods ios/build android/app/build $TMPDIR/metro-*; npm i; npx pod-install; npx react-native start --reset-cache
```

### 27.2 Common errors → fixes

| Error                                                   | Fix                                                                                         |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `Unable to load script. Make sure you're running Metro` | Start Metro; `adb reverse tcp:8081 tcp:8081`; same Wi-Fi for devices                        |
| `Unable to resolve module ...`                          | `npm i`, then `npx react-native start --reset-cache`                                        |
| `No bundle URL present` (iOS)                           | Metro not running / kill port 8081 and restart                                              |
| `SDK location not found`                                | Create `android/local.properties` → `sdk.dir=/Users/you/Library/Android/sdk`                |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE`                    | `adb uninstall com.myapp` (signature mismatch)                                              |
| `INSTALL_FAILED_INSUFFICIENT_STORAGE`                   | Wipe emulator: `emulator -avd X -wipe-data`                                                 |
| `Could not determine java version` / Gradle JDK error   | Use JDK 17; set `JAVA_HOME`; Android Studio → Gradle JDK                                    |
| `Execution failed for task ':app:mergeDexRelease'`      | Enable multidex / clean build                                                               |
| `Command PhaseScriptExecution failed` (iOS)             | Check Node path: create `ios/.xcode.env.local` with `export NODE_BINARY=$(command -v node)` |
| `CocoaPods could not find compatible versions`          | `cd ios && pod install --repo-update`                                                       |
| Sandbox: rsync deny (Xcode 15+)                         | Build Settings → `ENABLE_USER_SCRIPT_SANDBOXING = NO`                                       |
| `EMFILE: too many open files`                           | `brew install watchman`                                                                     |
| Port 8081 already in use                                | `npx kill-port 8081` or `--port 8082`                                                       |
| `Invariant Violation: "main" has not been registered`   | App name mismatch in `index.js` vs `MainActivity`/`AppDelegate`; restart Metro              |
| Duplicate React / hooks errors                          | `npm ls react` → dedupe                                                                     |
| Emulator no internet                                    | `emulator -avd X -dns-server 8.8.8.8`                                                       |
| Release build crashes, debug works                      | Check ProGuard rules, `adb logcat *:E`, missing env vars                                    |
| iOS signing errors                                      | Xcode → Signing & Capabilities → correct Team, bundle id, profile                           |

---

## 28\. Out\-of\-Tree Platforms

```
# Web
npm i react-dom react-native-web
npx expo start --web                                  # easiest via Expo

# Windows 🪟
npx @react-native-community/cli@latest init MyApp --version <rnw-compatible-version>
cd MyApp
npx react-native-windows-init --overwrite
npx react-native run-windows
npx react-native run-windows --release

# macOS 🍎
npx react-native-macos-init
npx react-native run-macos

# TV (Android TV / tvOS)
npm i react-native@npm:react-native-tvos@latest

# visionOS
npx @callstack/react-native-visionos-cli init MyVisionApp
```

---

## 29\. Keyboard Shortcuts

| Where            | Shortcut                    | Action                                       |
| ---------------- | --------------------------- | -------------------------------------------- |
| iOS Simulator    | `Cmd + R`                   | Reload                                       |
| iOS Simulator    | `Cmd + D`                   | Dev Menu                                     |
| iOS Simulator    | `Cmd + Shift + H`           | Home                                         |
| iOS Simulator    | `Cmd + K`                   | Toggle keyboard                              |
| iOS Simulator    | `Cmd + ← / →`               | Rotate                                       |
| Android Emulator | `R R` (double tap R)        | Reload                                       |
| Android Emulator | `Cmd/Ctrl + M`              | Dev Menu                                     |
| Android Emulator | `Ctrl + ← / →`              | Rotate                                       |
| Metro terminal   | `r` / `d` / `j` / `i` / `a` | Reload / Dev Menu / DevTools / iOS / Android |
| Dev Menu         | "Toggle Element Inspector"  | Inspect UI elements                          |
| Dev Menu         | "Show Perf Monitor"         | FPS & memory overlay                         |
| Dev Menu         | "Disable Fast Refresh"      | Toggle hot reload                            |

---

## 30\. A → Z Command Index \(Cheat Sheet\)

| Letter | Command                                               | Purpose                    |
| ------ | ----------------------------------------------------- | -------------------------- |
| **A**  | `adb devices`                                         | List Android devices       |
|        | `adb reverse tcp:8081 tcp:8081`                       | Metro over USB             |
|        | `adb logcat -s ReactNativeJS`                         | JS logs (Android)          |
|        | `adb install / uninstall`                             | Install / remove APK       |
|        | `agvtool next-version -all`                           | Bump iOS build number      |
|        | `avdmanager create avd`                               | Create emulator            |
|        | `apksigner verify`                                    | Verify APK signature       |
| **B**  | `npx react-native bundle`                             | Create JS bundle           |
|        | `npx react-native build-android` / `build-ios`        | Build without running      |
|        | `bundle exec pod install`                             | Pods with pinned CocoaPods |
|        | `bundletool build-apks`                               | AAB → APK set              |
| **C**  | `npx @react-native-community/cli@latest init`         | Create project             |
|        | `npx create-expo-app@latest`                          | Create Expo project        |
|        | `npx create-react-native-library`                     | Create native library      |
|        | `npx react-native config`                             | Show project config        |
|        | `npx react-native clean`                              | Clean caches               |
|        | `corepack enable`                                     | Enable yarn/pnpm           |
| **D**  | `npx react-native doctor`                             | Environment health check   |
|        | `npx detox build / test`                              | E2E testing                |
|        | `npx depcheck`                                        | Unused dependencies        |
| **E**  | `eas build` / `eas submit` / `eas update`             | Expo cloud services        |
|        | `emulator -avd <name>`                                | Launch Android emulator    |
|        | `npx eslint . --fix`                                  | Lint & fix                 |
|        | `npx expo start / prebuild / install`                 | Expo CLI                   |
|        | `ENVFILE=.env.x`                                      | Select env file            |
| **F**  | `fastlane <lane>`                                     | Automate builds & releases |
|        | `firebase appdistribution:distribute`                 | Beta distribution          |
| **G**  | `./gradlew assembleRelease`                           | Release APK                |
|        | `./gradlew bundleRelease`                             | Release AAB                |
|        | `./gradlew clean` / `--stop`                          | Clean / stop daemons       |
|        | `./gradlew signingReport`                             | SHA keys                   |
|        | `gh pr create` / `gh release create`                  | GitHub CLI                 |
| **H**  | `npx react-native profile-hermes`                     | Hermes CPU profile         |
|        | `npx husky init`                                      | Git hooks                  |
| **I**  | `npx react-native info`                               | Environment info           |
|        | `npm install` / `npm ci`                              | Install deps               |
| **J**  | `npx jest` (`--watch`, `--coverage`, `-u`)            | Unit tests                 |
|        | Press `j` in Metro                                    | Open DevTools              |
| **K**  | `keytool -genkeypair`                                 | Create keystore            |
|        | `npx kill-port 8081`                                  | Free Metro port            |
|        | `npx knip`                                            | Unused code                |
| **L**  | `npx react-native log-android` / `log-ios`            | Stream logs                |
|        | `lsof -i :8081`                                       | Find process on port       |
| **M**  | `maestro test` / `maestro studio`                     | E2E flows                  |
|        | `fastlane match`                                      | iOS cert sync              |
|        | `npx metro-symbolicate`                               | Symbolicate stack          |
| **N**  | `nvm install --lts` / `nvm use`                       | Node versions              |
|        | `npm version patch/minor/major`                       | Bump version               |
|        | `npx npm-check-updates -i`                            | Upgrade deps               |
|        | `npx nitrogen`                                        | Nitro module codegen       |
| **O**  | `npm outdated`                                        | Outdated packages          |
|        | `open ios/MyApp.xcworkspace`                          | Open Xcode                 |
| **P**  | `npx pod-install`                                     | Install pods from root     |
|        | `pod install --repo-update` / `pod deintegrate`       | CocoaPods                  |
|        | `npx patch-package <pkg>`                             | Patch node_modules         |
|        | `npx prettier --write .`                              | Format code                |
| **Q**  | QA: `eas build --profile preview` / `assembleRelease` | Tester builds              |
| **R**  | `npx react-native run-android`                        | Run on Android             |
|        | `npx react-native run-ios`                            | Run on iOS                 |
|        | `--reset-cache`                                       | Clear Metro cache          |
|        | `npx react-native-version`                            | Sync native versions       |
|        | `npx react-native-bundle-visualizer`                  | Bundle size                |
| **S**  | `npx react-native start`                              | Start Metro                |
|        | `sdkmanager --licenses`                               | Android SDK                |
|        | `xcrun simctl ...`                                    | iOS simulator control      |
|        | `npx @sentry/wizard -i reactNative`                   | Crash reporting            |
|        | `fastlane supply`                                     | Upload to Play             |
| **T**  | `npx tsc --noEmit`                                    | Type check                 |
|        | `taskkill /PID <pid> /F`                              | 🪟 kill process            |
| **U**  | `npx react-native upgrade`                            | Upgrade RN                 |
|        | Upgrade Helper website                                | Native diffs               |
|        | `eas update:rollback`                                 | Roll back OTA              |
| **V**  | `node -v`, `java -version`, `xcodebuild -version`     | Tool versions              |
| **W**  | `watchman watch-del-all`                              | Reset Watchman             |
|        | `./gradlew wrapper --gradle-version`                  | Update Gradle              |
| **X**  | `xcodebuild archive / -exportArchive`                 | iOS release                |
|        | `xcrun altool --upload-app`                           | Upload IPA                 |
|        | `xcode-select --install`                              | CLI tools                  |
|        | `xcrun devicectl list devices`                        | Physical iOS devices       |
| **Y**  | `yarn` / `yarn add` / `yarn why`                      | Yarn commands              |
| **Z**  | `source ~/.zshrc`                                     | Reload shell env vars      |

---

## 31\. 🎯 Interview Guidebook \(2–6 Years Experience\)

> A complete preparation guide for **Mid-level (2–3 yrs)**, **Senior (4–5 yrs)** and **Lead / Staff (5–6+ yrs)** React Native roles. Answers are short, interview-ready summaries. Each question has a short **Answer** below it.

### 31.1 Interview Guide Contents

- [31.2 What Interviewers Expect at Each Level](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#312-what-interviewers-expect-at-each-level)
- [31.3 Typical Interview Process (Rounds)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#313-typical-interview-process-rounds)
- [31.4 4-Week Preparation Plan](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#314-4-week-preparation-plan)
- [31.5 JavaScript & TypeScript Questions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#315-javascript--typescript-questions)
- [31.6 React Fundamentals & Hooks](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#316-react-fundamentals--hooks)
- [31.7 React Native Core](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#317-react-native-core)
- [31.8 New Architecture (JSI, Fabric, TurboModules, Hermes)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#318-new-architecture-jsi-fabric-turbomodules-hermes)
- [31.9 Navigation](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#319-navigation)
- [31.10 State Management & Data Fetching](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3110-state-management--data-fetching)
- [31.11 Performance Optimization](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3111-performance-optimization)
- [31.12 Native Modules & Platform-Specific Code](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3112-native-modules--platform-specific-code)
- [31.13 Storage, Networking, Offline & Security](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3113-storage-networking-offline--security)
- [31.14 Animations & Gestures](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3114-animations--gestures)
- [31.15 Testing & Debugging](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3115-testing--debugging)
- [31.16 Build, Release, CI/CD & OTA](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3116-build-release-cicd--ota)
- [31.17 Expo Questions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3117-expo-questions)
- [31.18 Scenario / Problem-Solving Questions](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3118-scenario--problem-solving-questions)
- [31.19 Live Coding Challenges (with Solutions)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3119-live-coding-challenges-with-solutions)
- [31.20 Mobile System Design (Senior / Lead)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3120-mobile-system-design-senior--lead)
- [31.21 Leadership & Architecture Questions (5–6 yrs)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3121-leadership--architecture-questions-56-yrs)
- [31.22 Behavioral Questions (STAR Method)](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3122-behavioral-questions-star-method)
- [31.23 HR Round & Salary Negotiation](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3123-hr-round--salary-negotiation)
- [31.24 Questions YOU Should Ask the Interviewer](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3124-questions-you-should-ask-the-interviewer)
- [31.25 Resume & Portfolio Tips](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3125-resume--portfolio-tips)
- [31.26 Common Mistakes to Avoid](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3126-common-mistakes-to-avoid)
- [31.27 Final Day-Before Checklist](https://claude.ai/chat/aa49f83c-10cf-49b4-8e18-8d9303056ecf#3127-final-day-before-checklist)

---

### 31.2 What Interviewers Expect at Each Level

| Area              | 2–3 Years (Mid)                                 | 4–5 Years (Senior)                              | 5–6+ Years (Lead / Staff)                |
| ----------------- | ----------------------------------------------- | ----------------------------------------------- | ---------------------------------------- |
| **JS / TS**       | Closures, async/await, ES6+, basic generics     | Event loop details, advanced TS types, memory   | Sets TS standards, typed API layers      |
| **React**         | Hooks, props/state, lifecycle                   | Reconciliation, memoization, custom hooks       | Rendering architecture, design patterns  |
| **React Native**  | Core components, styling, navigation, API calls | Performance, native modules, New Architecture   | Platform strategy, brownfield, monorepos |
| **State**         | Redux Toolkit / Context basics                  | Choosing the right tool, server vs client state | Data-layer architecture, offline sync    |
| **Native**        | Run builds, install pods, fix Gradle basics     | Write TurboModules, debug native crashes        | Owns native layer, SDK integrations      |
| **Testing**       | Jest unit tests                                 | RNTL + E2E (Detox/Maestro)                      | Test strategy, quality gates in CI       |
| **Release**       | Generate signed APK/IPA                         | CI/CD, OTA updates, versioning                  | Release trains, rollouts, monitoring     |
| **System design** | Not usually asked                               | Feature-level design                            | Full app architecture & trade-offs       |
| **Soft skills**   | Team player, learns fast                        | Mentors juniors, owns features                  | Leads teams, influences roadmap, hiring  |

---

### 31.3 Typical Interview Process (Rounds)

| Round                             | Duration   | What happens                                     | How to win                                   |
| --------------------------------- | ---------- | ------------------------------------------------ | -------------------------------------------- |
| 1\. Recruiter screen              | 15–30 min  | Experience, notice period, salary expectation    | Have a 60-second intro + clear numbers ready |
| 2\. Online assessment             | 60–90 min  | JS/DSA problems, MCQs (HackerRank, etc.)         | Practice arrays, strings, hashmaps, async JS |
| 3\. Technical round 1             | 60 min     | JS + React + RN fundamentals                     | Explain _why_, not just _what_               |
| 4\. Live coding / machine coding  | 60–120 min | Build a screen (list + search + API)             | Clean structure, loading/error states, types |
| 5\. Technical round 2 / deep dive | 60 min     | Performance, native, architecture, past projects | Use real examples with numbers               |
| 6\. System design \(senior\+\)    | 45–60 min  | Design an app (chat, feed, e-commerce)           | Requirements → architecture → trade-offs     |
| 7\. Managerial / behavioral       | 45 min     | Conflicts, ownership, failures                   | STAR stories                                 |
| 8\. HR / offer                    | 30 min     | Compensation, joining date                       | Negotiate politely with data                 |

**Your 60-second intro template:**

> "I'm a React Native developer with **X years** of experience building **[type]** apps used by **[N users]**. At **[Company]**, I **[biggest achievement with a metric, e.g. cut app start time by 40%]**. I work across JS/TypeScript and the native layer — I've **[built native modules / set up CI/CD / migrated to New Architecture]**. I'm looking for a role where I can **[own features / lead a mobile team]**."

---

### 31.4 4-Week Preparation Plan

| Week  | Focus                                        | Daily tasks (2–3 hrs)                                                                                     |
| ----- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **1** | JavaScript, TypeScript, React                | 20 JS questions · 2 polyfills (debounce, Promise.all) · revise hooks · 2 DSA easy problems                |
| **2** | React Native core + performance + navigation | Build a FlatList app with pagination · study New Architecture · profile an app with DevTools              |
| **3** | Native, testing, CI/CD, release              | Write a small TurboModule · write RNTL tests · build a signed AAB + IPA · read your own past project code |
| **4** | System design + behavioral + mocks           | 1 system design/day · write 8 STAR stories · 3 mock interviews · revise this guide                        |

---

### 31.5 JavaScript & TypeScript Questions

#### 1\. What is a closure? Give a practical React Native example\. 🟢

**Answer:** A closure is a function that remembers variables from the scope where it was created, even after that scope has finished. In RN: a `setTimeout` or event listener inside `useEffect` captures the state value **at render time** → leads to **stale closures**. Fix with dependency arrays, functional `setState(prev => …)`, or `useRef`.

#### 2\. Explain the event loop \(call stack\, microtasks\, macrotasks\)\. 🟡

**Answer:** The call stack runs synchronous code. When empty, the engine drains **all microtasks** (Promise callbacks, `queueMicrotask`) and then takes **one macrotask** (`setTimeout`, I/O). So `Promise.then` always runs before `setTimeout(fn, 0)`. In RN, JS runs on a single JS thread — long synchronous work blocks touches, animations (JS-driven), and renders.

#### 3\. Output question 🟡

```
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
```

**Answer (Output):** `1 4 3 2` — sync first, then microtask (3), then macrotask (2).

#### 4. `var` vs `let` vs `const`; hoisting & TDZ. 🟢

**Answer:** `var` is function-scoped and hoisted with `undefined`. `let`/`const` are block-scoped and hoisted but in the **Temporal Dead Zone** until declared. `const` prevents re-assignment, not mutation of objects.

#### 5. `==` vs `===`, `null` vs `undefined`. 🟢

**Answer:** `===` compares without type coercion. `undefined` = not assigned; `null` = intentionally empty. Use `??` (nullish coalescing) instead of `||` when `0` or `''` are valid values.

#### 6\. How does `this` work? Arrow vs normal functions. 🟡

**Answer:** Normal functions get `this` from how they're called (object, `call/apply/bind`, `new`). Arrow functions capture `this` lexically from the surrounding scope — that's why class components used arrow methods for handlers.

#### 7\. Promise\.all vs allSettled vs race vs any\. 🟡

**Answer:**

- `all` — resolves when all resolve, rejects on first rejection.
- `allSettled` — waits for all, returns status of each (great for parallel API calls where partial failure is ok).
- `race` — first settled (resolve or reject) wins — used for timeouts.
- `any` — first **fulfilled** wins; rejects only if all reject.

#### 8\. Debounce vs throttle — where do you use them in RN? 🟢

**Answer:** **Debounce**: run after the user stops for X ms → search input API calls.
**Throttle**: run at most once every X ms → scroll handlers, button spam prevention, analytics events.

#### 9\. Shallow copy vs deep copy\. 🟢

**Answer:** Spread `{...obj}` copies only the first level. Deep copy: `structuredClone(obj)` (available in Hermes in recent versions) or libraries like lodash `cloneDeep`. Matters for immutable state updates.

#### 10\. TypeScript: `interface` vs `type`; `unknown` vs `any`; generics. 🟡

**Answer:**

- `interface` is extendable & mergeable (good for object shapes/props); `type` supports unions, intersections, mapped/conditional types.
- `unknown` forces you to narrow before use; `any` disables checking.
- Generics make reusable typed code: `function useFetch<T>(url: string): { data?: T }`.

#### 11\. Explain utility types you use daily\. 🟡

**Answer:** `Partial<T>`, `Required<T>`, `Pick<T,K>`, `Omit<T,K>`, `Record<K,V>`, `ReturnType<F>`, `Awaited<T>`, `NonNullable<T>`. Example: typing React Navigation params with `NativeStackScreenProps<RootStackParamList, 'Profile'>`.

#### 12\. What are discriminated unions? Use case? 🔴

**Answer:** A union where each member has a literal tag:

```
type State =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: User[] };
```

TS narrows automatically in `switch(state.status)` — perfect for API/screen states, makes impossible states impossible.

#### 13\. Memory leaks in JS — common causes in RN apps\. 🔴

**Answer:** Uncleared timers/intervals, event listeners/subscriptions not removed in `useEffect` cleanup, closures holding large objects, global caches growing unbounded, setting state after unmount from late async callbacks (use `AbortController`).

---

### 31.6 React Fundamentals & Hooks

#### 14\. What is the Virtual DOM / reconciliation in React Native? 🟢

**Answer:** React builds a tree of elements, diffs the new tree against the previous one (reconciliation), and sends only the minimal changes. In RN, the renderer (Fabric) turns those changes into native view operations instead of DOM updates.

#### 15\. Why are `key`s important in lists? 🟢

**Answer:** Keys let React match items between renders. Using index as key breaks state/animations when items are inserted, removed or reordered. Use stable unique ids (`keyExtractor={item => item.id}`).

#### 16\. useEffect vs useLayoutEffect\. 🟡

**Answer:** `useEffect` runs after paint (async) — data fetching, subscriptions. `useLayoutEffect` runs synchronously after layout, before paint — measuring views to avoid flicker. With the New Architecture, layout effects and `measure` are synchronous and reliable.

#### 17\. useMemo vs useCallback vs React\.memo\. 🟡

**Answer:**

- `useMemo` caches a **computed value**.
- `useCallback` caches a **function reference**.
- `React.memo` skips re-rendering a component when props are shallow-equal. They work together: memoized child + stable callback props. Don't over-use — memoization has a cost. React Compiler (opt-in) can auto-memoize.

#### 18\. useRef — two uses\. 🟢

**Answer:**

1. Reference a component/native view (`ref.current.focus()`). 2) Keep a mutable value across renders **without** causing re-render (timers, previous values, latest callback).

#### 19\. Controlled vs uncontrolled TextInput\. 🟡

**Answer:** Controlled: `value` + `onChangeText` from state — easy validation, but re-renders on every keystroke. Uncontrolled: `defaultValue` + read via ref — better for performance in big forms (react-hook-form uses this approach).

#### 20\. What are custom hooks? Give an example you built\. 🟡

**Answer:** Reusable stateful logic functions starting with `use`. Examples: `useDebounce`, `useAppState` (foreground/background), `useKeyboard`, `useNetworkStatus`, `usePagination`.

#### 21\. Rules of hooks — why do they exist? 🟢

**Answer:** Call hooks only at top level and only from React functions. React tracks hooks by **call order**; conditionals would shift that order and mix up state.

#### 22\. Context API — when NOT to use it? 🟡

**Answer:** Every consumer re-renders when the context value changes. Avoid for high-frequency changing state (e.g. typing, scroll position, large lists). Split contexts, memoize values, or use Zustand/Redux with selectors.

#### 23\. What's new in React 19 relevant to RN? 🔴

**Answer:** `use()` hook for reading promises/context, Actions & `useActionState`, `useOptimistic`, `ref` as a regular prop (no `forwardRef` needed), improved Suspense, and the React Compiler for automatic memoization. Concurrent features (`useTransition`, `useDeferredValue`) work fully with the New Architecture.

#### 24\. Error boundaries — how do you handle crashes in production? 🟡

**Answer:** Class component with `getDerivedStateFromError` / `componentDidCatch` (or `react-error-boundary`) catches render errors and shows a fallback. Pair with Sentry/Crashlytics. Error boundaries **don't** catch errors in event handlers, async code or native crashes.

---

### 31.7 React Native Core

#### 25\. How does React Native work? \(the classic question\) 🟢

**Answer:** You write React components in JS/TS. The JS runs on a JS engine (Hermes). React computes UI changes, and the renderer (Fabric) creates **real native views** (UIView / android.view.View). Native capabilities are exposed through TurboModules. Communication happens through **JSI** — direct C++ bindings, no async JSON bridge anymore.

#### 26\. What threads exist in a RN app? 🟡

**Answer:**

- **Main/UI thread** — native rendering & touch events.
- **JS thread** — runs your React code.
- **Background thread(s)** — layout (Yoga) and native module work. If the JS thread is blocked, the UI may still scroll natively but taps/updates won't respond.

#### 27\. FlatList vs ScrollView vs SectionList vs FlashList\. 🟢

**Answer:**

- `ScrollView` renders all children — only for short content.
- `FlatList` virtualizes — renders only visible items.
- `SectionList` — virtualized with headers.
- `FlashList` (Shopify) — recycles views, much faster for long lists; needs `estimatedItemSize` in older versions.

#### 28\. Important FlatList performance props\. 🟡

**Answer:** `keyExtractor`, `getItemLayout` (fixed height), `initialNumToRender`, `maxToRenderPerBatch`, `windowSize`, `removeClippedSubviews` (Android), `onEndReachedThreshold`, memoized `renderItem`, avoid anonymous inline components.

#### 29\. How does styling work? Flexbox differences from web\. 🟢

**Answer:** `StyleSheet.create` with camelCase properties, unitless density-independent pixels. Yoga implements Flexbox with defaults: `flexDirection: 'column'`, `alignContent: 'flex-start'`, `flexShrink: 0`. No CSS cascade (except `Text` nesting inherits text styles).

#### 30\. How do you handle different screen sizes & safe areas? 🟢

**Answer:** Flexbox + percentages, `useWindowDimensions()`, `react-native-safe-area-context` (`SafeAreaView`/`useSafeAreaInsets`), `PixelRatio`, responsive breakpoints for tablets. Android 15+ apps are edge-to-edge by default — handle insets.

#### 31\. Platform\-specific code — ways to do it\. 🟢

**Answer:** `Platform.OS === 'ios'`, `Platform.select({ ios, android })`, file extensions `Button.ios.tsx` / `Button.android.tsx`, `Platform.Version` for OS versions.

#### 32\. Keyboard handling\. 🟡

**Answer:** `KeyboardAvoidingView` (`behavior="padding"` on iOS), `keyboardShouldPersistTaps="handled"` on ScrollViews, `Keyboard.dismiss()`, `react-native-keyboard-controller` for advanced, smooth handling.

#### 33\. App lifecycle — how do you detect background/foreground? 🟡

**Answer:** `AppState.addEventListener('change', state => …)` — states `active`, `background`, `inactive` (iOS). Used to refresh data, lock app, pause video, or save drafts.

#### 34\. Deep linking & universal links / app links\. 🟡

**Answer:** Custom scheme (`myapp://`) or HTTPS links (iOS Universal Links via `apple-app-site-association`, Android App Links via `assetlinks.json`). Configure `Linking` / React Navigation `linking` config. Test with `xcrun simctl openurl` and `adb shell am start -d`.

#### 35\. Push notifications architecture\. 🟡

**Answer:** APNs (iOS) and FCM (Android). Device gets a token → send to backend → backend sends via FCM/APNs. Libraries: `@react-native-firebase/messaging`, `notifee` for local/rich notifications, `expo-notifications`. Handle foreground, background, and quit-state taps; request permission (Android 13+ `POST_NOTIFICATIONS`).

#### 36\. Permissions handling\. 🟢

**Answer:** Declare in `Info.plist` (usage descriptions) and `AndroidManifest.xml`. Request at runtime with `react-native-permissions` or `PermissionsAndroid`. Handle `denied`, `blocked` (open Settings via `Linking.openSettings()`), and ask in context, not on launch.

#### 37\. Image optimization\. 🟡

**Answer:** Use correct sizes from CDN, WebP/AVIF, caching libraries (`expo-image`, `react-native-fast-image`), `resizeMode`, placeholders/blurhash, avoid huge local images, `@2x/@3x` assets.

#### 38\. Accessibility in RN\. 🟡

**Answer:** `accessible`, `accessibilityLabel`, `accessibilityRole`, `accessibilityHint`, `accessibilityState`, minimum 44×44 touch targets, support Dynamic Type/font scaling, test with VoiceOver & TalkBack.

---

### 31.8 New Architecture (JSI, Fabric, TurboModules, Hermes)

#### 39\. Old Bridge vs New Architecture\. 🟡

**Answer:** **Old**: JS ↔ Native via an async bridge that serialized JSON messages — slow, batched, no sync calls.
**New**: **JSI** lets JS hold direct references to C++ objects and call native methods synchronously. On top of JSI: **Fabric** (new renderer), **TurboModules** (lazy-loaded native modules), **Codegen** (type-safe interfaces from TS specs). Recent RN versions run **only** on the New Architecture (bridgeless).

#### 40\. What is JSI? 🔴

**Answer:** JavaScript Interface — a C++ API to the JS engine. Native code can expose host objects/functions directly to JS. Enables libraries like Reanimated, MMKV, VisionCamera frame processors, Skia — with zero serialization.

#### 41\. What is Fabric and what does it improve? 🔴

**Answer:** The new rendering system written in C++, shared across platforms. Supports synchronous layout/measurement, concurrent React features (Suspense, transitions), priority-based rendering, and better interop with native views.

#### 42\. What are TurboModules & Codegen? 🔴

**Answer:** TurboModules are native modules loaded **lazily** on first use (faster startup) and called via JSI. Codegen reads your TypeScript spec (`NativeX.ts`) and generates C++/ObjC/Java glue code, ensuring type safety between JS and native.

#### 43\. What is Hermes and why use it? 🟡

**Answer:** A JS engine optimized for React Native: **ahead-of-time compiles JS to bytecode** at build time → faster startup, lower memory, smaller download. Default engine; latest versions ship Hermes V1 by default. Supports DevTools debugging and sampling profiler.

#### 44\. How would you migrate an old app to the New Architecture? 🔴

**Answer:**

1. Upgrade RN step by step (Upgrade Helper). 2. Audit libraries on reactnative.directory for New Arch support; replace unmaintained ones. 3. Convert custom native modules to TurboModules / Fabric components (or use interop layer temporarily on versions that still have it). 4. Test thoroughly (E2E + manual on low-end devices). 5. Roll out with staged release + crash monitoring.

---

### 31.9 Navigation

#### 45\. Stack vs Tab vs Drawer navigators; nesting\. 🟢

**Answer:** Stack = push/pop screens; Tabs = bottom tabs; Drawer = side menu\. Common pattern: Root Stack → \(Auth Stack \| Main Tabs → each tab has its own Stack\)\. Keep nesting shallow to avoid complexity\.

#### 46\. Native Stack vs JS Stack\. 🟡

**Answer:** `@react-navigation/native-stack` uses native `UINavigationController`/Fragments via `react-native-screens` → native performance & gestures. JS `stack` is more customizable but slower.

#### 47\. How do you implement an authentication flow? 🟡

**Answer:** Conditionally render navigators based on auth state (not `navigate`):

```
{isSignedIn ? <Stack.Screen name="Home" … /> : <Stack.Screen name="Login" … />}
```

Store tokens in Keychain/Keystore, restore on launch while showing splash, refresh tokens with an interceptor.

#### 48\. Passing params & typing them\. 🟡

**Answer:** `navigation.navigate('Profile', { id })`, read via `route.params`. Type with a `RootStackParamList` and `NativeStackScreenProps`. Pass IDs, not large objects; fetch data from cache/store.

#### 49\. React Navigation vs Expo Router\. 🟡

**Answer:** Expo Router is built **on top of** React Navigation with **file-based routing**, automatic deep links, typed routes, and web support. React Navigation gives manual config and full control.

#### 50\. How to navigate from outside a component \(e\.g\.\, from a push handler\)? 🟡

**Answer:** Create a `navigationRef` with `createNavigationContainerRef()`, pass it to `NavigationContainer`, then call `navigationRef.navigate()` from anywhere (check `isReady()`).

---

### 31.10 State Management & Data Fetching

#### 51\. How do you choose a state management solution? 🟡

**Answer:**

- **Server state** (API data): TanStack Query / RTK Query — caching, refetch, pagination.
- **Global client state**: Zustand (simple), Redux Toolkit (large teams, devtools, strict patterns), Jotai (atomic).
- **Local UI state**: `useState`/`useReducer`.
- **Form state**: react-hook-form. Don't put everything in Redux.

#### 52\. Redux Toolkit — key concepts\. 🟢

**Answer:** `configureStore`, `createSlice` (reducers + actions, Immer for "mutating" syntax), `createAsyncThunk`, `useSelector`, `useDispatch`, `createSelector` for memoized derived data, RTK Query for APIs.

#### 53\. Why TanStack Query? What problems does it solve? 🟡

**Answer:** Caching, deduping requests, background refetch, stale-while-revalidate, retries, pagination/infinite queries, optimistic updates, offline persistence. In RN, wire `focusManager` to `AppState` and `onlineManager` to NetInfo.

#### 54\. How do you persist state? 🟡

**Answer:** `redux-persist` / Zustand `persist` middleware with MMKV or AsyncStorage. Version + migrate persisted state; never persist secrets in plain storage.

#### 55\. Optimistic updates — explain with an example\. 🔴

**Answer:** Like button: update UI immediately, send request; on failure, roll back and show a toast. In TanStack Query: `onMutate` (snapshot + update cache) → `onError` (restore) → `onSettled` (invalidate).

#### 56\. How do you handle token refresh with axios? 🟡

**Answer:** Response interceptor catches `401` → if not already refreshing, call refresh endpoint, queue other failed requests, retry them with new token; if refresh fails → logout. Store tokens in Keychain.

---

### 31.11 Performance Optimization

#### 57\. How do you find performance problems? 🟡

**Answer:** React Native DevTools Profiler (re-renders), Perf Monitor (JS/UI FPS), Hermes sampling profiler, Android Studio Profiler / Xcode Instruments (native CPU/memory), Flashlight (Android score), `why-did-you-render`, Sentry performance tracing. **Measure first, then optimize.**

#### 58\. Top techniques to improve performance\. 🟡

**Answer:**

- Avoid unnecessary re-renders (memo, selectors, split state)
- FlashList / tuned FlatList
- Move animations to UI thread (Reanimated / `useNativeDriver`)
- Optimize images & caching
- Lazy-load screens & heavy modules
- Defer non-critical work (`InteractionManager`, `requestIdleCallback`, `startTransition`)
- Remove `console.log` in release
- Enable Hermes, R8, reduce bundle size

#### 59\. How do you improve app startup time \(TTI\)? 🔴

**Answer:** Hermes bytecode, lazy TurboModules, reduce JS bundle & synchronous imports (`inlineRequires` in Metro), defer SDK init (analytics after first frame), avoid heavy work in root component, cache API data (MMKV) for instant render, keep native splash until ready, measure with `performance` marks / Perfetto / Instruments.

#### 60\. App feels janky during navigation\. What do you do? 🟡

**Answer:** Use native-stack, defer heavy rendering until transition ends (`InteractionManager.runAfterInteractions` or `useFocusEffect` + placeholder), avoid big re-renders on focus, reduce initial list items, check for blocking JS work in profiler.

#### 61\. How do you reduce APK/IPA size? 🟡

**Answer:** Publish AAB (Play splits by ABI/density), enable R8 + `shrinkResources`, remove unused libraries & fonts, compress images (WebP), on-demand assets, check bundle with `react-native-bundle-visualizer`, avoid bundling multiple icon sets.

#### 62\. How do you detect and fix memory leaks? 🔴

**Answer:** Watch memory growth with Android Studio Memory Profiler / Xcode Instruments (Leaks, Allocations) and DevTools Memory heap snapshots. Common fixes: cleanup subscriptions, abort fetches on unmount, release large images, limit caches, avoid retaining navigation screens unnecessarily.

---

### 31.12 Native Modules & Platform-Specific Code

#### 63\. When do you need a native module? 🟡

**Answer:** When a platform API isn't available in JS or existing libraries: custom SDKs (payment, biometric vendor), background services, Bluetooth hardware, performance-critical computation, existing native code reuse in brownfield apps.

#### 64\. Steps to create a TurboModule\. 🔴

**Answer:**

1. Write TS spec `NativeX.ts` extending `TurboModule`.
2. Configure `codegenConfig` in `package.json`.
3. Run codegen (Gradle build / pod install).
4. Implement in Kotlin/Java (extends generated spec) and ObjC++/Swift.
5. Register the module/package.
6. Call from JS via `TurboModuleRegistry.getEnforcing`. Alternatives: Expo Modules API (Swift/Kotlin DSL) or Nitro Modules.

#### 65\. How do native modules send events to JS? 🔴

**Answer:** Event emitters — typed `EventEmitter` in TurboModule specs (newer versions) or `RCTEventEmitter`/`DeviceEventEmitter` in older code. JS subscribes and must remove listener on cleanup.

#### 66\. What is a brownfield app? 🔴

**Answer:** An existing native (Swift/Kotlin) app that embeds React Native screens. You add RN as a dependency, create a `ReactNativeFactory`/root view to host RN screens, share navigation & auth between native and RN. Tools like `react-native-brownfield` simplify it.

#### 67\. How do you debug a native crash? 🔴

**Answer:** Read `adb logcat *:E` / Xcode console, reproduce in debug native build, symbolicate with dSYMs (iOS) & mapping files (Android R8), check Crashlytics/Sentry native stack, bisect recent library upgrades.

---

### 31.13 Storage, Networking, Offline & Security

#### 68\. AsyncStorage vs MMKV vs SQLite vs Keychain\. 🟡

**Answer:**

| Storage                                                            | Use for                                                |
| ------------------------------------------------------------------ | ------------------------------------------------------ |
| AsyncStorage                                                       | Simple, small async key-value                          |
| MMKV                                                               | Very fast synchronous key-value (JSI), settings, cache |
| SQLite / op-sqlite / WatermelonDB                                  | Large relational/queryable offline data                |
| Keychain / Keystore (`react-native-keychain`, `expo-secure-store`) | Tokens, passwords, secrets                             |

#### 69\. How do you build an offline\-first app? 🔴

**Answer:** Local DB as source of truth, render from cache immediately, queue mutations (outbox) when offline, sync on reconnect (NetInfo), conflict resolution (last-write-wins / server-wins / merge with timestamps or versions), show sync status to user.

#### 70\. Mobile app security best practices\. 🔴

**Answer:**

- Tokens in Keychain/Keystore, never AsyncStorage
- HTTPS only; **SSL pinning** for sensitive apps
- No secrets/API keys in JS bundle (proxy via backend)
- Obfuscation (R8), jailbreak/root detection where needed (`jail-monkey`, Play Integrity / App Attest)
- Biometric auth (`react-native-biometrics`, `expo-local-authentication`)
- Validate deep link params, sanitize WebView content
- Disable screenshots for sensitive screens (`FLAG_SECURE`)
- Follow OWASP MASVS

#### 71\. How do you handle API errors & retries? 🟡

**Answer:** Central API client with typed errors, timeouts (`AbortController`), exponential backoff retry for network/5xx (not 4xx), user-friendly messages, global handler for 401, logging to Sentry.

#### 72\. WebSockets / real\-time in RN\. 🟡

**Answer:** Native `WebSocket` API or Socket.IO client. Handle reconnection with backoff, heartbeat/ping, pause on background (`AppState`), resubscribe on reconnect, dedupe messages by id.

---

### 31.14 Animations & Gestures

#### 73\. Animated API vs Reanimated\. 🟡

**Answer:** `Animated` is built-in; `useNativeDriver: true` runs transform/opacity animations natively but can't animate layout props. **Reanimated** runs animation logic in **worklets on the UI thread** — smooth even when JS is busy, supports gestures, layout animations, shared element transitions.

#### 74\. What is a worklet and a shared value? 🔴

**Answer:** A worklet is a JS function marked to run on the UI thread runtime. `useSharedValue` holds data readable/writable from both threads; `useAnimatedStyle` maps it to styles without React re-renders.

#### 75\. Gesture Handler — why not PanResponder? 🟡

**Answer:** `react-native-gesture-handler` recognizes gestures natively on the UI thread, supports simultaneous/exclusive gestures and integrates with Reanimated — smoother than the JS-based `PanResponder`.

---

### 31.15 Testing & Debugging

#### 76\. Your testing strategy for a RN app\. 🟡

**Answer:** Testing pyramid: many **unit** tests (Jest: utils, hooks, reducers), **component** tests with RNTL (user behavior, not implementation), few critical **E2E** flows (Detox/Maestro), plus manual QA on real devices. Run in CI on every PR; enforce coverage thresholds on critical modules.

#### 77\. How do you mock native modules in Jest? 🟡

**Answer:** `jest.mock('react-native-xyz', () => ({ fn: jest.fn() }))`, use libraries' provided mocks (e.g. async-storage `jest/async-storage-mock`), setup in `jest.setup.js`, `transformIgnorePatterns` for untranspiled packages.

#### 78\. Detox vs Maestro vs Appium\. 🟡

**Answer:** **Detox**: gray-box, syncs with RN internals → less flaky, JS tests, more setup. **Maestro**: YAML, black-box, very fast to write, good for QA teams. **Appium**: cross-tech, WebDriver, slower, common in QA orgs.

#### 79\. How do you debug a bug that only happens in release? 🔴

**Answer:** Run `--mode release` locally, check logcat/Xcode console, verify env variables & ProGuard rules, check for `__DEV__`-only code paths, use source maps with Sentry to read the stack, test Hermes-specific behavior.

---

### 31.16 Build, Release, CI/CD & OTA

#### 80\. Explain APK vs AAB\. 🟢

**Answer:** APK = installable package. AAB (Android App Bundle) = publishing format; Google Play generates optimized APKs per device (ABI, density, language) → smaller downloads. Play Store requires AAB for new apps.

#### 81\. Explain iOS certificates\, provisioning profiles\, and App IDs\. 🟡

**Answer:** **Certificate** proves who you are (dev / distribution). **App ID** = bundle identifier + capabilities. **Provisioning profile** ties certificate + App ID + (devices for dev/ad-hoc). Managed via Xcode automatic signing, fastlane match, or EAS credentials.

#### 82\. versionCode / build number vs versionName\. 🟢

**Answer:** Build number must increase on every upload (internal). Version name is what users see (semver). Automate bumps in CI.

#### 83\. How do OTA updates work and what are the limits? 🟡

**Answer:** The app downloads a new JS bundle + assets and loads it on next start. Tools: EAS Update, self-hosted options (CodePush service retired 2025). **Can't** change native code; must match the native "runtime version". Follow store guidelines (no changing core app purpose). Use channels, staged rollouts and rollback.

#### 84\. Describe a CI/CD pipeline you've set up\. 🟡

**Answer:** On PR: install → lint → typecheck → unit tests. On merge to `develop`: build preview → distribute to QA (Firebase / TestFlight internal). On tag/release branch: production builds (fastlane/EAS) → upload to stores → staged rollout → upload source maps → notify Slack. Secrets in CI vault, caching for Gradle/Pods/node_modules.

#### 85\. How do you handle a critical production bug? 🟡

**Answer:** Assess impact via crash dashboards → reproduce → hotfix branch from release tag → if JS-only, OTA update to affected version; if native, expedited store release (request expedited review on iOS) → halt staged rollout if still ongoing → postmortem.

---

### 31.17 Expo Questions

#### 86\. Expo Go vs development build vs bare\. 🟢

**Answer:** **Expo Go**: sandbox app with fixed native modules — quick prototyping only. **Development build**: your own debug app with any native libraries (`expo-dev-client`). **Bare / prebuild**: you own the `ios/` and `android/` folders. Modern Expo apps use dev builds + Continuous Native Generation.

#### 87\. What is Continuous Native Generation \(prebuild\) & config plugins? 🟡

**Answer:** Native folders are generated from `app.json`/`app.config.ts` via `npx expo prebuild`, so they don't need to be committed. **Config plugins** modify native files (Info.plist, Gradle, Manifest) during prebuild — this is how libraries add native config.

#### 88\. When would you choose Expo vs bare React Native CLI? 🟡

**Answer:** Expo: faster setup, EAS build/submit/update, great DX, now recommended by the RN team for most apps. Bare CLI: heavy custom native code, brownfield integration, strict in-house build infra. Many teams use Expo with custom native modules — "Expo vs bare" is less of a trade-off today.

---

### 31.18 Scenario / Problem-Solving Questions

| #   | Scenario                                 | Strong answer outline                                                                                                       |
| --- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| 89  | A list of 10,000 items is laggy          | FlashList, memoized row, stable keys, `getItemLayout`, pagination, image caching, avoid heavy row logic                     |
| 90  | App crashes only on some Android devices | Check Crashlytics by device/OS, ABI-specific native libs, low memory, OEM restrictions, reproduce on emulator with same API |
| 91  | Users complain app drains battery        | Check location update frequency, background tasks, polling → push/websocket, wakelocks, animations running off-screen       |
| 92  | Search API is called on every keystroke  | Debounce 300ms, cancel previous requests (`AbortController`), cache results, min char length                                |
| 93  | Form with 30 fields is slow              | react-hook-form (uncontrolled), split into steps, memoize fields, validate on blur                                          |
| 94  | Need to support dark mode                | `useColorScheme`, theme context/tokens, `Appearance` listener, design system colors, test both modes                        |
| 95  | Multi-language with RTL                  | i18next, `I18nManager.forceRTL`, avoid left/right → use start/end, test Arabic/Hebrew layouts                               |
| 96  | App must work in a weak network area     | Offline cache, optimistic UI, retries with backoff, request queue, smaller payloads, show sync status                       |
| 97  | Upgrade from RN 0.7x to latest           | Plan incremental upgrades, library audit, Upgrade Helper, feature branch, full regression, staged rollout                   |
| 98  | Payment fails intermittently             | Idempotency keys, verify on backend via webhooks, handle app kill mid-payment, log every step                               |
| 99  | Screen re-renders 20 times on load       | Profile, batch state updates, derive data with selectors, fix effect dependency loops, split context                        |
| 100 | Two teams editing the same app           | Monorepo / feature modules, shared design system, code owners, contracts, CI checks                                         |

---

### 31.19 Live Coding Challenges (with Solutions)

#### Challenge 1 — `useDebounce` hook 🟢

```
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

#### Challenge 2 — Search list with API, loading, error, pagination 🟡

```
import React, { useCallback, useEffect, useState } from 'react';
import { ActivityIndicator, FlatList, Text, TextInput, View, StyleSheet } from 'react-native';
import { useDebounce } from './useDebounce';

type User = { id: number; firstName: string; email: string };
const PAGE = 20;

export default function UserSearch() {
  const [query, setQuery] = useState('');
  const q = useDebounce(query, 400);
  const [data, setData] = useState<User[]>([]);
  const [skip, setSkip] = useState(0);
  const [hasMore, setHasMore] = useState(true);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const load = useCallback(async (reset: boolean, signal?: AbortSignal) => {
    setLoading(true);
    setError(null);
    try {
      const from = reset ? 0 : skip;
      const res = await fetch(
        `https://dummyjson.com/users/search?q=${encodeURIComponent(q)}&limit=${PAGE}&skip=${from}`,
        { signal },
      );
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      const json = await res.json();
      setData(prev => (reset ? json.users : [...prev, ...json.users]));
      setSkip(from + PAGE);
      setHasMore(from + PAGE < json.total);
    } catch (e: any) {
      if (e.name !== 'AbortError') setError(e.message);
    } finally {
      setLoading(false);
    }
  }, [q, skip]);

  useEffect(() => {
    const controller = new AbortController();
    load(true, controller.signal);
    return () => controller.abort();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [q]);

  const renderItem = useCallback(({ item }: { item: User }) => (
    <View style={styles.row}>
      <Text style={styles.name}>{item.firstName}</Text>
      <Text>{item.email}</Text>
    </View>
  ), []);

  return (
    <View style={styles.container}>
      <TextInput
        placeholder="Search users"
        value={query}
        onChangeText={setQuery}
        style={styles.input}
        autoCorrect={false}
      />
      {error && <Text style={styles.error}>Error: {error}</Text>}
      <FlatList
        data={data}
        keyExtractor={item => String(item.id)}
        renderItem={renderItem}
        onEndReached={() => !loading && hasMore && load(false)}
        onEndReachedThreshold={0.5}
        ListEmptyComponent={!loading ? <Text>No results</Text> : null}
        ListFooterComponent={loading ? <ActivityIndicator /> : null}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16 },
  input: { borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 12, marginBottom: 12 },
  row: { paddingVertical: 12, borderBottomWidth: StyleSheet.hairlineWidth },
  name: { fontWeight: '600' },
  error: { color: 'red', marginBottom: 8 },
});
```

**What interviewers check:** debounce, abort old requests, loading/error/empty states, no duplicate page loads, memoized `renderItem`, stable keys, TypeScript types.

#### Challenge 3 — Polyfill `Promise.all` 🟡

```
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let done = 0;
    if (promises.length === 0) return resolve([]);
    promises.forEach((p, i) => {
      Promise.resolve(p).then(value => {
        results[i] = value;
        if (++done === promises.length) resolve(results);
      }, reject);
    });
  });
}
```

#### Challenge 4 — Throttle 🟢

```
function throttle(fn, wait) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn(...args);
    }
  };
}
```

#### Challenge 5 — Countdown timer component (tests cleanup & stale closures) 🟢

```
function Countdown({ from = 10 }: { from?: number }) {
  const [sec, setSec] = useState(from);
  useEffect(() => {
    if (sec <= 0) return;
    const id = setInterval(() => setSec(s => s - 1), 1000);
    return () => clearInterval(id);
  }, [sec <= 0]);
  return <Text>{sec > 0 ? sec : 'Done!'}</Text>;
}
```

#### More machine-coding tasks to practice

- [ ] Todo app with add/edit/delete/filter + persistence (MMKV)
- [ ] Infinite feed with pull-to-refresh and image caching
- [ ] Login form with validation (react-hook-form + zod) and auth navigation
- [ ] Product list → detail → cart with Redux Toolkit / Zustand
- [ ] Image carousel with pagination dots
- [ ] Animated bottom sheet / swipe-to-delete row (Reanimated + Gesture Handler)
- [ ] OTP input with auto-focus next box
- [ ] Star rating component (accessible)
- [ ] Chat screen UI (inverted FlatList)
- [ ] Offline banner using NetInfo

#### DSA topics commonly asked (2–6 yrs)

Arrays & strings, hash maps, two pointers, sliding window, stacks (valid parentheses), binary search, recursion, flattening nested arrays/objects, grouping data, LRU cache, basic trees (DFS/BFS). Practice \~40–60 easy/medium problems.

---

### 31.20 Mobile System Design (Senior / Lead)

#### Framework to answer any design question (45 min)

| Step                         | Time   | What to cover                                                                            |
| ---------------------------- | ------ | ---------------------------------------------------------------------------------------- |
| 1\. Requirements             | 5 min  | Functional (features), non-functional (offline, scale, latency, platforms), out of scope |
| 2\. High\-level architecture | 10 min | Layers: UI → state → domain/services → data (API, cache, DB)                             |
| 3\. Data & API               | 8 min  | Models, endpoints/GraphQL, pagination (cursor), real-time (WS/push)                      |
| 4\. Deep dives               | 12 min | Caching, offline sync, performance, images, security                                     |
| 5\. Cross\-cutting           | 5 min  | Analytics, logging, crash reporting, feature flags, A/B, accessibility, i18n             |
| 6\. Trade\-offs & scaling    | 5 min  | Alternatives you considered and why                                                      |

```
┌──────────────── UI Layer ────────────────┐
│ Screens · Components · Navigation        │
├──────────────── State Layer ─────────────┤
│ Server state (TanStack Query)            │
│ Client state (Zustand/Redux)             │
├──────────────── Domain / Services ───────┤
│ Auth · Sync engine · Analytics · Flags   │
├──────────────── Data Layer ──────────────┤
│ API client (REST/GraphQL/WS) · Local DB  │
│ Secure storage · File cache              │
└──────────────────────────────────────────┘
```

#### Practice design questions

1. **Design a chat app (WhatsApp-like)** — WebSocket + push fallback, local DB (messages by conversation), outbox for unsent messages, message status (sent/delivered/read), pagination of history, media upload with progress & retry, encryption, inverted list performance.
2. **Design an Instagram-like feed** — cursor pagination, prefetch next page, image/video caching & preloading, optimistic likes, FlashList, pull-to-refresh, offline cache of last feed.
3. **Design an e-commerce app** — catalog caching, search with debounce, cart sync (local + server), payment flow with idempotency, deep links for products, A/B testing, analytics funnel.
4. **Design a food delivery tracking screen** — real-time location via WS, map rendering, battery-aware updates, background state handling, push notifications for status.
5. **Design an offline-first field-survey app** — SQLite/WatermelonDB, sync engine, conflict resolution, attachments queue, background sync.
6. **Design a video streaming app** — adaptive bitrate (HLS), download for offline, DRM, player state, PiP.
7. **Design a white-label app for 20 clients** — single codebase, theming via config, build flavors/schemes, per-client assets, CI matrix builds, feature flags.
8. **Design a super-app / mini-app platform** — modular architecture, Module Federation / Re.Pack, independent deployments, shared design system.

---

### 31.21 Leadership & Architecture Questions (5–6 yrs)

#### 101\. How do you structure a large RN codebase?

**Answer:** Feature-based folders (`features/auth`, `features/cart`), shared `ui/` design system, `services/` (api, storage, analytics), `navigation/`, absolute imports, strict TS, ESLint boundaries. For multiple apps: monorepo (Nx / Turborepo / Yarn workspaces) with shared packages.

#### 102\. How do you make technical decisions \(e\.g\.\, choosing a library\)?

**Answer:** Criteria: maintenance activity, New Architecture support, bundle/perf impact, community, license, team familiarity, exit cost. Write a short RFC/ADR, prototype, get team input, document decision.

#### 103\. How do you handle tech debt?

**Answer:** Make it visible (debt backlog with impact), tie it to business value (crash rate, velocity), reserve \~15–20% sprint capacity, fix opportunistically ("boy scout rule"), plan big migrations incrementally behind flags.

#### 104\. How do you mentor juniors & run code reviews?

**Answer:** Pair programming, clear PR guidelines & checklists, review for correctness → readability → performance, explain "why", encourage small PRs, run internal knowledge sessions, give ownership of small features with support.

#### 105\. How do you ensure app quality at scale?

**Answer:** CI quality gates (lint, types, tests), E2E on critical flows, release checklists, staged rollouts, crash-free-users target (e.g., >99.8%), performance budgets (startup time, bundle size), monitoring dashboards & alerts.

#### 106\. React Native vs Flutter vs Native — how do you advise a business?

**Answer:** RN: share code with web/React teams, large JS ecosystem, native UI, strong for most product apps. Flutter: own rendering engine, consistent UI, Dart. Native: best for heavy platform-specific features, games/AR, or very large teams per platform. Decide by team skills, time-to-market, performance needs, long-term hiring.

#### 107\. How do you estimate a feature?

**Answer:** Break into tasks (UI, state, API, native, tests, QA, release), estimate each, add buffer for unknowns/native risk, identify dependencies (backend, design), give ranges not single numbers, re-estimate after spikes.

---

### 31.22 Behavioral Questions (STAR Method)

**STAR** = **S**ituation → **T**ask → **A**ction → **R**esult (with numbers).
**Example answer — "Tell me about a challenging performance problem."**

> **S:** Our e-commerce app's product list dropped to \~25 FPS on low-end Android devices, and reviews mentioned lag.
> **T:** I was asked to bring it to a smooth experience before the festive sale.
> **A:** I profiled with React Native DevTools and found each row re-rendered on every cart update. I moved cart state to a Zustand selector, memoized rows, migrated to FlashList, and switched to cached, resized images from the CDN.
> **R:** Scrolling went to a consistent \~58 FPS, memory dropped 30%, and checkout conversion improved 6% during the sale.

**Prepare 8 stories that cover these questions:**

1. Tell me about yourself.
2. Your most challenging project / bug.
3. A time you disagreed with a teammate or manager.
4. A time you failed or made a mistake in production.
5. A time you delivered under a tight deadline.
6. A time you improved a process (CI/CD, code review, testing).
7. A time you mentored someone / led without authority.
8. A time you handled unclear requirements.
9. Why are you leaving your current company?
10. Why do you want to join us?
11. Where do you see yourself in 3–5 years?
12. How do you keep yourself updated with React Native?

> 💡 Keep each story to \~2 minutes. Always end with a **measurable result** and **what you learned**.

---

### 31.23 HR Round & Salary Negotiation

| Question                    | Tip                                                                                                                   |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Current CTC / expected CTC? | Research market range (levels, peers, job portals). Give a **range** with the bottom slightly above your real target. |
| Why the hike?               | Mention added skills, scope (lead, native, CI/CD), market benchmark.                                                  |
| Notice period?              | Be honest; mention if buyout or early release is possible.                                                            |
| Other offers?               | Mention them truthfully if you have them — it strengthens negotiation.                                                |
| Strengths & weaknesses?     | Weakness: real but improving ("I used to over-engineer; now I write RFCs and timebox").                               |

**Negotiation tips:**

- Let them make the first number when possible.
- Negotiate the **total package**: fixed, variable, joining bonus, ESOPs, remote/WFH, learning budget, devices, title.
- Get the final offer **in writing** before resigning.
- Be polite and enthusiastic — negotiation is normal.

---

### 31.24 Questions YOU Should Ask the Interviewer

1. What does the mobile team look like (size, iOS/Android/RN split)?
2. Is the app on the New Architecture? Expo or bare?
3. How do you release — frequency, CI/CD, OTA, staged rollouts?
4. What's your testing strategy and current crash-free rate?
5. What are the biggest technical challenges in the next 6 months?
6. How is success measured for this role in the first 90 days?
7. How do code reviews and technical decisions work?
8. What are growth paths (senior → lead / architect)?

---

### 31.25 Resume & Portfolio Tips

- **One page (2–4 yrs), max two pages (5–6 yrs).**
- Start bullets with action verbs + **metrics**:
  - ❌ "Worked on performance."
  - ✅ "Reduced cold start time by 42% (3.1s → 1.8s) by lazy-loading SDKs and enabling Hermes bytecode."
- Mention scale: downloads, MAU, ratings, crash-free %.
- Skills section: React Native (New Architecture), TypeScript, Redux Toolkit/Zustand, TanStack Query, Reanimated, Jest/RNTL/Detox, Fastlane/EAS, GitHub Actions, Firebase, Kotlin/Swift basics.
- Link Play Store / App Store apps, GitHub, a technical blog.
- Portfolio project ideas: open-source library, a published app, a polished demo with tests + CI + README (like this one!).
- Keep LinkedIn consistent with your resume.

---

### 31.26 Common Mistakes to Avoid

- ❌ Answering "what" without "why" and trade-offs.
- ❌ Saying "I don't know" and stopping — instead reason out loud: _"I haven't used X, but I'd approach it like…"_
- ❌ Writing code silently in live coding — **talk through your plan first**.
- ❌ Ignoring loading, error, and empty states in machine coding.
- ❌ Talking only about "we" — interviewers want **your** contribution.
- ❌ Criticizing your current employer.
- ❌ Not knowing details of projects listed on your resume.
- ❌ Claiming outdated facts (e.g., "RN uses the bridge", "use CodePush", "debug with Flipper").

---

### 31.27 Final Day-Before Checklist

- [ ] Re-read job description; map your experience to each requirement
- [ ] Revise your 60-second intro & 8 STAR stories
- [ ] Revise: event loop, hooks, re-renders, FlatList, New Architecture, Hermes
- [ ] Practice one machine-coding task under 60 minutes
- [ ] Practice one system design out loud
- [ ] Know your resume projects deeply (architecture, your role, metrics)
- [ ] Prepare 3–5 questions for the interviewer
- [ ] Laptop charged, IDE + RN environment working, stable internet, quiet room
- [ ] Sleep well 😴 — good luck! 🍀

---

## 32\. Useful Links

| Resource             | URL                                                       |
| -------------------- | --------------------------------------------------------- |
| Official docs        | https://reactnative.dev/docs/getting-started              |
| Environment setup    | https://reactnative.dev/docs/set-up-your-environment      |
| Release schedule     | https://reactnative.dev/releases/overview                 |
| Upgrade Helper       | https://react-native-community.github.io/upgrade-helper/  |
| Library directory    | https://reactnative.directory                             |
| CLI repo             | https://github.com/react-native-community/cli             |
| Expo docs            | https://docs.expo.dev                                     |
| EAS docs             | https://docs.expo.dev/eas/                                |
| React Navigation     | https://reactnavigation.org                               |
| Testing Library      | https://callstack.github.io/react-native-testing-library/ |
| Detox                | https://wix.github.io/Detox/                              |
| Maestro              | https://maestro.mobile.dev                                |
| Fastlane             | https://docs.fastlane.tools                               |
| Signed APK guide     | https://reactnative.dev/docs/signed-apk-android           |
| iOS publishing guide | https://reactnative.dev/docs/publishing-to-app-store      |

---

### ⭐ If this guide helped you, star the repo and share it!

Contributions welcome — open a PR to add missing commands or fix outdated ones.
**MIT License** · Made for the React Native community
