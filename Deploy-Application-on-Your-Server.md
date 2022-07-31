# Deploy Application on Your Server

**Now Login to Server with your following Credential `{userName & password}` which you have already provided. You can simply login with your default Application `Remote Connection` for `Windows` and `Remmina` for `Linux`**

# Let's get start 

* Brows your directory -> `C: -> inetpub -> wwwroot` Create a `Folder` with name `cmisipd`
* Create `3` More `Folder` inside the directory `cmisipd` with `admin` , `api` and `web` this name
* `Copy` All Release files one by one which we have already publish in our projects path `bin\Release\net6.0\publish` and `Past` over the directory which we just now created  

![image](https://user-images.githubusercontent.com/92359442/182019579-f0cdfbb8-19f1-42a1-971b-0e831582878f.png)

# Create Site In IIS Manager

* Open your `IIS Manager`  the Expand `Sites`

* To add new site `Right Click` on `Sites` -> `Add Website`

![image](https://user-images.githubusercontent.com/92359442/182019879-ab9289ea-e0e4-45f3-a1d9-8358e9da1d18.png)

* Enter Site Name -> `CMIS.ADMIN`
* Define Physical path -> `C:\inetpub\wwwroot\cmisipd\admin`
* Host Name  ->`admin-ipd.arcapps.org`

![image](https://user-images.githubusercontent.com/92359442/182020056-3c128228-dbef-4a44-8448-9b32a60f89ea.png)

* Click OK

