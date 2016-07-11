## Config gradle and sdk.

Clone git dhis sdk repository on workspace root folder(../malariapp).

git clone https://github.com/dhis2/dhis2-android-sdk.git

Remove DBflow folders and SDk from malariapp

------

In malariapp/build.gradle:

Add this line to include dbflow librarie

		maven {url "https://jitpack.io"} 
bellow this line:

        maven { url "https://raw.github.com/Raizlabs/maven-releases/master/releases"}
Add the sdk config extesions inside of ext: 

    configuration = [
            package          : "org.hisp.dhis.android.skeleton",
            buildToolsVersion: "23.0.2",
            minSdkVersion    : 15,
            compileSdkVersion: 23,
            targetSdkVersion : 23,
            versionCode      : 21,
            versionName      : "0.5.0.2"
    ]
    libraries = [
            // dhis libs
            dhisCommonsVersion : "1.1",

            // android libs
            supportVersion          : "23.4.0",
            rxAndroidVersion        : "1.1.0",
            dbFlowVersion           : "3.0.1",
            progressBarVersion      : "1.2.0",
            smoothProgressBarVersion: "1.1.0",
            crashlyticsVersion      : "2.5.5",
            stethoVersion           : "1.3.1",
            multidex                : "1.0.1",

            // java libs
            timberVersion           : "4.1.0",
            okhttpVersion           : "3.2.0",
            retrofitVersion         : "2.0.0",
            jacksonVersion          : "2.7.4",
            jodaTimeVersion         : "2.9.2",
            jexlVersion             : "2.1.1",
            commonsLang3Version     : "3.3.2",
            commonsMath3Version     : "3.6",
            dagger                  : "2.2",

            // testing libs
            jUnitVersion            : "4.12",
            mockitoVersion          : "1.10.19",
            powerMockVersion        : "1.6.3",
    ]

And set the buildToolsVersion supportVersion compileSdkVersion and targetSdkVersion with the sdk versions.

---------

Replace the settings.gradle content with:

include ':app', ':core', ':core-android', ':core-rules', ':models', ':ui', ':ui-bindings', ':utils'

project(':core').projectDir = new File(settingsDir, '../dhis2-android-sdk/core')

project(':core-android').projectDir = new File(settingsDir, '../dhis2-android-sdk/core-android')

project(':core-rules').projectDir = new File(settingsDir, '../dhis2-android-sdk/core-rules')

project(':models').projectDir = new File(settingsDir, '../dhis2-android-sdk/models')

project(':ui').projectDir = new File(settingsDir, '../dhis2-android-sdk/ui')

project(':ui-bindings').projectDir = new File(settingsDir, '../dhis2-android-sdk/ui-bindings')

project(':utils').projectDir = new File(settingsDir, '../dhis2-android-sdk/utils')

--------

malariapp/app/build.gradle remove:

    compile project(':sdk:app')

    apt project(':DBFlowORM:DBFlow-Compiler')

    compile project(':DBFlowORM:DBFlow-Core')

    compile project(':DBFlowORM:DBFlow')

and add:

    compile project(":core-rules")

    compile project(":ui-bindings")
