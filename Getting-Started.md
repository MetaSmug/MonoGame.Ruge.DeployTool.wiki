The MonoGame.Ruge Deploy Tool will make your life easier, but it does require a bit of setup to get up and running properly.  

**Please read these instructions carefully**; otherwise things may not work as expected.

# Step 1 - Setting Up Your Project

For this tutorial, we will use the **Ruge.DeployTest** project in the **Example\Source** folder.

Open your project in Visual Studio.  Right-Click on the project and choose Properties.  You should see this:

![](http://metasmug.com/i/1465483896_devenv.png)

Next, click on the "Assembly Information..." box.  You should see this:

![](http://metasmug.com/i/1465484000_devenv.png)

Here is where you set up your project's metadata.  These are the following sections we're concerned with:

**Title:** Set this to the name of your game; it may contain spaces.  Think carefully about what you want to call your game, because this is used in a lot of places.

**Company:** This is optional, but recommended.  Doesn't have to be a company name; can be your name or the name of your project or whatever.  

**Product:** It's very important to set this to your Namespace name.  Don't include spaces or it will break.  Visual Studio should set this automatically by default, so you probably won't have to change anything.

**File Version:** This is where the magic happens.  Set the File Version to the version of your product.  This is used by Deploy Tool to determine what to name your files.  Whenever you get ready to release a new build, get in the habit of updating this field prior to using Deploy Tool, and Deploy Tool will automatically parse this field for you.

# Step 2 - Setting Up Deploy Tool

**[Download and run](https://github.com/MetaSmug/MonoGame.Ruge.DeployTool/blob/master/Setup/Ruge%20Deploy%20Tool.Setup.exe)** the setup installer.

This will create an icon in your start menu and associate the .dt file extension with Deploy Tool in Windows Explorer.  This will also copy the lib folder to your %appdata% directory.  These are annoyances that you'd have to do manually if you built from source, so for the sake of these tutorials we're going to assume you used the installer.

