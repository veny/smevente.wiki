## Prerequisites
* JDK v1.7
* Eclipse Kepler v4.3 for Java EE
* Gradle v1.9
* OrientDB v1.6.1

## Eclipse Plugins
* GWT: https://dl.google.com/eclipse/plugin/4.3 (v2.5.1)
 * select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed
* Checkstyle: http://eclipse-cs.sf.net/update/ (v5.6.1)
* AnyEdit: http://andrei.gmxhome.de/eclipse/ (v2.4.4)
* Gradle IDE: http://dist.springsource.com/release/TOOLS/gradle (v3.4.0)


## Project

```
cd $WORKSPACE
git clone https://github.com/veny/smevente.git
gradle eclipse
```

* start Eclipse and switch to workspace
* import project: File / Import... / General / Existing Projects
 * select _$WORKSPACE/smevente_


### Project Configuration

#### Checkstyle
* Project Properties... / Checkstyle / Local Check Configuration / New / Project Relative Configuration : /smevente/checkstyle.xml
* Project Properties... / Checkstyle / Main / Checkstyle active for this project

#### Start GWT Development Mode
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