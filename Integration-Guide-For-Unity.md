# Tracker 사용법

### SDK import

[QTrackerUnityPluginForAos.zip](https://qtracker.co.kr/libs/QTrackerUnityPluginForAos_v1.0.zip)

<pre>Assets -> Import Package -> Custom Package 를 통해 QTrackerUnityPluginForAos.unitypackage 를 import 합니다.

※ Plugins/Android 폴더에 추가된 aar 파일 중 최신버전을 사용중이시면 해당 버전으로 교체해주세요.
</pre>

# Proguard 설정

<pre>-dontwarn com.adbc.tracker.** 
-keep class com.adbc.tracker.** { *; }</pre>

# AndroidManifest.xml 설정

안드로이드 12버전 이상에서 ADID 수집을 위하여 아래의 퍼미션을 추가해주세요 (필수)
<pre><code>&lt;uses-permission android:name="com.google.android.gms.permission.AD_ID"/&gt;</code></pre>

application tag 내에 아래의 meta-data tag를 추가해주세요
<pre><code>&lt;meta-data
    android:name="ADBCTrackerAppKey"
    android:value="발급받은 코드" /&gt;</code></pre>

# Tracker 사용법

### Tracker 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>QTrackerUnityForAOS.getInstance().init();</pre>

### 앱 실행 및 리텐션

앱 실행 시 아래의 코드를 1회 호출하여 앱의 실행 및 리텐션을 트래킹합니다.

<pre>QTrackerUnityForAOS.getInstance().sendOpen();</pre>

### 커스텀 이벤트

트래킹 하고자 하는 시점에 아래의 코드를 호출하여 이벤트를 기록합니다.

<pre>QTrackerUnityForAOS.getInstance().sendEvent("임의의 이벤트명");</pre>