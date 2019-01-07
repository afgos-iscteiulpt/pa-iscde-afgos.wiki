# Add a dependency

After creating your plugin, In your "plugin.xml", add a dependency to java "pa.iscde.javaTasks", clicking in tab "Dependencies" followed by "Add..." Button.

![](https://user-images.githubusercontent.com/32704292/50797220-f899c980-12cb-11e9-805a-3fc0dc843534.PNG)

Then write "pa.iscde.javaTasks" and press "Add".

![](https://user-images.githubusercontent.com/32704292/50797225-fc2d5080-12cb-11e9-94fb-b8587e5ecfed.PNG)

# Create a class that implements "TasksAction.java"

Create a class that implements "TasksAction.java", and override at least one of his methods. In this class you can implement whatever you want it to do when this functions are called.

![](https://user-images.githubusercontent.com/32704292/50797228-00596e00-12cc-11e9-8671-f9f807342104.PNG)

# Creating an extension

Finally, in tab "Extensions", add a new extension, searching for the extension point "pa.iscde.javaTasks.ext", and press "Finish".

![](https://user-images.githubusercontent.com/32704292/50797230-02bbc800-12cc-11e9-8c59-22db87b13879.PNG)

![](https://user-images.githubusercontent.com/32704292/50797235-064f4f00-12cc-11e9-8da4-26951cc99d63.PNG)

In "Extension Element Details", next to "TagName", write what Tag you want the plugin to look for. Next to "TasksAction", add your previous created class, which you should find after pressing browser.

![](https://user-images.githubusercontent.com/32704292/50797239-08b1a900-12cc-11e9-9a94-c8297c671dbe.PNG)

After all that, you should be good to go.