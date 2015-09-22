Note: this wiki is still in beta version (not finished yet).<br><br>
**Orbeon Persistence Layer** is an implementation of **REST Services** on the top of **GemStone/S** (www.gemtalksystems.com) to store **Orbeon Forms** (www.orbeon.com) natively in **GemStone/S Object Database** (NON SQL).

The Documentation in this **Wiki** is about the **REST Services** implmenentation in **GemStone/S** and is **NOT** an official documentation of Orbeon Persistence Layer. The official Documentation of Orbeon Persistence Layer can be found [here](https://github.com/orbeon/orbeon-forms/wiki/Form-Runner-~-APIs-~-Persistence).

The following diagrams are just to get a general idea how to implement an Orbeon Persistence Layer. There are NOT detailed implementation diagrams. The purpose is to list the services that Orbeon call for each functionallity not to show the internals of the GemStone/S implmentation (for this you can download the code) :) <br><br>
The following Diagrams are grouped by Orbeon functionality.<br>
[Service Diagrams](https://github.com/brunobuzzi/OrbeonPersistenceLayer/wiki/Service-Diagrams)

The following link show all services that MUST be implemented for a complete Orbeon Persistence Layer. You will notice that various services can be implemented as one because of it's service path. But at implementation level we choose to split them by funcionality not by path.<br>
[Service Methods](https://github.com/brunobuzzi/OrbeonPersistenceLayer/wiki/Service-Methods)
<br><br>
**Persistence Layer Configuration Options**<br>
There are a lof of options that can be configured in this persistence layer such as: deferred processing, path for attachments, search type and audit options.<br>
Go to>>[Options Description](https://github.com/brunobuzzi/OrbeonPersistenceLayer/wiki/Persistence-Layer-Configuration-Options)
<br><br>
**Performance and Architecture**<br>
(coming soon)<br><br>
**Install GemStone/S**<br>
[GemStone/S installation instructions here] (https://github.com/dalehenrich/gsDevKitHome)<br><br>
**Install Orbeon Persistence Layer for GemStone/S**<br>
The packages are going to be availabe here on Github (coming soon) as a regular Git project and in Squeak Source repository (http://ss3.gemtalksystems.com/ss/OrbeonBridge/) as Monticello packages.<br><br>
**Install using Git repository**<br>

**Install using Squeak Source repository**<br>

