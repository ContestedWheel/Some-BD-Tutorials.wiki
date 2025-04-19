**!! DISCLAIMER: THIS IS NOT REMOVING HP AND ATTACK FROM THE CODE, THIS IS REMOVING ANY MENTION OF IT IN THE BOT. !!**

Have you seen dexes that have no mention of HP and attack and only show ball ID and wonder how you could do it? In this tutorial, we will be removing any mention of HP and attack in our bot.

We have plenty of files to edit, so let's break them down by location in your bot folder.

> [!CAUTION]
> If you edit **any** of the files incorrectly, you might have a complicated error. I will show as many examples here to not let you do so.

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
> Make sure you leave a blank space as seen above, or the bot will give an error. If you are afraid of accidentally not leaving the space blank, just copy and paste the `text += f" "` part.

This will remove the HP and attack parts when selecting a ball.

Difference can be seen below:

![before2](https://github.com/user-attachments/assets/1e4ea210-fffb-4483-abcf-227571f7585b)
![after2](https://github.com/user-attachments/assets/4bd8b9f4-5698-4fc3-b48d-15dbfbb0de15)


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

This will remove the text showing how much HP and attack the ball has when you do `/balls info`. Difference can be seen below:

![before](https://github.com/user-attachments/assets/8caa7bff-2d56-401c-845b-2c144ebc7b2f)

![after](https://github.com/user-attachments/assets/9155ca47-f9d9-4893-acea-3dfa6172093c)

> [!NOTE]  
> **Make sure to save your changes!**

# image_generator: image_gen.py

This file will be located in the `image_generator` folder.

Remove this line in the file:
```py
stats_font = ImageFont.truetype(str(SOURCES_PATH / "Bobby Jones Soft.otf"), 130)
```

This will remove the stats font from being used when generating a card image.

Then, scroll down to line 100. You will see this:
```py
    for i, line in enumerate(textwrap.wrap(ball.capacity_description, width=32)):
        draw.text(
            (60, 1100 + 100 * len(cap_name) + 80 * i),
            line,
            font=capacity_description_font,
            stroke_width=1,
            stroke_fill=(0, 0, 0, 255),
        )

    draw.text(
        (320, 1670),
        str(ball_instance.health),
        font=stats_font,
        fill=ball_health,
        stroke_width=1,
        stroke_fill=(0, 0, 0, 255),
    )
    draw.text(
        (1120, 1670),
        str(ball_instance.attack),
        font=stats_font,
        fill=(252, 194, 76, 255),
        stroke_width=1,
        stroke_fill=(0, 0, 0, 255),
        anchor="ra",
    )
```

Remove the last two `draw.text`, it will make it so that HP and attack numbers do not appear when generating a card image.

> [!TIP]
> Doing this will not remove the HP and attack icons, you will have to edit the card image you are using in an image editing program to hide the icons (a good free one is [PhotoPea](https://www.photopea.com/)).

Once you remove them, it will look like this:

![image](https://github.com/user-attachments/assets/1ac2d747-7724-4d9f-bec5-a9298324e9e5)

> [!NOTE]  
> **Make sure to save your changes!**

# packages: balls

Moving from the core folder and going on to the packages, our first edit will be located in the `balls` folder.

The file we will be editing is `countryballs_paginator.py`.

Open the file, and scroll down to line 41. It will look like this:
```py
                    description=(
                        f"ATK: {ball.attack}({ball.attack_bonus:+d}%) "
                        f"• HP: {ball.health}({ball.health_bonus:+d}%) • "
                        f"{ball.catch_date.strftime('%Y/%m/%d | %H:%M')}"
                    ),
                    emoji=emoji,
                    value=f"{ball.pk}",
```

Remove the first two entries, that being `f"ATK: {ball.attack}({ball.attack_bonus:+d}%) "` and `f"• HP: {ball.health}({ball.health_bonus:+d}%) • "`

It should look like this:
```py
                    description=(
                        f"{ball.catch_date.strftime('%Y/%m/%d | %H:%M')}"
                    ),
                    emoji=emoji,
                    value=f"{ball.pk}",
```

Doing this will remove HP and attack when doing `/balls list`, difference can be seen below:

![before3](https://github.com/user-attachments/assets/76bd805b-e14d-4599-8ff2-5a9e45cb71dd)
![after3](https://github.com/user-attachments/assets/d03327b9-5908-48b5-8ea1-6e9cc9f4c057)

Now open `cog.py` and scroll down to line 612. It will look like this:
```py
        cb_txt = (
            countryball.description(short=True, include_emoji=True, bot=self.bot, is_trade=True)
            + f" (`{countryball.attack_bonus:+}%/{countryball.health_bonus:+}%`)"
        )
```

Remove the part that says `(`{countryball.attack_bonus:+}%/{countryball.health_bonus:+}%`)`

It should look like this:
```py
        cb_txt = (
            countryball.description(short=True, include_emoji=True, bot=self.bot, is_trade=True)
            + f" "
        )
```


> [!WARNING]  
> Make sure you leave a blank space as seen above, or the bot will give an error. If you are afraid of accidentally not leaving the space blank, just copy and paste the `+ f" "` part.


> [!NOTE]  
> **Make sure to save your changes!**

# packages: countryballs

Open `countryball.py` and scroll down all the way to the end. You will see this:
```py
        return (
            f"You caught **{self.name}!** "
            f"`(#{ball.pk:0X}, {ball.attack_bonus:+}%/{ball.health_bonus:+}%)`\n\n{text}"
        )
```

Remove `{ball.attack_bonus:+}%/{ball.health_bonus:+}%`. It will look like this:
```py
        return (
            f"You caught **{self.name}!** "
            f"`(#{ball.pk:0X})`\n\n{text}"
        )
```

This will remove mentions of HP and attack when catching a ball, it will only show what ID you got.

Difference can be seen below:

![before4](https://github.com/user-attachments/assets/29ac4a72-cf2e-42b4-9dec-42c3e150deff)

![after4](https://github.com/user-attachments/assets/5fc06727-1971-45f8-a876-669eaba2d8e0)

> [!NOTE]  
> **Make sure to save your changes!**

# packages: trade

This will be the last edit we will be doing.

Open `menu.py` and go to line 457. It will look like this:
```py
                discord.SelectOption(
                    label=f"{favorite}{special}#{ball.pk:0X} {ball.countryball.country}",
                    description=f"ATK: {ball.attack_bonus:+d}% • HP: {ball.health_bonus:+d}% • "
                    f"Caught on {ball.catch_date.strftime('%d/%m/%y %H:%M')}",
                    emoji=emoji,
                    value=f"{ball.pk}",
                    default=ball in self.balls_selected,
                )
            )
```

Remove the part that says `f"ATK: {ball.attack_bonus:+d}% • HP: {ball.health_bonus:+d}% • "`

It should look like this:
```py
                discord.SelectOption(
                    label=f"{favorite}{special}#{ball.pk:0X} {ball.countryball.country}",
                    description=f" "
                    f"Caught on {ball.catch_date.strftime('%d/%m/%y %H:%M')}",
                    emoji=emoji,
                    value=f"{ball.pk}",
                    default=ball in self.balls_selected,
                )
            )
```

> [!WARNING]  
> Make sure you leave a blank space as seen above, or the bot will give an error. If you are afraid of accidentally not leaving the space blank, just copy and paste the `description=f" "` part.

This will remove HP and attack being shown during trades.

> [!NOTE]  
> **Make sure to save your changes!**

Once you edit all the files and save your changes, restart your bot using `docker compose restart` and if you edited everything correctly, everything should work and show correctly!