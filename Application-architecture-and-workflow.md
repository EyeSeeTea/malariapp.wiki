 [Short summary of the QApp components](Application-architecture-and-workflow#short-summary-of-the-qapp-components)

 [Activities Diagram.](Application-architecture-and-workflow#diagram)

 [User workflow.](Application-architecture-and-workflow#user-workflow)

 [Background services.](Application-architecture-and-workflow#background-services)

***

### [Short summary of the QApp components](Application-architecture-and-workflow#short-summary-of-the-qapp-components)

Activities:

| Activity | Description  |
|---|---|
| EyeSeeTeaApplication  | Is the first activity to be launched. It starts the Fabric Crashlytics, the AppSettingsBuilder, the PreferenceState, the LocationMemory, the FlowManager, and create the DB indexes. After go to dashboardActivity or loginActivity. This class extends from Dhis2Application class |
| BaseActivity  | It contains the application menu, logout, wipedata, preparelocationlistener... |
| DashboardActivity |This class create the dashboard of the application from a settings.json..  Extends Baseactivity. |
| LoginActivity  |This class is used to check if the user is logged-in before open the DashboardActivity.
And if the user is not logged, It need sing-in and pull the metadata.|
| ProgressActivity | The progressActivity is a progessbar of a pull/push actions. |
| SettingsActivity | This activity is used to change the Application Settings  |

Fragments:

| Fragment | Description  |
|---|---|
| IModuleFragment | Its not a real fragment, its the Module Interface.  |
| CreateSurveyFragment| This fragment is used to select the orgunit program and tabgroup and create a new survey. |
| DashboardSentFragment| This fragment is called "Improve" in QApp hnqis, and show all the sent surveys and filters. |
| DashboardUnsentFragment| This fragment is called "Assess" in QApp hnqis, and shows all the unsent surveys. |
| FeedbackFragment|  This fragment is used to show the sent fragments. |
| MonitorFragment|  This fragment is used to load  a webview with chart and stats of the sent surveys. |
| PlannedFragment| This fragment is used to show the planned surveys.  |
| SurveyFragment| This fragment is used to select and save the surveys values.  |


Database:

| File/Folder| Description  |
|---|---|
| iomodules.dhis,exporter| Contains the files to convert from QApp to SDK using the Visitor Pattern. |
| iomodules.dhis.importer| Contains the files to convert from SDK to QApp using the Visitor Pattern. |
| migrations| Contains all the DB migrations from the first version.  |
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

Receivers:

| Java Class| Description |
|---|---|
| AlarmPushReceiver | Create a background alarm and try send the completed surveys  each time period. |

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
| views.UncheckeableRadioButton | Is a special RadioButton, this radiobutton can change a selected button to a unchecked button.  |

The res folder contains all the usual android assets, resources, drawables, layouts...


***

### [Diagram](Application-architecture-and-workflow#diagram)
![Activities Workflow](https://cloud.githubusercontent.com/assets/5302538/15236285/211451d8-18c3-11e6-80a1-62fc06d7b379.png)

[image](https://cloud.githubusercontent.com/assets/5302538/15236285/211451d8-18c3-11e6-80a1-62fc06d7b379.png)

***

### [User workflow]((Application-architecture-and-workflow#user-workflow))

[[eds user workflow]]

[[hnqis user workflow]]

***


### [Background services](Application-architecture-and-workflow#background-services)
 
* **Push Service**: A service that runs pushing process for pending surveys.

The service name is a concatenation of the constants SERVICE_METHOD + PENDING_SURVEYS_ACTION.

That service call the pushAllPendingSurveys method.

* **SurveyService**: A service that looks for current Surveys to show on each tab in async manner.

**How the service works:**

The service does its operations on background.

The service saves all the data in session and when is finished it, the service will send a broadcast intent with its name.

All the components who are listening for that service receive that broadcast message and can work with the data stored in session..

The service name could be a concatenation of the constants SERVICE_METHOD  + :

**PLANNED_SURVEYS_ACTION**:

 This service stores in session a list with all the planned items.

This service is used by dashboardUnsentFragment.

**ALL_IN_PROGRESS_SURVEYS_ACTION**:

 This service stores in session a list with all the progress surveys.

This service is used by dashboardUnsentFragment.

**ALL_COMPLETED_SURVEYS_ACTION**:

 This service stores in session a list with all the completed surveys.

This service is used by dashboardUnsentFragment to sent these surveys.

**ALL_SENT_OR_COMPLETED_OR_CONFLICT_SURVEYS_ACTION**:

 This service stores in session a list with all the sent, completed, or conflict surveys.

This service is used by dashboardsentFragment.


**RELOAD_DASHBOARD_ACTION**: 

This service stores in session a list with all the lists used for each of the fragments. 

This service is used by allt the fragments.

**PREPARE_SURVEY_ACTION**: 

Prepares required data to show a survey completely (tabs and composite scores). This service stores in session the lists of composite Scores as "PREPARE_SURVEY_ACTION_COMPOSITE_SCORES", tabs for the current program as "PREPARE_SURVEY_ACTION_TABS", and all tabs as "PREPARE_ALL_TABS". 

This service is used by SurveyFragment.

**PREPARE_FEEDBACK_ACTION**: 

Action that calculates the 'feedback' items corresponding to the current survey in session. This service stores in session the feedback items of a survey stored in session and save it in session as "PREPARE_FEEDBACK_ACTION_ITEMS".

 This service is used by FeedbackFragment.

**ALL_MONITOR_DATA_ACTION**:

 This service stores in session all the necessary lists to use the monitor fragment.
It store in session a monitorMap that contains a sent survey list with PREPARE_SURVEYS key, and a program list with PREPARE_SURVEYS key. The monitorMap is stored in session with "ALL_MONITOR_DATA_ACTION" key.

 This service is used by MonitorFragment.

**ALL_ORG_UNITS_AND_TABGROUP_ACTION**:

 This service stores in session a HashMap called orgUnitsAndPrograms that contains two lists. The first list with all the organisation units with "PREPARE_ORG_UNIT" key and other list with all the tabgroups with "PREPARE_TABGROUPS" key. 

This service is used to populate the filter spinner by dashboardSentFragment.

**ALL_CREATE_SURVEY_DATA_ACTION**:

 This service stores in session a HashMap called orgCreateSurveyData that contains three lists. One list contains all the organisation units (Key: PREPARE_ORG_UNIT), other list contains all the organisation unit levels (Key: PREPARE_ORG_UNIT_LEVEL), and other list contains all the programs (Key: PREPARE_PROGRAMS).

 This service is used by CreateSurveyFragment.

**ALL_PROGRAMS_ACTION**: This service stores in session all the programs. 

This service is used by PlannedFragment