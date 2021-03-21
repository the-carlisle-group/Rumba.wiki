## Folder Property

The Folder property specifies the web site or service folder. This folder holds any files or subfolders related to the operation of
the server. Upon starting the server, Rumba creates this folder if it does not exist.

For a static web site, there should be an index.html file in this folder.

Under this folder, Rumba creates a /Rumba folder to hold all Rumba specific subfolders and files.
inlcuding the /Log folder to contain log files.

Rumba will never delete this folder, and it is the natural place for the developer to put any
server related files, appropriately organized into various subfolders.

The default value for Folder is the empty string, and in this case no folder is created or
accessed. In addition, there will be no logging of server requests.

This property may be passed in as an argument to the [NewServer](Server-Method-NewServer) method, or to the 
[Start](Server-Method-Start) method when called without a left argument (which creates and starts the server).

