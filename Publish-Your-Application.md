# Publish Your Application

There are `Six` type of publications available on `Visual Studio`. We will go with `Folder` base publications then we will update published folder on our Server. 

**To Published the Application Open your `Project` with `Visual Studio.` And follow all of step carefully `Note :` { If you missed anything you will be unable to deploy the application or you will got an Error!}** 

# Release Application for Production

* Right-click on the project in `Solution Explorer` and select `Publish.`
* In the `Pick a publish target` dialog, select the `Folder` publish option.
* Set the `Folder` or `File Share path.`
> * If you created a folder for the IIS site that's available on the development machine as a network share, provide the path to the share. The current user must have write access to publish to the share.
> * If you're unable to deploy directly to the IIS site folder on the IIS server, publish to a folder on removable media and physically move the published app to the IIS site folder on the server, which is the site's `Physical path` in IIS Manager. Move the contents of the `bin/Release/{TARGET FRAMEWORK}/publish` folder to the IIS site folder on the server, which is the site's Physical path in IIS Manager.
* Select the `Publish` button.

# Follow This Screen Shots One By One 

* Step One

![image](https://user-images.githubusercontent.com/92359442/182016889-5b12d895-52cd-4f09-aee8-be440b48d8d4.png)

* Step Two

![image](https://user-images.githubusercontent.com/92359442/182016920-12d0d10e-2ee2-49c7-a4fb-f7775d1e1c0e.png)

* Step Three

![image](https://user-images.githubusercontent.com/92359442/182016929-4cb8764d-33c5-4a20-b848-71d3d91c6068.png)

* Step Four 

![image](https://user-images.githubusercontent.com/92359442/182016966-68248644-233c-4468-8897-704e83ca0430.png)

* Step Five 

![image](https://user-images.githubusercontent.com/106147860/221408057-5a4c37a4-3483-4c80-8875-118ef82a1fc8.png)

# Handel Error

If you got any kind of error that related to Application `Publish` you can simply study on [this](https://docs.microsoft.com/en-us/aspnet/core/tutorials/publish-to-iis?view=aspnetcore-6.0&tabs=visual-studio) article & try to figure it out.