## Prerequisites
* JDK v1.7
* Eclipse Kepler v4.3 for Java EE
* Gradle v1.9
* OrientDB v1.6.1

## Eclipse Plugins
### GWT
* https://dl.google.com/eclipse/plugin/4.3 (v2.5.1)
* select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed
### Checkstyle
* http://eclipse-cs.sf.net/update/ (v5.6.1)
### AnyEdit
*  http://andrei.gmxhome.de/eclipse/ (v2.4.4)
### Gradle IDE
* http://dist.springsource.com/release/TOOLS/gradle (v3.4.0)


## Project

```
cd $WORKSPACE
git clone https://github.com/veny/smevente.git
```

* start Eclipse and switch to workspace
* import project: File / Import... / General / Existing Projects
 * _$WORKSPACE/smevente_ for main project
 * _$WORKSPACE/smevente/test/unit_ for unit tests


### Project Configuration

#### Classpath Variable ORIENTDB_HOME
* in Project Properties for smevente
 * Java Build Path / Libraries / Add Variable... / Configure Variables... / New...
  * Name: ORIENTDB_HOME
  * Path: $ORIENTDB_FROM_SVN/releases/orientdb-x.y.z-SNAPSHOT

#### Checkstyle
* Project Properties... / Checkstyle / Local Check Configuration / New / Project Relative Configuration : /smevente/checkstyle.xml
* Project Properties... / Checkstyle / Main / Checkstyle active for this project

#### BuildNumber Ant script
* **only for project's owner** (veny)
* Project Properties... / Builders / New... / Ant Builder / Build File : $WORKSPACE/smevente/build.xml

#### Start GWT Development Mode
* Run / Run Configurations... 
* create new _Web Application_
 * Project: smevente
 * Main Class: com.google.gwt.dev.DevMode
 

## Database

* create database from console
```
orientdb> create database remote:/smevente root root local
```
* apply Basic Data Set: [[BDS \ SQL Inserts]]