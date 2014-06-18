### Database
 * set to UTC
 * see database creation in _Development Environment Guide_

### Application
 * set to UTC
 * see _/src/main/java/veny/smevente/server/ApplicationContextHelper.java_

#### REST Interface
 * all outgoing dates converted to Time Zone of logged-in user
 * all incoming dates in user's perspective, without time zone in ISO 8601 format
 * date/time in JSON represented as ISO 8601
  * outgoing conversion: _war/WEB-INF/dispatcher-servlet.xml#jsonView_
  * incoming conversion: _UserController#initBinder_

#### References
 * http://www.fgienr.net/time-zone/
 * http://garygregory.wordpress.com/2013/06/18/what-are-the-java-timezone-ids/
 * https://wiki.archlinux.org/index.php/time#Time_zone

