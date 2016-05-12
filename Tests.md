[How run them](Tests#How-run-them)

[How run the Instrumented](Tests#how-run-the-instrumented-test-in-android-studio)

[How run the Unit Test](Tests#how-run-the-unit-test-in-android-studio)

[Test Structure](Tests#test-structure)

[Unit Test](Tests#unit-test)

[Instrumented Test](Tests#instrumented-test)


## [How run them](Tests#How-run-them)

### [How run the Instrumented test in Android Studio](Tests#how-run-the-instrumented-test-in-android-studio)

Click on the left project files tab.

Select the Android tab.

Search the folder androidTest(malariapp/app/java/org.eyeseetea.malariacare/androidTest) and click right mouse button.

Click on "Create 'Test in org.eyesee...'...

Verify the Specific instrumentation runner is 'android.support.test.runner.AndroidJUnitRunner', and select the "all in  Module" Test option.

Press Ok.

The Test in 'org.eyeseetea.malariacare' was created as module like the app module, and is selected in the android studio to be run, you can press the play button.

### [How run the Unit test in Android Studio](Tests#how-run-the-unit-test-in-android-studio)

Select the Project tab.

Search the folder: (malariapp/app/java/org.eyeseetea.malariacare/test/Java), and click right mouse button.

Click on Run 'Tests in 'java'' with Coverage.

Or only Click on Run if the test use Mockito to simulate the android context.

Note: Some test like the Composite Scores test are using Mockito to simulate the android log.d or the android context.

### [Test Structure](Tests#test-structure)

QApp are using the Espresso Framework for the Instrumentation test.

[Official site](https://google.github.io/android-testing-support-library/docs/espresso/index.html).

The Instrumented test needs include:

Annotation class: 

`@RunWith(AndroidJUnit4.class)`

Activity rule:

`    @Rule`
    `public ActivityTestRule<LoginActivity> mActivityRule = new ActivityTestRule<>(`
            `LoginActivity.class);`

Before method to force the first activity:

`    @Before`
    `public void setup(){`
        `//force init go to logging activity.`
        `SDKTestUtils.goToLogin();`
        `//set the test limit( and throw exception if the time is exceded)`
        `SDKTestUtils.setTestTimeoutSeconds(SDKTestUtils.DEFAULT_TEST_TIME_LIMIT);`
    `}`

AfterClass method to close the app:

    `@AfterClass`
    `public static void exitApp() throws Exception {`
        `SDKTestUtils.exitApp();`
    `}`

And the test method:
`    @Test`
    `public void myTest(){`
    `}`

Espresso doesn't closes the app for each test, and we need exit from the app for each test.

For that reason, we only have only test method by each instrumental test.

### [Unit Test](Tests#unit-test)

QApp Unit tests:

AppSettings dashboard layout config:

File: app/test/java/org.eyeseetea.malariacare/layout.dashboard.config/AppSettingsTest.java

Min Max input filter:

File: app/test/java/org.eyeseetea.malariacare/views.filters.test/MinMaxInputFilterTest.java

Composite Scores:

File: app/test/java/org.eyeseetea.malariacare/scores/TestCompositeScores.java

[More information](http://developer.android.com/intl/es/training/testing/unit-testing/local-unit-tests.html)

### [Instrumented Test](Tests#instrumented-test)

QApp instrumented tests:

### Assess Actions tests:
Test survey completed and go to improve tab:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\AssessAction\AssessCompleteGoToImprove.java

Test survey Complete and go to feedback:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\AssessAction\AssessCompleteGoToFeedback.java

Test survey with compulsory questions incompleted workflow:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\AssessAction\AssessCompulsoryIncompleteTest.java

Test survey with compulsory questions completed workflow:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\AssessAction\AssessCompulsoryTest.java

Test survey delete:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\AssessAction\AssessDeleteTest.java


### Login tests:
Test simple login test:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\login\LoginTest.java


### Logout tests:
Test simple logout test:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\logout\WipeDtaOnLogout.java


### Pull tests:

Test pull cancelled:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\pull\PullCancelTest.java

Test pull check max events:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\pull\PullCheckMaxEventsTest.java

Test error on pull:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\pull\PullErrorTest.java

Test right pull:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\pull\PullOKTest.java

Test translation from SDK to APP database after pull:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\pull\PullTranslationSDKToAppDBTest.java


### Push tests:

Test push with conflict:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\push\PushConflictTest.java

Test push with error:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\push\PushErrorTest.java

Test right push:
File:malariapp\app\src\androidTest\java\org\eyeseetea\malariacare\test\push\PushOKTest.java


[More information](https://developer.android.com/intl/es/training/testing/unit-testing/instrumented-unit-tests.html)