To distribute the project, we're using the great Novoda's [Bintray Release](https://github.com/novoda/bintray-release) plugin.

So, to upload a new version to Bintray, simply call this in your Terminal:

`gradlew clean build bintrayUpload -PbintrayUser=BINTRAY_USERNAME -PbintrayKey=BINTRAY_KEY -PdryRun=false`