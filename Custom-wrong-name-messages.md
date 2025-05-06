> [!IMPORTANT]  
> This tutorial is now archived because Ballsdex has made their own way to add custom wrong name messages. If you want to ditch this method of adding custom wrong name messages in favor of the official method, simply update your bot using `git pull` and then make sure to rebuild using `docker compose build`.

---

Some dexes even go as far to add their own custom wrong name messages, mainly [CarFigures engine](https://github.com/itsjruntime/CarFigures) based bots. In this tutorial, we will be learning how to add custom wrong name messages to our bot using Ballsdex.

# One custom wrong name message

1. Go to `ballsdex/packages/countryballs`

You will see the following files:

![image](https://github.com/user-attachments/assets/75401d43-9db4-4c54-9cce-1a924aef36c4)

2. Open `countryball.py` in your text editor and scroll down until you see this part (or go to line 82):

```py
        else:
            await interaction.followup.send(
                f"{interaction.user.mention} Wrong name!",
                allowed_mentions=discord.AllowedMentions(users=player.can_be_mentioned),
                ephemeral=False,
            )
```

3. Change `f"{interaction.user.mention} Wrong name!",` to anything of your choice.

> [!TIP]
> Let's say if I wanna change my wrong name message to say "Oops, that's not the right name, try again!", I will replace the line with
`f"{interaction.user.mention} Oops, that's not the right name, try again!",`

Once you replace the line, it should look like this:

```py
        else:
            await interaction.followup.send(
                f"{interaction.user.mention} Oops, that's not the right name, try again!",
                allowed_mentions=discord.AllowedMentions(users=player.can_be_mentioned),
                ephemeral=False,
            )
```

If you want the message to say what the player typed to get the wrong name, use `{self.name.value}`. An example is shown below:
```py
        else:
            await interaction.followup.send(
                f"{interaction.user.mention} Oops, that's not the right name, try again! You entered: `{self.name.value}`",
                allowed_mentions=discord.AllowedMentions(users=player.can_be_mentioned),
                ephemeral=False,
            )
```

4. Save the file by pressing `CTRL + S` on your keyboard or `File > Save` on your text editor, then close it.

5. Restart the bot using `docker compose restart`. Once it's back up, make sure the message works by using `/admin countryballs spawn` to spawn a ball.

> [!IMPORTANT]
> If you get `"An error occured when running the command. Contact support if this persists."`, you most likely didn't replace the line correctly. Check this by opening `countryball.py` and look for any errors you have possibly made trying to replace the line.


## Multiple wrong name messages

This section will be the same as adding multiple spawn messages in the [Custom spawn messages](https://github.com/ContestedWheel/Some-BD-Tutorials/wiki/Custom-spawn-messages#multiple-spawn-messages) tutorial.

1. In the `countryballs` folder, create a new Text Document.

![image](https://github.com/user-attachments/assets/caf37e6c-ad1e-424f-aa7f-34d36da737a2)

2. Name the file `wrongnames` and change .txt to .py

A popup will ask if you are sure you want to change the file extension. Click "Yes" on this popup.

![image](https://github.com/user-attachments/assets/d81c2387-89ba-498a-9657-55a970d7ac1f)

3. Open the new file using your text editor. then copy and paste the following below into the file: 

```py
wrongnamelist = [
    "Wow",
    "Hello",
    "The french",
]
```

> [!IMPORTANT]  
> If you want to add a new wrong name message, look at the gif I made below to help you. **Make sure you add a comma at the end of each wrong name message you add, or you will get an error.**


![spawn](https://github.com/user-attachments/assets/a3cdcedc-2b2e-4310-a86e-eff5142e7a1d)


4. Save the file by pressing `CTRL + S` on your keyboard or `File > Save` on your text editor, then close it.

5. Open `countryball.py` and import the wrong name message list by using this below:

```py
from ballsdex.packages.countryballs.wrongnames import wrongnamelist
```

It should look like this:
```py
from ballsdex.packages.countryballs.wrongnames import wrongnamelist
from ballsdex.settings import settings

if TYPE_CHECKING:
    from ballsdex.core.bot import BallsDexBot

log = logging.getLogger("ballsdex.packages.countryballs")
```

> [!NOTE]
> If you are using both custom spawn messages and custom wrong name messages, it will look like this instead:
```py
from ballsdex.packages.countryballs.spawnmsgs import spawnmsglist
from ballsdex.packages.countryballs.wrongnames import wrongnamelist
from ballsdex.settings import settings

if TYPE_CHECKING:
    from ballsdex.core.bot import BallsDexBot

log = logging.getLogger("ballsdex.packages.countryballs")
```

Then, scroll down to line 82 and replace `f"{interaction.user.mention} Wrong name!",` with `(f"{interaction.user.mention} " + (random.choice(wrongnamelist))),`

It should look like this:

```py
        else:
            await interaction.followup.send(
                (f"{interaction.user.mention} " + (random.choice(wrongnamelist))),
                allowed_mentions=discord.AllowedMentions(users=player.can_be_mentioned),
                ephemeral=False,
            )
```

6. Save the file by pressing `CTRL + S` on your keyboard or `File > Save` on your text editor, then close it.

7. Restart the bot using `docker compose restart`. Once it's back up, make sure the wrong name messages works by using `/admin countryballs spawn` to spawn a ball.

Yet again, thanks to [porcelainscars](https://github.com/porcelainscars) for coding the multiple spawn messages, I just edited it so that you could do the same whenever you get a wrong name.
