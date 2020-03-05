# Tracker 사용법

### SDK import
<pre>Assets -> Import Package -> Custom Package 를 통해 QTrackerUnityPluginForAos.unitypackage 를 import 합니다.

※ Plugins/Android 폴더에 추가된 aar 파일 중 최신버전을 사용중이시면 해당 버전으로 교체해주세요.
</pre>

# AndroidManifest.xml 설정

<pre><code>&lt;manifest&gt;
...
    &lt;uses-permission android:name="android.permission.INTERNET" /&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /&gt;
...
&lt;manifest/&gt;
</code>

<code>&lt;application&gt;
...
    &lt;meta-data android:name="ADBCTrackerAppKey" android:value="발급받은 코드" /&gt;</code>
...
&lt;/application&gt;
</pre>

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