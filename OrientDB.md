[[Home]]

* [Home Site](http://orientdb.org/)

## Installation

### Installation Prerequisites
* JDK 1.6+
* Ant 1.7+

### Procedure

```
> mkdir $ORIENTDB_HOME
> cd $ORIENTDB_HOME
> svn co https://orient.googlecode.com/svn/trunk
> cd trunk
> ant install
> cd ../releases/orientdb-x.y.z-SNAPSHOT/
> chmod u+x bin/*sh
```

* change _$ORIENTDB_HOME/config/orientdb-server-config.xml_ for root's password
* start _$ORIENTDB_HOME/bin/server.sh_ to run server
