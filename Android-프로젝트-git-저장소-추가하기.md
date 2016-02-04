# 개발환경 정리

## 개발환경
* Android Studio와 Git을 사용
* Android Studio 설치 사이트 :http://developer.android.com/intl/ko/sdk/index.html
* Git 사용법 사이트 :http://learnbranch.urigit.com/

## 환경설정
* Android Project empty project를 생성한 후, 터미널에서 다음 명령을 수행해준다.
```
git init
git remote add origin https://github.com/teamBull/HETT.git
git add --all
git commit -m “initial commit"
git push -u origin master
```
* .gitignore for android studio(프로젝트 생성시 .gitignore for android가 있지만 for android studio와는 내용이 다름.)
```
# Built application files
/*/build/

# Crashlytics configuations
com_crashlytics_export_strings.xml

# Local configuration file (sdk path, etc)
local.properties

# Gradle generated files
.gradle/

# Signing files
.signing/

# User-specific configurations
.idea/libraries/
.idea/workspace.xml
.idea/tasks.xml
.idea/.name
.idea/compiler.xml
.idea/copyright/profiles_settings.xml
.idea/encodings.xml
.idea/misc.xml
.idea/modules.xml
.idea/scopes/scope_settings.xml
.idea/vcs.xml
*.iml

# OS-specific files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes
ehthumbs.db
Thumbs.db
```

## 개발관리
* 기본은 각자의 branch에서 작업하고, 필요할 때 master와 merge한다.