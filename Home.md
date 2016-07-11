Welcome to QApp wiki

### Requirements:

QApp requires a dhis 2.22 server.

QApp is using the following dataelement attributes: "DETabName", "DEType", "DETabGroup", "DEQuesType", "DEHeader", "Order", "DEDenominator", "DECompositiveScore", "DENumerator", "DEHideType", "DEHideGroup", "DERow", "DEColumn", "DEMatchType", "DEMatchGroup", "OF"


***

## Sections:

### [1.Environment](#environment)
### [2.Database](#database)
### [3.Application architecture and workflow](#application-architecture-and-workflow)
### [4.Application Variants](#application-variants)
### [5.Tests](#tests)

***

## [[Environment]]:

[How configure the environment](Environment#how-configure-the-environment)

[1.Android studio and sdk](Environment#1android-studio-and-android-sdk)

[2.Git clone](Environment#2git-clone)

[3.Git submodules](Environment#3git-submodules)

[4.Gradle modifications](Environment#4gradle-modifications)

[5.Git branch](Environment#5git-branch)

[How to solve some problems after configure the environment](Environment#some-problems)

[How track last commit](Environment#git-hooks-to-track-last-commit)

[How guess was the certificate used for a concrete apk](Environment#guess-what-was-the-certificate-used-for-a-concrete-apk)

[Git-Flow](Environment#git-flow)

[POEditor](Environment#poeditor)

[How debug](Environment#debug)

***

## [[Database]]:

[Diagram](Database#Diagram)

[Explanation](Database#explanation)

[Parent-Child operation](Database#parent-child-operation)

[Match Operation](Database#match-operation)

[Scores calculation](Database#score-calculation)

***

## [[Application architecture and workflow]]:

 [Short summary of the QApp components](Application-architecture-and-workflow#short-summary-of-the-qapp-components)

 [Activities Diagram.](Application-architecture-and-workflow#diagram)

 [User workflow.](Application-architecture-and-workflow#user-workflow)

 [Background services.](Application-architecture-and-workflow#background-services)

***

## [[Application Variants]]:

[Variants explanation](Application-Variants#variants-explanation)

[EDS variant](Application-Variants#eds-)

[HNQIS variant](Application-Variants#hnqis)

[Json settings](Application-Variants#json-settings-define-the-variant-structure)

***

## [[Tests]]:

[How run them](Tests#How-run-them)

[How run the Instrumented](Tests#how-run-the-instrumented-test-in-android-studio)

[How run the Unit Test](Tests#how-run-the-unit-test-in-android-studio)

[Test Structure](Tests#test-structure)

[Unit Test](Tests#unit-test)

[Instrumented Test](Tests#instrumented-test)
  
## In development:

[[Integrating new dhis sdk]]