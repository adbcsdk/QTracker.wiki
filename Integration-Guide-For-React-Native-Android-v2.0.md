# 공통

앱키 발급 및 기본 사용방법은
[공통 가이드](https://github.com/adbcsdk/QTracker/wiki/QTracker-V2-Integration-Guide-%5BBeta%5D)
를 참고해주세요.

# 프로젝트에 Package,Module 파일 추가

[QTrackerForReactNative.zip](https://qtracker.co.kr/libs/QTrackerForReactNative_v2.0.zip)

1. 아래의 경로에 QTrackerModule.java, QTrackerPackage.java 파일을 복사합니다.


`android/app/src/main/java/com/adbc/qtracker`

2. MainApplication.java 파일을 열어 qtracker 패키지를 import 하고, getPackages 메서드에
QTrackerPackage 클래스를 추가해줍니다.
<pre><code>import com.adbc.qtracker.QTrackerPackage;
...
@Override
protected List<ReactPackage> getPackages() {
...
packages.add(new QTrackerPackage());
...

}</code></pre>

3. QTrackerUtil.js 파일을 프로젝트로 복사한 후 사용하고자 하는 화면에 import 합니다.
<pre><code>import QTracker from './QTrackerUtil';</code></pre>

4. import 한 QTracker 통해 필요한 기능을 요청합니다.
<pre><code>QTracker.init();
QTracker.sendEvent("evt");</code></pre>