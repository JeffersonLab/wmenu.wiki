## Fiefdom Contexts
In order to accommodate our fiefdom model and EDL files with same absolute path but in different fiefdoms we setup separate VMs per fiefdom and reverse proxy all them from a single shared epicsweb.jlab.org.   Each fiefdom server has a unqiue root URL prefix such as itf, chl, or srf.  The ops fiefdom does not have a prefix (but still has a separate dedicated backend VM.

## Tomcat Config
The Red Hat Enterprise Linux provided (yum installed) Tomcat is located in /usr/share/tomcat and the configuration file tomcat.conf is located at /usr/share/tomcat/conf.  An example environment variable configuration might look like:

```
EPICS_CA_ADDR_LIST="<redacted>"
EDL_DIR=/a/itfuser/opshome/edm
EDMCOLORFILE=/a/itfuser/opshome/edm/colors.list
WMENU_JMENU_URL=https://epicsweb.jlab.org/apps/jmenu/api/menus
WMENU_SEARCH_URL=https://epicsweb.jlab.org/search/jmenu-cebaf
WMENU_ROOT_MENU=MainMenuUITF
CONTEXT_PREFIX=/itf
```

## Detached Menus
WMenu assumes that each application instance hosts a single root menu (one instance per fiefdom) and that the menu definitions provided for the root menu contain all sub-menu definitions.   This means that "detached" or "isolated" menus that are not referenced by one of the fiefdom root menus (and are not themselves fiefdom root menus) cannot be accessed via WMenu at this time.  It is possible to code WMenu to dynamically request additional menus dynamically, or it is possible to update the menu definitions web service to provide all possible menus, including detached ones, but at this time the cost/benefit suggests it isn't worth the trouble since the one instance of this problem we encountered so far we corrected by simply providing a reference to the menu from the root effectively rendering it no longer a detached menu.  Note: root menu standalone menus submenu list items are treated as detached menus if not also referenced elsewhere - this could also be area for improvement as definitions server could traverse standalone menus too since they are in fact referenced...