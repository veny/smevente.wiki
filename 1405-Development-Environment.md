## Prerequisites
* JDK v1.8
* Eclipse JEE Kepler SR2
* Gradle v1.12
* OrientDB v1.7-rc2

## Eclipse Plugins
* GWT: https://dl.google.com/eclipse/plugin/4.3 (v2.6.0)
 * select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed
* Checkstyle: http://eclipse-cs.sf.net/update/ (v5.7.0)
* AnyEdit: http://andrei.gmxhome.de/eclipse/ (v2.4.6)
* Gradle IDE: http://dist.springsource.com/release/TOOLS/gradle (v3.5.1)


## Project

```
cd $WORKSPACE
git clone https://github.com/veny/smevente.git
cd smevente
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
##### Super Dev Mode
* Run / Run Configurations...
* create new _Java Application_
 * Project: smevente
 * Main Class: com.google.gwt.dev.codeserver.CodeServer
 * Program arguments: veny.smevente.Smevente
 * VM arguments: -Xmx512m
 * add project sources to the launch classpath: Classpath (click User Entries) / Advanced... / Add Folders (add project source folders)

##### Regular Webserver
- For example, the one you used normal DevMode with
* Run / Run Configurations...
* create new _Web Application_
 * Project: smevente
 * Main Class: com.google.gwt.dev.DevMode
 * VM arguments: -Xmx512m -Dlog4j.configuration=log4j-devel.properties


## Database
* create database from console
```
orientdb> create database remote:/smevente root root local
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