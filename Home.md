# Usage Instructions

1. Install mbeddr and start it a first time.
See [http://mbeddr.com/download](http://mbeddr.com/download) for further instructions. I was using mbeddr 2017.2.0.

2. Set the mbeddr.github.core.home-Path Variable (this is required for the additional Librarys;
 [http://mbeddr.com/download#distro](http://mbeddr.com/download#distro)) and exit mbeddr.

3. Delete all .jars from the mbeddr.concurrency plugin as well as preferenceform, preferenceform-generator and preferenceform-src from mbeddr.mpsutil/languages/group.preferenceform (this repository contains some changes to them).

4. Clone this repository and checkout branch "RealtimeVerification".

5. Add [AdditionalLibrariesManager.xml](files/AdditionalLibrariesManager.xml) to the mbeddr preferences (C:\Users\\\[User\]\\.mbeddr\options on Windows; ~/Library/Preferences/mbeddr/options/ on macOS).

6. Start mbeddr and open this repository's code/applications/tutorial.

7. After loading the project build the following Languages (from Modules Pool; ignore Model Checker's Errors):
* com.mbeddr.mpsutil.preferenceform
* com.mbeddr.ext.concurrency
* com.mbeddr.ext.concurrency.plainC
* com.mbeddr.ext.concurrency.pthreads
* com.mbeddr.analyses.schedulability
* com.mbeddr.analyses.schedulability.mast
and the following Solutions:
* com.mbeddr.analyses.schedulability.pluginSolution
* com.mbeddr.analyses.schedulability.mast.pluginSolution

8. Download and install MAST and set the path to mast_analysis(.exe) in the mbeddr-Settings
* Windows and Linux-Version: https://mast.unican.es/#downloading
* macOS-Version: https://1drv.ms/u/s!AruQIuLynqaEmnN4jVENpMACg_jO

9. Right click on any Schedulespecification (for example tutorial.examples.mbeddr.tutorial.main.analyses.schedulability.TwoCyclicTasks) and select "MAST Schedulability Analysis".