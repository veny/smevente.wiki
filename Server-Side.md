* stop monit (root): `stop monit`
* stop tomcat (root)
* create backup folder (java): `mkdir /var/backup/deploy-YYMMDD`
* export DB (java connected via ODB console): `export database /var/backup/deploy-YYMMDD/smevente`
* apply DB evolution scripts
* copy old WAR (java): `cp /opt/tomcat/webapps/ROOT.war /var/backup/deploy-YYMMDD/`
* copy new WAR to webapps folder (java)
* start tomcat (root)
* start monit (root): `start monit`
