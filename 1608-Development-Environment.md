## Prerequisites
* JDK v1.8
* Eclipse Neon v4.6 for Java EE
* Gradle v:latest
* Docker v:latest

## Eclipse Plugins
* GWT: https://dl.google.com/eclipse/plugin/4.6 (v2.7.0)
 * select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed
* Checkstyle: http://eclipse-cs.sf.net/update/ (v5.7.0)
* AnyEdit: http://andrei.gmxhome.de/eclipse/ (v2.4.6)
* Gradle IDE: http://dist.springsource.com/release/TOOLS/gradle (v3.8.1)


## Project

```bash
cd $WORKSPACE
git clone https://github.com/veny/smevente.git
cd smevente
```
* adapt version of ODB & GWT in ''build.gradle''
```bash
gradle eclipse
```

* start Eclipse and switch to workspace
* import project: File / Import... / General / Existing Projects
 * select _$WORKSPACE/smevente_
* set Compiler Compliance Level to 1.7
 * Project Properties... / Java Compiler


### Project Configuration

#### Checkstyle
* Project Properties... / Checkstyle / Local Check Configuration / New / Project Relative Configuration : /smevente/config/checkstyle/checkstyle.xml
* Project Properties... / Checkstyle / Main / Checkstyle active for this project

#### Start the application
* see http://stackoverflow.com/questions/11356714/getting-started-with-the-superdevmode (thx Tom Carchrae)

##### Super Dev Mode
* Run / Run Configurations...
* create new _Java Application_
 * Project: smevente
 * Main Class: com.google.gwt.dev.codeserver.CodeServer
 * Program arguments: veny.smevente.Smevente
 * VM arguments: -Xmx512m
 * add project sources to the launch classpath: Classpath (click User Entries) / Advanced... / Add Folders (add project source folders)
* Run

##### Regular Webserver
(for example, the one you used normal DevMode with)
* Run / Run Configurations...
* create new _Web Application_
 * Project: smevente
 * Main Class: com.google.gwt.dev.DevMode
 * VM arguments: -Xmx512m -Dlog4j.configuration=log4j-devel.properties
* Run

##### Client side
* point the browser to the SuperDevMode server, so http://localhost:9876 . Follow the instructions to and copy the two shortcuts to your addressbar
* point the browser to the regular webserver, so http://localhost:8888/index.html (do not add ?gwt.codesvr=127.0.0.1:9997 to the URL; that is only for regular DevMode)
* click on the shortcut link "DevMode On" that you copied into bookmarks, it should ask you to choose a module to compile, click the Compile button
* if you want sourcemaps (see your java source code in the Chrome script browser) you must turn it on in Chrome. In my version of Chrome (Ubuntu) there is a little gear on the bottom right of the Chrome console (Inspect Element, then look on the bottom right of the browser window). Click that and find "Enable Source Maps". Reload the page and it should now show you the Source codes.


## Database
* create database from console
```
orientdb> create database remote:/smevente root root plocal
orientdb> connect remote:/smevente admin admin
orientdb> alter database timezone utc
```
* create DB schema
 * start app in DevMode (be sure about `127.0.0.1`, no `localhost`, it's hard-coded in `appctx-security.xml`)
```
curl -X GET http://127.0.0.1:8888/rest/sac/schema/create/
```

* import sample data
```
curl -X GET http://127.0.0.1:8888/rest/sac/data/sample/
```

## Distribute Events
```
curl -X GET http://127.0.0.1:8888/rest/sac/cron/send/
```
