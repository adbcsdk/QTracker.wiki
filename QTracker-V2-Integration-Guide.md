# QTracker 2.0 변경사항
 - 어뷰징에 대한 방어기능이 강화되었습니다.
 - open 이벤트가 자동으로 등록되도록 변경되었습니다.
 - 사용하는 외부 라이브러리가 변경되었습니다.
 - init 함수에서 SDK 연동 여부를 점검하는 listener 가 추가되었습니다. ( optional )


# build.gradle 설정

build.gradle 파일에 아래의 내용을 추가합니다.

(Project script)
<pre><code>allprojects {
    repositories {
        ...
        maven {
            url "http://repo.adbc.io:8081/repository/QTracker/"
            // https 보안관련 에러가 발생하면 아래의 코드를 추가해주세요
            // allowInsecureProtocol true
        }
    }
}</code></pre>

(Module script)
<pre><code>dependencies {
    ...
    implementation 'org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.2.50'
    implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:1.6.1"
    implementation 'com.google.android.gms:play-services-ads-identifier:17.0.0'
    implementation 'com.android.installreferrer:installreferrer:2.2'

    implementation 'com.adbc.tracker:qtracker:2.0@aar'
}</code></pre>

# Proguard 설정

<pre>-dontwarn com.adbc.tracker.** 
-keep class com.adbc.tracker.** { *; }</pre>

# AndroidManifest.xml 설정
<pre><code>&lt;application&gt;
    ...
    &lt;meta-data
    android:name="ADBCTrackerAppKey"
    android:value="발급받은 코드" /&gt;
    ...
&lt;/application&gt;</code></pre>

# Tracker 사용법

### Tracker 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>@ Params
- Context context
- ADBCTracker.InitListener listener (SDK 연동여부 검사 결과 수신 listener)
  onResult(boolean result, String msg) 연동여부, 연동오류 시 메시지</pre>

<pre>ADBCTracker.init(context);</pre>

<pre>//optional
ADBCTracker.init(context, listener);</pre>

### 구매 이벤트

구매 완료 시점에 아래의 코드를 호출하여 이벤트를 기록합니다.

<pre>@ Params
- Context context
- int amount (수량)
- int price (금액)
- String productId (상품코드)</pre>

<pre>ADBCTracker.sendPurchase(context, 1, 1000, "item001");</pre>

### 커스텀 이벤트

트래킹 하고자 하는 시점에 아래의 코드를 호출하여 이벤트를 기록합니다.

<pre>@ Params
- Context context
- String eventName (임의의 이벤트명)</pre>
<pre>ADBCTracker.sendEvent(context, "event");</pre>