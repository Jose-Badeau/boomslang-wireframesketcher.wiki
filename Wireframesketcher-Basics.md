From the wireframesketcher tool the screen files are used as an abstract version of the concrete UIs. To ensure that the screen files and all the content can be referenced the following rules must be followed:

* Every screen and every widget on the screen has an attribute called "name" only if this attribute is filled the screen or widget is available within the feature and mapping files.
* The name of the screen files must be full qualified like: org.boomslang.testproject.Sample
* The name attribute must **not** contain the ".screen" postfix
* Screens contain infinite number of widget groups that again contain infinite widget groups
* Besides widget groups each widget group can contain widgets
* Self-definied components can be re-used across screeens. As long as the screen files of these components follow the rules for screens (s. above) they are available within every .feature and mapping file