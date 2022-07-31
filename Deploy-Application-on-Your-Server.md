# Deploy Application on Your Server

**Now Login to Server with your following Credential `{userName & password}` which you have already provided. You can simply login with your default Application `Remote Connection` for `Windows` and `Remmina` for `Linux`**

# Let's get start 

* Brows your directory -> `C: -> inetpub -> wwwroot` Create a `Folder` with name `cmisipd`
* Create `3` More `Folder` inside the directory `cmisipd` with `admin` , `api` and `web` this name
* `Copy` All Release files one by one which we have already publish in our projects path `bin\Release\net6.0\publish` and `Past` over the directory which we just now created  

![image](https://user-images.githubusercontent.com/92359442/182019579-f0cdfbb8-19f1-42a1-971b-0e831582878f.png)

# Configure Apps Connectivity 

**Configure ADMIN Apps**

* Open your `appsettings.json` file from `Admin` Apps & update database connection with your credential which you have already completed on `Configure Database` this part.

![image](https://user-images.githubusercontent.com/92359442/182021539-5de602a7-d4af-47df-9d96-6f3048389475.png)
  
**Configure API Apps**

* Open your `appsettings.json` file from `Api` Apps & update database connection with your credential which you have already completed on `Configure Database` this part.

![image](https://user-images.githubusercontent.com/92359442/182021601-fad6413e-4e4c-49c3-aeb0-da145c736e84.png)


**Configure WEB Apps**

* Open your `appsettings.json` file from `Web` Apps & update api connection `Base Url` with your `domain` name which is used for run `API` Applicaiton

![image](https://user-images.githubusercontent.com/92359442/182021728-bc05337a-a981-4db8-af68-1c8264a30270.png)




# Create Site In IIS Manager

* Open your `IIS Manager`  the Expand `Sites`

* To add new site `Right Click` on `Sites` -> `Add Website`

![image](https://user-images.githubusercontent.com/92359442/182019879-ab9289ea-e0e4-45f3-a1d9-8358e9da1d18.png)

* Enter Site Name -> `CMIS.ADMIN`
* Define Physical path -> `C:\inetpub\wwwroot\cmisipd\admin`
* Host Name  ->`admin-ipd.arcapps.org`

![image](https://user-images.githubusercontent.com/92359442/182020056-3c128228-dbef-4a44-8448-9b32a60f89ea.png)

* Click OK


* **Replicate Same Process for `API` And `Web` Apps** 
* Now you will get view like this on your `IIS Manager`

![image](https://user-images.githubusercontent.com/92359442/182021876-1325dff0-29ba-44eb-88d1-7dd9afaca4b5.png)


# Handel Error

If you got any kind of error that related on Deployment you can simply study on [this](https://www.c-sharpcorner.com/article/deploy-asp-net-core-to-iis-by-visual-studio/) article & try to figure it out.
