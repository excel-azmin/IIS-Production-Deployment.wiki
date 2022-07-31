# Configure Database

* Open your `SSMS`

* Brows `Security` -> `Login` -> `sa` then Right Click on `sa` go to `Properties` 

![image](https://user-images.githubusercontent.com/92359442/182020249-cec48cc1-92ad-4553-88c8-1ec50e1c2cea.png)

* Then Go to `General` & update with your password 

* Click `Status` and Enable `Login` then Click `Ok`

![image](https://user-images.githubusercontent.com/92359442/182020373-a24ceddd-29d5-498d-b976-2ddcb3d594d7.png)

* Now Restart the Connection `Right Click Over the Connection` -> `Restart`

![image](https://user-images.githubusercontent.com/92359442/182020430-dc2f03fc-2755-444b-b3a4-8ae6e48276c1.png)

* Once Restart Complete we have to enable `Security Login` 

* To Enable the `ecurity Login `Right Click Over the Connection` And go to-> `Properties` -> `Security` then select `Successfully Logins Only` Press `OK`

![image](https://user-images.githubusercontent.com/92359442/182020559-098cde52-bafd-47fa-9070-f2657f1b4a33.png)

* And again Restart the Connection `Right Click Over the Connection` -> `Restart`

* Once Restart is Completed then Login your `Database` for `Cross Validation` with user name `sa` and `password` what you have already provided.

![image](https://user-images.githubusercontent.com/92359442/182020643-abcb9b8d-abab-4b14-ba89-a1758697e208.png)


# Restore Database

* Copy your Database and past it on a Directory called `db`
* Restore the Database from your `SSMS` 
* Select `Database` and `Right Click` On it then -> `Restore Database`

![image](https://user-images.githubusercontent.com/92359442/182020811-dcb89ed9-125e-4c16-aa0b-082b67ec4c98.png)

* Click `Device` -> `Add` -> `Select Path -> C:\DB\CMIS.IPD` and select your `CMIS.IPD.bak` file. Make sure to your database should be `.bak` extension. 

![image](https://user-images.githubusercontent.com/92359442/182020903-617d042e-9312-48e4-a111-b7deb1513288.png)

* Now Your Database is Restore Successfully 

![image](https://user-images.githubusercontent.com/92359442/182021178-a45e15d8-50a5-4e8d-9ed2-fee373e09397.png)

* If you have more Database Simply follow this documentation to restore all of the database

**Our Database Configuration Part is Completed** 

# Handel Error

If you got any kind of error that related on `SSMS` Configuration you can simply study on [this](https://www.dundas.com/support/learning/documentation/installation/how-to-enable-sql-server-authentication) article & try to figure it out.



 
