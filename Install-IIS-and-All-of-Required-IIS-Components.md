# Install IIS and All of Required IIS Components

We are going to deploy our application on IIS Server Right! did you know what is IIS??  or IIS Server? Don't worry! you just go with continue reading.. you will be know all of necessary thing what you have to know deploy the Applications properly.  

# What is IIS?

In this post, we’re going to take a close look at IIS (Internet Information Services). We’ll look at what it does and how it works. You’ll learn how to enable it on Windows. And after we’ve established a baseline with managing IIS using the GUI, you’ll see how to work with it using the CLI. Let’s get started!


# What Is an IIS Web Server?

An IIS web server runs on the Microsoft .NET platform on the Windows OS. While it’s possible to run IIS on Linux and Macs using Mono, it’s not recommended and will likely be unstable. (There are other options, which I’ll present later). It’s versatile and stable, and it’s been widely used in production for many years. Version 10 is the most current. Once it’s installed you’ll see this welcome page in your browser. “Tervetuloa!”

![image](https://user-images.githubusercontent.com/92359442/182014248-db21e713-7695-4c99-8360-aed00676536d.png)

But before we dig into the nitty-gritty of IIS, let’s start by defining a web server in a general sense

# What Is a Web Server?

The internet is good. And the internet cannot exist without web servers. But what exactly is a web server? Let’s define that in the abstract so we can have some context for how IIS fills this role.

A web server is a process for hosting web applications. The web server allows an application to process messages that arrive through specific TCP ports (by default). For example, the default port for HTTP traffic is 80, and the one for HTTPS is 443.

When you visit a website in your browser, you don’t typically specify the port number unless the web server is configured to receive traffic on ports other than the default. Visiting http://www.example.com will send your request to port 80 implicitly. You could specify the port number if you’d like http://www.example.com:80, and https://www.example.com:443 for TLS (Transport Layer Security).

Assuming the default configuration and TLS is configured for your web application, the web server will receive all inbound traffic to ports 80 and 443. What the web server does with the traffic from there depends. There are countless options for how the web server can process those requests.

**I how now you are good to go.** 

# Let's start

* **Open Web Server from your Window tab.**

* **Click `Manage` -> `Add Roles and Features`**

![Screenshot from 2022-07-24 13-23-10](https://user-images.githubusercontent.com/92359442/182014465-b5be5a20-377d-4f5c-80c3-00dd0ca2c12a.png)

* **Now You will get something like that** 

![Screenshot from 2022-07-31 13-15-48](https://user-images.githubusercontent.com/92359442/182014677-8f914e6c-746d-432d-813f-1939ccfc5e9a.png)

* **Continue with `next` and `next` we will add Server Role**

* **`Server Role` -> Select `Web Server (IIS)` Select this and go with `next`**

![Screenshot from 2022-07-31 13-14-04](https://user-images.githubusercontent.com/92359442/182014830-7dfff657-94b0-47bc-a13d-0ece1f486500.png)

* **`Feature` -> Select `.NET Framework 3.5 Features`, `.NET Framework 4.6 Features`**

![Screenshot from 2022-07-31 13-15-10](https://user-images.githubusercontent.com/92359442/182014835-1e53cb17-e13c-4774-8372-98904a3fd19a.png)

* **Then Continue with `next` and wait until all of necessary tools & features installed successfully.**


# Handel Error 

If you got any kind of error that related on IIS Server Configuration you can simply study on [this](https://enterprise.arcgis.com/en/web-adaptor/latest/install/iis/enable-iis-10-components-server.htm) article & try to figure it out. 





