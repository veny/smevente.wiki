### Database
 * set to UTC
 * see database creation in _Development Environment Guide_

### Application
 * set to UTC
 * see _/src/main/java/veny/smevente/server/ApplicationContextHelper.java_

#### REST Interface
 * all outgoing dates converted to Time Zone of logged-in user
 * all incoming dates in user's perspective, without time zone in ISO 8601 format

