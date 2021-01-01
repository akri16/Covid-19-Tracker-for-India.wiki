Stack Overflow
Products
Search…

Amit Krishna A
13
, 13 reputation
●11 silver badge●33 bronze badges
2
Home
PUBLIC
Stack Overflow
Tags
Users
FIND A JOB
Jobs
Companies
TEAMS
What’s this?
Free 30 Day Trial
Android Studio 3 gradle sync issue
Ask Question
Asked 3 years, 2 months ago
Active 3 years, 2 months ago
Viewed 7k times

1


1
i'm working on a project with Android Studio but i have no idea about the Android Studio.. can't solve the gradle sync error for hours. my build.gradle is like this: (not the wrong one, it's the app build.gradle)

    buildscript {
    repositories {
        mavenCentral()
        mavenLocal()
    }

    dependencies {
        classpath 'com.android.tools.build:gradle:2.0.0'
    }
}

repositories {
    mavenCentral()
    mavenLocal()
}

apply plugin: 'com.android.application'

android {
    compileSdkVersion 23
    buildToolsVersion '23.0.1'

    defaultConfig {
        applicationId 'com.kofax.sdk.samples.easysnap'
        minSdkVersion 14
        targetSdkVersion 23
        versionCode 1
        versionName '1.0'
    }

    sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
        }
    }

    buildTypes {
        release
    }

    packagingOptions {
        exclude 'META-INF/LICENSE.txt'
        exclude 'META-INF/NOTICE.txt'
        exclude 'META-INF/DEPENDENCIES'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/NOTICE'
    }

    lintOptions {
        abortOnError false
    }
}

configurations.all {
    resolutionStrategy.cacheChangingModulesFor 0, 'seconds'
}

dependencies {

    def sdkRef

    project.getRootProject().allprojects.each { proj ->
        if (proj.name.toLowerCase().equals('sdk')) {
            sdkRef = proj;
            return true;
        }
    }

    if (sdkRef) {
        println "SDK present in project; using project reference as dependency"
        compile sdkRef
    } else {
        println "SDK is not present in project; dependency reference"

        repositories {
            flatDir { dirs 'libs' }
        }

        compile (name: 'sdk-release', ext: 'aar')
    }
    compile fileTree(dir: 'libs', include: ['*.jar'])

    compile 'com.android.support:appcompat-v7:23.1.0'
}
i tried to clean project it's not about it, is it about the plugins or the missing filesor libs? i've keep getting this error:

Error:org.gradle.api.internal.tasks.DefaultTaskInputs$TaskInputUnionFileCollection cannot be cast to org.gradle.api.internal.file.collections.DefaultConfigurableFileCollection

Possible causes for this unexpected error include:

Gradle's dependency cache may be corrupt (this sometimes occurs after a network connection timeout.) Re-download dependencies and sync project (requires network)
The state of a Gradle build process (daemon) may be corrupt. Stopping all Gradle daemons may solve this problem. Stop Gradle build processes (requires restart)
Your project may be using a third-party plugin which is not compatible with the other plugins in the project or the version of Gradle requested by the project.
In the case of corrupt Gradle processes, you can also try closing the IDE and then killing all Java processes.
Please help...

android
share  edit  follow 
asked Oct 28 '17 at 15:39

Buket Meltem Dindar
1511 silver badge77 bronze badges
if you are using android studio 3.0 then the gradle plugin version is 3.0.0 ('com.android.tools.build:gradle:3.0.0' ) and distributionUrl is \ https\://services.gradle.org/distributions/gradle-4.1-all.zip – Sudheesh R Oct 28 '17 at 16:05
add a comment
2 Answers
Active
Oldest
Votes

2

If you work on Android Studio 3.0. Change "2.0.0" to "3.0.0" in your project gradle :

buildscript {
    dependencies {
        classpath 'com.android.tools.build:gradle:3.0.0'
    }
}
In your gradle-wrapper.properties :

distributionUrl=https\://services.gradle.org/distributions/gradle-4.1-all.zip
In your app gradle : "compile" become "implementation" :

dependencies {
    implementation 'com.android.support:appcompat-v7:27.0.0'
}
You should read that :

https://developer.android.com/studio/build/gradle-plugin-3-0-0-migration.html

share  edit  follow 
edited Oct 28 '17 at 16:11
answered Oct 28 '17 at 16:05

sokarcreative
35666 silver badges1616 bronze badges
done these solved the error, thanks a lot! but now i'm getting this: Error:Failed to resolve: :sdk-release: it's in project->libs. why can't solve? – Buket Meltem Dindar Oct 28 '17 at 16:31
Maybe change compile (name: 'sdk-release', ext: 'aar') to implementation (name: 'sdk-release', ext: 'aar') Take a look on this :developer.android.com/studio/build/… – sokarcreative Oct 28 '17 at 16:37 
add a comment

0

Android plugin 3.0.0 requires Gradle version 4.1 or higher. If you're opening an existing project using Android Studio 3.0 or later, follow the prompts to automatically update an existing project to the compatible version of Gradle.

To update Gradle manually, edit the URL in gradle-wrapper.properties to the following: distributionUrl=\https\://services.gradle.org/distributions/gradle-4.1-all.zip

And include the maven repo and change the plugin version in your project-level build.gradle file as follows:

buildscript {

        repositories {
            ...
            // You need to add the following repository to download the
            // new plugin.
            google()
        }

        dependencies {
            classpath 'com.android.tools.build:gradle:3.0.0'
        }
    }
share  edit  follow 
answered Oct 28 '17 at 16:09


Sudheesh R
1,53411 gold badge1717 silver badges3838 bronze badges
add a comment
Your Answer
Links Images Styling/Headers Lists Blockquotes Code HTML TablesAdvanced help


Community wiki
Post Your Answer
Not the answer you're looking for? Browse other questions tagged android or ask your own question.
The Overflow Blog
Podcast Episode 299: It’s hard to get hacked worse than this
Podcast 300: Welcome to 2021 with Joel Spolsky
Featured on Meta
New Feature: Table Support
Swag is coming back!
Hot Meta Posts
13
Can we export [import-csv]?
81
Downvoting bot causing closed question deletion?
26
'ask a new question' title example
Looking for a job?

Android Developer
Allogy InteractiveNo office location
$70K - $95KREMOTE
androidmobile

Software Engineering
JPMorgan Chase Bank, N.A.Bengaluru, India
javajavascript

Android Developer (Java/Kotlin)
Retrica, Inc.No office location
$12K - $45KREMOTE
androidjava
High response rate

Flutter Developer
HolmuskNo office location
₹1000K - ₹1500KREMOTE
androidios

Principal Mobile App Product Manager (remote opportunity available)
AscensusNo office location
REMOTE
xamarinmobile
Senior Android Mobile App Developer
Raza.comNo office location
REMOTE
androidmobile

Flutter Mobile Developer
CurotecNo office location
REMOTE
androidios

Software Engineering Fullstack Java
JPMorgan Chase Bank, N.A.Bengaluru, India
javajavascript
Be one of the first applicants
View more jobs on Stack Overflow
26 people chatting
Android
5 mins ago - Smarticles101
Smarticles101: 5 mins ago
Mauker: 12 mins ago
Benny: 11 hours ago
Tim: yesterday
Ivan Milisavljevic: yesterday
Raghav Sood: Dec 21 at 22:41
JamesBot: Dec 11 at 1:30
Android Help
2 hours ago - Jaiprakash Soni
Jaiprakash Soni: 2 hours ago
Linked
0
“Failed to resolve :sdk-release: ” which is aar file
Related
2089
Is there a way to run Python on Android?
3951
How do you close/hide the Android soft keyboard using Java?
2952
How to stop EditText from gaining focus at Activity startup in Android
2838
Is there a unique Android device ID?
2048
What is 'Context' on Android?
3710
Proper use cases for Android UserManager.isUserAGoat()?
71
Gradle build failing after update to 3.0
2
android studio failed to sync gradle project
6
Gradle project sync failed in android studio while developing app
Hot Network Questions
Is there a difference between "working environment" and "work environment"?
Why are some Old English suffixes marked with a preceding asterisk?
All older printers not working in BigSur
Is starting a sentence with "Let" acceptable in mathematics/computer science/engineering papers?
How to achieve a wet snare drum sound?
Why can't humans throw as fast as bullet and what law is involved?
What happens when all players land on licorice in Candy Land?
How to sort and extract a list containing products
What are these capped, metal pipes in our yard?
Comments and advice on a game that I played against 1.h4
These equations are unsolvable!
What has been the accepted value for the Avogadro constant in the "CRC Handbook of Chemistry and Physics" over the years?
If Section 230 is repealed, are aggregators merely forced into a role of distributors rather than indemnified publishers?
How to spot scale degrees in all scales fast?
Dividend amounts -- not just yield -- from my bond fund decreased over the past 18 months
What architectural tricks can I use to add a hidden floor to a building?
How to dispose of large tables with the least impact to log shipping?
Can a smartphone light meter app be used for 120 format cameras?
Why it is more dangerous to touch a high voltage line wire where current is actually less than households?
How would one justify public funding for non-STEM (or unprofitable) college majors to a non college educated taxpayer?
How do I know if my subfloor is fire retardant or preservative-treated?
Why is it that when we say a balloon pops, we say "exploded" not "imploded"?
Can one build a "mechanical" universal Turing machine?
Discouraging cat from scratching couch
 Question feed

STACK OVERFLOW
Questions
Jobs
Developer Jobs Directory
Salary Calculator
Help
Mobile
Disable Responsiveness
PRODUCTS
Teams
Talent
Advertising
Enterprise
COMPANY
About
Press
Work Here
Legal
Privacy Policy
Contact Us
STACK EXCHANGE
NETWORK
Technology
Life / Arts
Culture / Recreation
Science
Other
Blog
Facebook
Twitter
LinkedIn
Instagram
site design / logo © 2021 Stack Exchange Inc; user contributions licensed under cc by-sa. rev 2020.12.18.38240

 