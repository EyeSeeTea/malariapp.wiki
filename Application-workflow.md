 [Short summary of the QApp components](Application-workflow#Short-summary-of-the-QApp-components)

 [Activities.](Application-workflow#Activities)

 [User workflow.](Application-workflow#User-workflow)

 [Background services.](Application-workflow#Background-services)

***

 [Short summary of the QApp components](Application-workflow#Short-summary-of-the-QApp-components)

Activities:

| Activity | Description  |
|---|---|
| EyeSeeTeaApplication  | Is the first activity to be launched. Init the Fabric Crashlytics, the AppSettingsBuilder, the PreferenceState, the LocationMemory, the FlowManager, and create the DB indexes. After go to dashboardActivity or loginActivity. This class extends from Dhis2Application class |
| BaseActivity  | Contains the application menu, logout, wipedata, preparelocationlistener... |
| DashboardActivity |This class create the dashboard of the application from a settings.json..  Extends Baseactivity. |
| LoginActivity  |If the user is logged-in the LoginAcitivity open a MainActivity intent. Else it waits for the user logging and open progressActivity... |
| ProgressActivity | The progressActivity show a progessbar and control the metadata pull and the events push. |
| SettingsActivity | This activity is used to change the ApplicationSettings  |

Fragments:

| Fragment | Description  |
|---|---|
| IModuleFragment | Its not a real fragemnt, its the Module Interface.  |
| CreateSurveyFragment| This fragment is used to select the orgunit program and tabgroup and create a new survey. |
| DashboardSentFragment| This fragment is called "Improve" and show all the sent surveys and filters. |
| DashboardUnsentFragment| This fragment is called "Assess" and shows all the unsent surveys. |
| FeedbackFragment|  This fragment is used to show the sent fragments. |
| MonitorFragment|  This fragment is used to load  a webview with chart and stats of the sent surveys. |
| PlannedFragment| This fragment is used to show the planned surveys.  |
| SurveyFragment| This fragment is used to select and save the surveys values.  |


Database:

| File/Folder| Description  |
|---|---|
| iomodules.dhis,exporter| Contains the files to convert from QApp to SDK using the Visitor Pattern. |
| iomodules.dhis.importer| Contains the files to convert from SDK to QApp using the Visitor Pattern. |
| migrations| Contains all the DB Upgrade from the first version.  |
| model| Contain all the QApp POJOS.  |
| AppDatabase | Contains the last datatabase  version and name. |
| utils| Contains the QApp utils.  |
| utils/PopulateDB.java| Populates the Database from the csv.   |
| utils/ReadWriteDB.java| Read and write values in the DB.  |
| utils/Session.java | An application scoped object that stoes transversal information: User, Survey, location, ServiceValues, tabsCache, phoneMetadata. |
| utils/LocationMemory.java| Used to get and save in sharedPreferences the coordinates for a given survey.  |
| utils/PreferenceState.java | Contains some general variables like the maxEvents, if the location is required, the scale, if the planningtab is hide... And contains an android context. |
| utils/SurveyAnsweredRatio.java | VO That holds the completion radio of answered/expected questions and compulsory questions ratio if exists. |
| utils/SurveyAnsweredRatioCache.java | Cache used for calculating the ratio of completion just once. |
| utils.monitor | Contains some utils to create and build the monitor tables and charts. |
| utils.planning | Contains some utils to build plannedtab headers, items, surveys... |
| utils.metadata | Contains the PhoneMetaData class, used to get the IMEI, phone number, and phone serial. |
| utils.feedback | Contains some utils to builder the feedback and calculate its compositeScores. |

Layout:

| Folder  | Description |
|---|---|
| adapters  |  Contains all the application adapters (dashboard, filters, general, and survey adapters) |
| dashboard  |  Contains the dashboard builder, confing, controllers and deserializers. |
| listeners  |  Contains listeners like (SurveyLocationListener, SwipeDimissListViewTouchListener and SwipeDimissTouchListener). |
| score  |  Contains ScoreRegister class and some utils to calculate the scores. |
| utils  |  Contains layout utils. |

Recivers:

| Java Class| Description |
|---|---|
| AlarmPushReceiver | Create a background alarm and try send the completed surveys  each time period . |

Utils:

| Java Class| Description |
|---|---|
| AUtils | Aplication utils. |
| Constants| Aplication constants. |
| ExceptionHandler | Aplication exceptions. |

Other components in main/

| Folder| Description |
|---|---|
| network|  Contains a networkutils, pullclient and push client to push and pull using the dhis REST api.  |
| services |  The pushService and SurveyService.  |
| views | Overwrite of some views to add new funcionality or changes its functionality.  |

The res folder contains all the usual android assets, resources, drawables, layouts...


***

 [Activities.](Application-workflow#Activities)
![Activities Workflow](https://cloud.githubusercontent.com/assets/5302538/15236285/211451d8-18c3-11e6-80a1-62fc06d7b379.png)

[image](https://cloud.githubusercontent.com/assets/5302538/15236285/211451d8-18c3-11e6-80a1-62fc06d7b379.png)

***

### [User workflow.](Application-workflow#User-workflow)

[[eds user workflow]]

[[hnqis user workflow]]

***


### [Background services.](Application-workflow#Background-services)