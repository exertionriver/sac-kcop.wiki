# Sweet Astro Console kcop plugin

## How to Build and Run

### Install Code / Libraries
* Create sac-kcop folder on local machine
* Download [kcop v0.12 jar file](https://github.com/exertionriver/kcop/blob/main/lib/kcop-v0.12.jar) into sac-kcop folder
* Clone [sac-kcop repo](https://github.com/exertionriver/sac-kcop) into sac-kcop folder
* Create sac-kcop/lib folder
* Download [Thomas Mack's Java Swiss Ephemeris](http://www.th-mack.de/international/download/index.html) port into sac-kcop/lib folder
  * [Note](https://groups.io/g/swisseph/message/10807?p=%2C%2C%2C20%2C0%2C0%2C0%3A%3ACreated%2C%2Cjni%2C20%2C2%2C0%2C91171832) on Thomas Mack's maintenance of Java port
  * [Note](https://groups.io/g/swisseph/topic/104119061#12106) Swiss Ephemeris port may change for v0.6 to using [Yuriy Krimlov's JNI port]
(https://github.com/krymlov/swe-jni-lib)
  * [See Also: comments in test file](https://github.com/exertionriver/sac-kcop/blob/main/test/swe/TestCalcUt.kt)
* Create sac-kcop/assetExt/plugin/ephe folder
* Download [Swiss Ephermeris data files](https://github.com/aloistr/swisseph/tree/master/ephe) into sac-kcop/assetExt/plugin/ephe folder

### Configure Asset Extensions
* Create sac-kcop/assetExt/sac folder
* Create default location file default.json in sac-kcop/assetExt/sac folder using the following json format:

`{"longitude":"-97.7611","latitude":"30.2504","altitude":"167","timeZone":"UTC-7"}
`

* Create sac-kcop/assetExt/freeTypeFont folder
* Download a freeTypeFont .ttf that supports unicode characters into sac-kcop/assetExt/freeTypeFont folder
* Copy sac-kcop/src/river/exertion/sac/asset/sac_char_ext.txt extended characters file into sac-kcop/assetExt/freeTypeFont folder, named as such:
   * If the freeTypeFont .ttf is FONT100.ttf, the extended characters file should be named FONT100_ext.txt

### Build sac-kcop
* Using the sacFatJarDeploy task
   * This task should place a sac-kcop-<version>.jar file in the sac-kcop/assetExt/plugin folder.

### Run sac-kcop
* from the sac-kcop directory, run the following command line:

`java -jar kcop-v0.12.jar -displayFull -plugin:sac
`

You should now see something like this running:
![sac-kcop_v0 4](https://github.com/exertionriver/sac-kcop/assets/13192685/6025800e-c145-4b50-9a35-25f2a8afc1ce)

Could it be any easier..? :-)