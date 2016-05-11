# Environment:

## How configure the environment:

###  1.Android studio and android sdk.
Download and install following the installation steps: [Android Studio](http://developer.android.com/sdk/index.html)

### 2.Git clone.

To download the malariapp and all the dependencies (sdk-fork) follow the next steps:

You need a ssh-rsa key in your github user to download the malariapp and sdk repositories.

Follow the next steps to create a SSH-RSA key and add it in github account link.

It Is possible you need create, and add the generated ssh rsa key in your local file: ~/.ssh/config 
and add:

` Host github.com`

`forwardAgent yes`

You need clone the git repository in your local folder using SSH protocol with the follow commands:

` git clone --recursive git@github.com:EyeSeeTea/malariapp.git`

After that, you can open the project in your local folder with android studio.

### 3.Git Submodules

Copy the DBFlowORM folder into sdk folder.

Move the sdk to 2.22 branch.

You need enter in the malariapp/sdk folder in the terminal and execute:

`git checkout 2.22`

The application is using two modules:

 DBFlow: We are using a forked version to allow two simultaneous databases

 SDK: We are using the 2.22 forked branch to use a new features.


### 4.Gradle modifications.

Changes to the sdk

In sdk/app/build.gradle

Remove these lines:

`apt 'com.raizlabs.android:DBFlow-Compiler:2.2.1'`

`compile 'com.raizlabs.android:DBFlow-Core:2.2.1'`

`compile 'com.raizlabs.android:DBFlow:2.2.1'`

Add these lines:

`apt project(':DBFlowORM:DBFlow-Compiler')`

`compile project(':DBFlowORM:DBFlow-Core')`

`compile project(':DBFlowORM:DBFlow')`


For sdk 2.22 guava-collections must be changed to avoid dependency conflicts with our app. For that, in the end of the sdk 

build.gradle file, you have to remove this line:

compile 'com.google.guava:guava-collections:r03'

and put in its place, this line:

compile 'com.google.guava:guava:18.0'


### 5.Git branch.

Move the malariapp branch to development branch.

`git checkout development`

And create a new branch from this branch to work in a new feature.

`git checkout -b new_feature`

## Some problems:

* Gradle version problem: You can try to change the gradle wrapper to fix it.

In android studio go to File>Settings>Build>Execution,Deployment, Build Toos>Gradle. And check "Use default gradle wrapper"

After that click on Build>Clean proyect.

Android sdk version error:

* If you have a error with "find target with has string 'android-22' or similar

You only follow need the android studio steps to install the android platform(22 in this case).

After that click on Build>Clean project.

* If you have a problem finding build tools revision 22.0.1 or similar, follow the android studio steps to download it.
After that click on Build>Clean project.

## Git-Flow

Gitflow is a branching model for git and is used for projects where you might have multiple streams of work running concurrently. With gitflow We Have the following branches :

master: Is the production branch.
development: Is a stable branch in constant development , the new features are merged here .

And extra branches for every new feature. The new features will be merged in the development branch.

[For more information read this link](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).