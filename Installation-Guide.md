_Wiki Contents:_
>  [Bot Creation](#1-bot-creation)<br>
>  ‎ ‎‎ ‎ [1.1‎ - Create Discord Application](#11-create-discord-application)<br>
>  ‎ ‎‎ ‎ [1.2‎ - Create a Discord bot inside of the Discord application](#12-create-a-discord-bot-inside-of-the-discord-application)<br>
>  ‎ ‎‎ ‎ [1.3‎ - Obtaining a Discord Bot token](#13-obtaining-a-discord-bot-token)<br>
>  ‎ ‎‎ ‎ [1.4‎ - Enable Privileged Gateway Intents in your Discord Bot](#14-enable-privileged-gateway-intents-in-your-discord-bot)<br>
>  ‎ ‎‎ ‎ [1.5 - Invite your Discord bot to your server](#15-invite-your-discord-bot-to-your-server)<br><br>
>  [IntelX API](#2-intelx-api)<br>
>  ‎ ‎‎ ‎ [2.1‎ - IntelX Account Registration](#21-intelx-account-registration)<br>
>  ‎ ‎‎ ‎ [2.2‎ - Obtaining IntelX API key](#22-obtaining-intelx-api-key)<br><br>
>  [Bot Installation](#3-bot-installation)<br>
>  ‎ ‎‎ ‎ [3.1 - Forking repository](#31-forking-repository)<br>
>  ‎ ‎‎ ‎ [3.2 - Breachcord installation](#32-breachcord-installation)<br>
>  ‎ ‎‎ ‎ [3.3 - Breachcord configuration](#33-breachcord-configuration)<br><br>
>  [Useful Information](#useful-information)<br>
<br>

Proper installation of *Breachcord* requires a valid Python installation (**3.10+** or **higher**) and a **Discord account**.

# 1.) Bot Creation
Before installing *Breachcord*, we need to prepare the **Discord Bot** you plan to use with Breachcord.

### 1.1) Create Discord Application
First, we need to create a Discord application in the [Discord Developer Portal](https://discord.com/developers/applications).
***
![Create a new application](https://i.imgur.com/mF3JbSC.png)

### 1.2) Create a Discord bot inside of the Discord application
To continue, we need to create a Discord bot in your Discord application *to obtain a Discord Bot token*.
***
![Create a Discord Bot](https://i.imgur.com/PP1TzRB.png)

### 1.3) Obtaining a Discord Bot token
Lastly, click on **Reset Token** button, save your Discord Bot token somewhere safe, and **NEVER SHARE IT** with anyone.
***
![Reset Token for Discord Bot](https://github.com/user-attachments/assets/239ccc10-f53e-4558-82a5-8a4be614e6b4)

### 1.4) Enable Privileged Gateway Intents in your Discord Bot
To make sure that your bot works flawlessly, you need to enable **Presence Intent**, **Server Members Intent**, **Message Content Intent**. 
<br> You can do this on your Discord Application _Bot_ tab in the [Discord Developer Portal](https://discord.com/developers/applications).
***
![Enable Enable Message Content Intent](https://i.imgur.com/ck4Y1Pt.png)

### 1.5) Invite your Discord bot to your server
To interact with your Discord bot, you need to invite it to your Discord server.
<br>You can generate the [invite link here](https://discordapi.com/permissions.html).
<br><br>
To keep things simple, in this example I selected **Administrator Permissions (8)** (*=that will allow the Discord Bot to do everything*).
***
![Discord Bot Invite Link](https://i.imgur.com/Ck3jhHk.png)
<br><br><br>

# 2.) IntelX API
Breachcord relies on the IntelX API to fetch results, so you'll need an **IntelX API key** to **use it**. 
<br> If you **already have** an IntelX account / API key, you can skip this step.

### 2.1) IntelX Account Registration
To register your account, [click here](https://intelx.io/signup), and complete all of the steps needed.
<br> Next step will be to **verify your email address**, and after that [login to IntelX](https://intelx.io/login).
***
![Register IntelX Account](https://i.imgur.com/CnbrtEa.png)

### 2.2) Obtaining IntelX API key
To obtain your IntelX API key, head over to [Developer tab](https://intelx.io/account?tab=developer) in the Account section.
<br> You should see your API key (in a UUID format *00000000-0000-0000-0000-000000000000*). 

<br> You should also see your API endpoint (referred to as `URL`).
<br> For the **Free subscriptions**, the endpoint is usually `free.intelx.io`, but it may be different for other plans.

Save both your **API key** and **API endpoint url**.
***
![Obtaining IntelX API key](https://i.imgur.com/89qTiA5.png)
<br><br><br>

# 3.) Bot Installation
To install **Breachcord**, you will have to **fork the repository locally** & **install the bot**.

### 3.1) Forking repository
There are several ways to fork a repository:
***
_1 - Downloading the forked repository as ZIP_
***
![Downloading the forked repository as ZIP](https://i.imgur.com/rWYtC50.png)
***
[_2 - Forking the repository using GIT_](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#cloning-your-forked-repository)
***
![Forking repository using git](https://i.imgur.com/8qrrtYn.png)

### 3.2) Breachcord installation
To install Breachcord on your machine, run the *start.py* script (`python start.py`).<br>
You can choose between **Automatic Installation** and **Manual Installation**. <br><br>
In this guide, we will use the **Automatic Installation** option because it is simplier.
***
![Selection between installation types](https://i.imgur.com/6l5wwJf.png)
***
After running the *start.py* script, all of the required python libraries will be *installed/upgraded*.<br>
After a **successful** installation, a `.install-lock` file will be created. If you want to reinstall **Breachcord**, delete this file.<br><br>
![Automatic installation completed](https://i.imgur.com/JQuJUUZ.png)

### 3.3) Breachcord configuration
After successfully installing Breachcord, open the `.env` file, which was created after the installation of Breachcord. 
<br> Here you will need to configure your *Discord Bot Token*, *IntelX Endpoint URL*, *IntelX Token*, *Bot Name*, and any other customization features that Breachcord provides.
<br><br> **Please be aware**, that `INTELX_PORTAL` consists of `ENDPOINT URL`(obtained from [2.2](#22-obtaining-intelx-api-key)) followed by the path `/intelligent/search`. See the example below for reference when using the _Free subscription_.

<br> Below here is a *example configuration file*:

![Example Configuration](https://i.imgur.com/8l2vssp.png)
***
And finally, start your bot by running again the `start.py` script:<br>

![Bot running output](https://i.imgur.com/Xvj37HV.png)
<br><br><br>

# Useful Information
- You can find the official **IntelX API** [documentation here](https://github.com/IntelligenceX/SDK/blob/master/Intelligence%20X%20API.pdf)

### Common Errors and Fixes
- In case of `requests.exceptions.ConnectionError` while running a search, your **IP address** may be **blocked**, and requests to IntelX are **not going** through.
<br> **Possible Fix**: *Change your IP address (either by VPN or PROXY), or contact [IntelX directly](https://intelx.io/contact).*