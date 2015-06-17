This is very much an alpha build of Android EZ-Widget (aezwidget) as it is very unpolished (it doesn't even have an icon), but functional.

It is meant to make it easy to create android widgets using either your own rest endpoints or rest endpoints that follow the default widget format.

The main application allows the user to define servers that will return compatible widget layouts.  This project uses Spring for Android to simplify REST implementation so you simply have to define files with objects that match what the rest endpoint will return.

A typical flow would be as follows:

1.  The user adds the server using the main application.
2.  When the user tries adding a widget, they can select a server. When it is selected, it will make a request. It will return a JSON response that matches an object that implements [AEZFetchLayoutResponseInterface](https://github.com/atwelm/aezwidget/blob/master/app/src/main/java/com/atwelm/aezwidget/responses/interfaces/AEZFetchLayoutResponseInterface.java) for the layout response, [AEZLayout](https://github.com/atwelm/aezwidget/blob/master/app/src/main/java/com/atwelm/aezwidget/responses/interfaces/AEZLayout.java) for the layout, and [AEZCell](https://github.com/atwelm/aezwidget/blob/master/app/src/main/java/com/atwelm/aezwidget/responses/interfaces/AEZCell.java) for the cell information.