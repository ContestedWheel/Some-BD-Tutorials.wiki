Third party packages are packages that are not officially in Ballsdex and instead created by the community. Most common examples of third party packages are boss or battle. We will learn how to add them to our bot in this tutorial.

> [!IMPORTANT]  
> As third party packages are not official and are made by the community, any errors relating to a package either leads to outdated code or editing something incorrectly. **Do not** go to the #help channel in the Ballsdex Developers server if you have an error with a package. Go to the #coding channel and put your issue there instead.

> [!IMPORTANT]  
> There might be extra steps you will need to do for some packages before it could work properly. This could range from changing lines in the code to adding new things in the code. Read the page of the package you are downloading to look for any extra steps you may have missed.

# Installing third party packages for version 2.22.0 and above

1. Find a package you want. I will be using [this battle package](https://github.com/XEN486/BallsDex-Packages/tree/main/packages/battle) as an example.

2. Copy the URL of the package repo.

![image](https://github.com/user-attachments/assets/62330ef4-c153-4ccf-aae2-ed3246928143)

> [!TIP]
> If you want only one package from the repo, click on the package folder and then copy the URL. It should look like this:

![image](https://github.com/user-attachments/assets/e8b17a8e-67ff-4ab3-b0d9-cfefd24df3e0)


2. Go to the [Download Directory](https://download-directory.github.io/) site, a tool used for downloading GitHub directories.

3. Paste the link you just copied into the site, it should look like this:

![image](https://github.com/user-attachments/assets/f1ff529b-4169-44ca-8058-9947267fa245)

4. Press ENTER, a download prompt will appear. Save the file where it is most convenient for you.

5. Unzip the file you got from the Download Directory, **but do not touch it yet!**

5. Open your bot folder, then go to `ballsdex/packages`. There should be multiple folders inside the directory.

![image](https://github.com/user-attachments/assets/cec4dc6b-b5e0-426a-8c1a-743dc43f0618)

6. Create a new folder and name it the package you are downloading. For example, if I downloaded the battle package, I would call the folder `battle`.

![image](https://github.com/user-attachments/assets/f36dbee8-f2ac-44af-a532-b18004319fca)

7. Drag all the files from the unzipped file inside the `battle` folder. Your `battle` folder should look like this now:

![image](https://github.com/user-attachments/assets/9c59b013-7214-4e15-af8c-92d0ba9d7b23)

8. Open your `config.yml` and scroll down to where it says `packages`.

![image](https://github.com/user-attachments/assets/20112a64-0d57-4f4b-9d3e-792d5606f1e7)

9. Add `ballsdex.packages.packagenamehere`. Replace "packagenamehere" with the name of the package folder you added. For example, if my folder was named `battle`, I would put `ballsdex.packages.battle`.

![image](https://github.com/user-attachments/assets/6bccb27c-f12c-47b1-af46-d2cebd41686b)

10. Save your changes, then restart your bot using `docker compose restart`. 

When the bot goes back up, new commands from the package you added should appear. If they don't, refresh your Discord by pressing `CTRL + R` on your keyboard (If you're on mobile, close the Discord app then open it again).

# Installing third party packages for version 2.21.0 and below

Do steps 1 to 7 above, then follow this below:

1. Go to your `core` folder, then open the `bot.py` in your text editor.

2. Go to line 49, or look for this below:
```py
PACKAGES = ["config", "players", "countryballs", "info", "admin", "trade", "balls"]
```

3. Add the name of the package folder you made into the list of packages. It should look like this (using the battle package as an example):
```py
PACKAGES = ["config", "players", "countryballs", "info", "admin", "trade", "balls", "battle"]
```

4. Save your changes, then restart your bot using `docker compose restart`. 