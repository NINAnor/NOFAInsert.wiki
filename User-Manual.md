## Installation

NOFAInsert plugin is not a part of the
[official QGIS repository](https://plugins.qgis.org/). However, it still can be
installed the same way as other plugins. All you need to do is to add a NINA
repository.

First open `Plugins` `-->` `Manage and Install Plugins...`.

[[images/installation-open_plugin_manager.png]]

In `Settings` tab activate option `Show also experimental plugins`.

By clicking on `Add...` button add a NINA repository:

```
Name:	NINA
URL:	http://vm-srv-finstad.vm.ntnu.no/NOFA_plugins/plugins.xml
```
[[images/installation-add_repository.png]]

[[images/installation-add_nina_repository.png]]

In `All` or `Not installed` tab search for `NOFAInsert`. Select the plugin
and click on `Install plugin`.

[[images/installation-plugin_installation.png]]

After a successful installation plugin's icon will appear in Plugins Toolbar.
You can start NOFAInsert plugin by clicking on its icon or by selecting
`Plugins` `-->` `NOFAInsert` `-->` `NOFAInsert`.

[[images/installation-plugins_toolbar_icon.png]]

## Setting Up Connection

Before inserting data into NOFA database you need to set up database connection
paramaters.

**TODO** add screenshot

## Graphical User Interface

Graphical user interface of the main window contains two tabs - `Main`
and `History`.

[[images/gui-main_gui.png]]

* **element 1:** Tabs switcher.
* **element 2:** Name of a database the plugin is connected to.

## Main Tab

### Graphical User Interface

[[images/main_tab-gui.png]]

* **element 1:**
[Metadata tool box]
(https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#metadata-tool-box).
* **element 2:** Occurrence table.
* **element 3:** Taxonomic coverage tree.
* **element 4:** Occurrence widget.
* **element 5:** Reset button.
* **element 6:** Insert button.

### Metadata tool box

Metadata tool box consists of several sections:
* [Location](https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#location)
* [Event](https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#event)
* [Dataset](https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#dataset)
* [Project](https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#project)
* [Reference](https://github.com/NINAnor/NOFAInsert/wiki/User-Manual#reference)

#### Location

##### Graphical User Interface



#### Event

#### Dataset

#### Project

#### Reference