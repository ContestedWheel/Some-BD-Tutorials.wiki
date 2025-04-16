**!! DISCLAIMER: THIS IS NOT REMOVING HP AND ATTACK FROM THE CODE, THIS IS REMOVING ANY MENTION OF IT IN THE BOT. !!**

Have you seen dexes that have no mention of HP and attack and only show ball ID and wonder how you could do it? In this tutorial, we will be removing any mention of HP and attack in our bot.

We have plenty of files to edit, so let's break them down by location in your bot folder.

> [!CAUTION]
> If you edit or remove **any** of the files incorrectly, you might have a complicated error. I will show as many examples here to not let you do so.

# core: models.py

Inside the core folder `(ballsdex/core)` you will be opening `models.py`

Inside `models.py`, you will be scrolling down to line 320 in which you will see this:

```py
    ) -> str:
        text = self.to_string(bot, is_trade=is_trade)
        if not short:
            text += f" ATK:{self.attack_bonus:+d}% HP:{self.health_bonus:+d}%"
```

Remove the part that says `ATK:{self.attack_bonus:+d}% HP:{self.health_bonus:+d}%`

It should look like this:

```py
    ) -> str:
        text = self.to_string(bot, is_trade=is_trade)
        if not short:
            text += f" "
```

> [!WARNING]  
> Make sure you leave a blank space as seen above, or the bot will give an error. If you are afraid of accidentally not leaving the space blank, just simple copy and paste the `text += f" "` part.

The last part to go to in this file is line 374. It should look like this:

```py
        content = (
            f"ID: `#{self.pk:0X}`\n"
            f"Caught on {format_dt(self.catch_date)} ({format_dt(self.catch_date, style='R')}).\n"
            f"{trade_content}\n"
            f"ATK: {self.attack} ({self.attack_bonus:+d}%)\n"
            f"HP: {self.health} ({self.health_bonus:+d}%)"
        )
```

Remove the last two, that being `f"ATK: {self.attack} ({self.attack_bonus:+d}%)\n"` and `f"HP: {self.health} ({self.health_bonus:+d}%)"`
This will remove any mention of HP and attack from the `/balls info` command.