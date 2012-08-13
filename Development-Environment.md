## Java
* Sun JDK 1.6 +

## Eclipse 
* Indigo 3.7 for Java EE

### Plugins

#### GWT 2.4.0 +
* http://dl.google.com/eclipse/plugin/3.7
* select only Google Plugin for Eclipse (required) and Google Web Toolkit SDK, the other parts are not needed

#### Checkstyle 5.5.0 +
* http://eclipse-cs.sf.net/update/

get Java part from Subversion
> cd $WORKSPACE
> svn co svn+ssh://<user>@vps/smevente/trunk/smevente-gwt/ smevente-gwt/
start Eclipse and switch to workspace
import project: File / Import... / General / Existing Projects
add Plugin: Checkstyle 5.5.0.201111092104
activate configuration:
Project Properties... / Checkstyle / Local Check Configuration : $WORKSPACE/smevente-gwt/checkstyle.xml
Project Properties... / Checkstyle / Main / Checkstyle active for this project
add Plugin: AnyEdit 2.4.0.201101292156
add Plugin: Ruby Development Tools 2.0.0.v20100505
BuildNumber Ant script
Project Properties... / Builders / New... / Ant Builder / Build File : $WORKSPACE/smevente-gwt/build.xml