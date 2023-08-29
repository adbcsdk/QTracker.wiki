# Tracker 연동

### Custom Manifest, Gradle, Proguard 파일 추가
File > Player Settings > Publishing Settings 에서 아래의 항목을 체크하여 파일을 추가합니다.<br>
( 이미 추가된 경우 생략 )
 - Custom Main Manifest
 - Custom Main Gradle Template
 - Custom Gradle Settings Template
 - Custom Proguard File

### SDK import
아래의 기본 가이드를 따라 AppKey 발급 및 build.gradle, AndroidManifest, Proguard 파일에 내용을 추가합니다.<br>
[Integration Guide For Android Native V2](https://github.com/adbcsdk/QTracker/wiki/QTracker-V2-Integration-Guide-%5BBeta%5D)

### Plugin 및 Sample
QTracker Custom Plugin 및 사용법에 대한 sample 은 아래 링크에서 다운로드 받아 확인해주세요.<br>
[QTracker_v2.0_For_Unity.zip](https://qtracker.co.kr/libs/QTracker_v2.0_For_Unity.zip)

### Trouble Shooting
1. build 시 useAndroidX 관련 오류가 발생하는 경우 Publishing Settings 에서 Custom Gradle Properties 를 추가하여 아래 항목을 추가합니다.<br>
 android.enableJetifier=true<br>
 android.useAndroidX=true<br>