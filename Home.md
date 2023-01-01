The core functionality of C-Troll is split into two applications, the _Tray_, which is an application that has to be running on every computer that should be able to start an application.  The second application is _C-Troll_ which is the controlling application to a number of _Tray_ applications.

The _C-Troll_ application will create JSON messages that are sent to the _Tray_ applications that will instruct the _Tray_ to execute a specific command.  The most common commands are to *start* or to *exit* a program.  Nodes controlled by _C-Troll_ are organized as clusters, in which a node can belong to any number of clusters.  If the `secret` key is specified in the configuration file of the _Tray_ or any `Node` of the _C-Troll_ application, that application encrypts and decrypts all of it's traffic between the _Tray_ and the _C-Troll_ using that secret as a password.  This means that strange error messages might arrive (mostly complaining about unknown message types), if a wrong password is being used.  See below for more information.

[[Configuration]]

[[Updating Configuration files between versions]]

[[Communication]]

[[REST]]