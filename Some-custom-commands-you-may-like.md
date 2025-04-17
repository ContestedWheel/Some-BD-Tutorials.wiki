In this page, I will show you some custom commands that I thought might be useful to people and how to implement them into your bot.

All of these commands will be in a folder in this repo called [custom-commands](https://github.com/ContestedWheel/Some-BD-Tutorials/tree/main/custom-commands), feel free to explore or download it.

# Adding a command

1. Open your bot folder and go to `ballsdex/packages/balls`. The directory should look like this:

![image](https://github.com/user-attachments/assets/04d9c924-ef7e-43d2-9d5a-5868706d8f5c)

2. Open `cog.py` in your text editor and scroll down to the very bottom.

3. Go to the [custom-commands](https://github.com/ContestedWheel/Some-BD-Tutorials/tree/main/custom-commands) folder in this repo and copy the command you want.

> [!TIP]
> If you want to use GamingAdlerHD's rarity command instead of Nixter's, copy the command in the `classic_rarity.py` file instead of `new_rarity.py`.

4. Follow the GIF below on how to add a new command:

![commands](https://github.com/user-attachments/assets/a581c727-16b5-47fd-abff-a961bf707f86)

5. Save your changes and restart the bot using `docker compose restart`. Once the bot is back up, a new command named `/balls rarity` should come up.

If the command doesn't show up, refresh your Discord by pressing `CTRL + R` on your keyboard (If you're on mobile, close the Discord app then open it again).

# Importing

Some commands need additional models to be imported so that they can work properly. Here is how to do it:

1. Open `cog.py` in the `balls` folder.

2. Look for the line below:
```py
from ballsdex.core.models import BallInstance, DonationPolicy, Player, Trade, TradeObject, balls
```

3. Add a comma at the end of "balls" then type what you want to import. For example, if I wanted to import "Ball", I would do this:
```py
from ballsdex.core.models import BallInstance, DonationPolicy, Player, Trade, TradeObject, balls, Ball
```

# Rarity command

There are two variants of this command. One is made by [GamingAdlerHD](https://github.com/GamingadlerHD/) and the other is made by [Nixter](https://github.com/itsjruntime/). You don't need to have both, you can choose which one you want.

Here is what GamingAdlerHD's rarity command looks like:

![image](https://github.com/user-attachments/assets/56548320-820a-451b-bcba-ef79c0c79a40)

Here is what Nixter's rarity command looks like:

![image](https://github.com/user-attachments/assets/62e7430a-c204-446f-9215-b0c6d3db76e4)


# Inspect command

> [!IMPORTANT]  
> In order for this command to work properly, you will need to import "Ball" into the code. [Click here for a quick tutorial on how to import](https://github.com/ContestedWheel/Some-BD-Tutorials/wiki/Some-custom-commands-you-may-like#importing)

This command is made by [Nixter](https://github.com/itsjruntime/) and allows you to view information of a ball without having the ball itself.

![image](https://github.com/user-attachments/assets/cae76556-c869-4790-97ac-662f89087cc4)

This command can be found in the `inspect.py` file and will show up as `/balls inspect`.

# Leaderboard command

This command is made by [wascertified](https://codeberg.org/wascertified) and gives a list of the top 10 players with the most balls.


![image](https://github.com/user-attachments/assets/1722650e-bdd3-41f7-8289-94109f8962fe)


This command can be found in the `leaderboard.py` file and will show up as `/balls leaderboard`.