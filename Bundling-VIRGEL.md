The clue was that Processing's gradlew choked on "./gradlew tasks" while A-S's gradlew had no such problem.  A-S had a "gradle" directory in the project root. Processing had no such directory.

* From the processing PDE, do File --> Export Android Project
* Go to the sketchbook/project_name/android directory and do sudo md ./gradle
* cd to the new gradle directory and do sudo cp -r ../wrapper ./'
* Then back up to the .../android directory and do sudo ./gradlew bundleRelease
* The bundle should show up here: /sketchbook/xvirgel/android/app/build/outputs/bundle/release as "app-release.aab"