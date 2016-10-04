## Prerequisites
* JDK v1.8
* Eclipse Neon v4.6 for Java EE
* Gradle v:latest
* Docker v:latest

## Eclipse Plugins
* GWT: https://dl.google.com/eclipse/plugin/4.6 (v2.7.0)
 * select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed
* Checkstyle: http://eclipse-cs.sf.net/update/ (v6.19.1)
* AnyEdit: http://andrei.gmxhome.de/eclipse/ (v2.6.1)
* ~~Gradle IDE: http://dist.springsource.com/release/TOOLS/gradle (v3.8.1)~~


## Project

```bash
cd $WORKSPACE
git clone https://github.com/veny/smevente.git
cd smevente
```
* adapt version of ODB & GWT in 'build.gradle'
```bash
gradle eclipse
```

* start Eclipse and switch to workspace
* import project: File / Import... / General / Existing Projects into Workspace
 * select _$WORKSPACE/smevente_

### Project Configuration

#### Checkstyle
* Project Properties... / Checkstyle / Local Check Configuration / New / Project Relative Configuration : /smevente/config/checkstyle/checkstyle.xml
* Project Properties... / Checkstyle / Main / Checkstyle active for this project

#### Start the application
* context menu on src/main/java/veny/smevente/Smevente.gwt.xml / Run as / Web application (GWT Super Dev Mode)
 * VM arguments: -Xmx512m -DRTE=devel -Djava.util.logging.config.file=../src/main/resources/logging-devel.properties
  * and for Unit tests: -Djava.util.logging.config.file=src/main/resources/logging-devel.properties -Dorientdb.installCustomFormatter=false
* Run

##### Client side
* point the browser to the http://localhost:8888/index.html


## Database
* create database from console
```
orientdb> create database remote:/smevente root rootpwd plocal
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
