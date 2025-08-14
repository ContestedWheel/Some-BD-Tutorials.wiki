> [!IMPORTANT]  
> This tutorial is now archived because Ballsdex has made their own way to change the duration of spawning. If you want to ditch this method of changing the spawn duration in favor of the official method, simply update your bot using `git pull` and then make sure to rebuild using `docker compose build`.

---

After seeing it so many times, I decided to make a proper tutorial for changing spawn duration. Now you can send this to your friends or anyone else who is curious on how to do this!

> [!TIP]
> You do not need to do both methods in order for this to work.

# Method 1: SPAWN_CHANCE_RANGE

1. Open your bot in File Explorer and go to `ballsdex/packages/countryballs`

The directory that you are in now should look like this:

<img width="733" height="183" alt="image" src="https://github.com/user-attachments/assets/fc71b1e3-88e0-49ba-87e8-f55b3baf766f" />

2. Open the `spawn.py` file in your text editor of choice.

At the very beginning of the file, you will see this:
```py
SPAWN_CHANCE_RANGE = (40, 55)
```

3. Change the 2 numbers to zero, so that it will look like this:
```py
SPAWN_CHANCE_RANGE = (0, 0)
```
This will set the spawn duration to 10 minutes.

> [!TIP]
> These 2 numbers are a counter, and once the counter hits 0 it will spawn a ball. SPAWN_CHANCE_RANGE determines the range that the counter can start at. 40 messages is the minimum while 55 messages is the maximum. 

4. Save your changes once you are done, and restart using `docker compose restart`. Once your bot is back up, test your new spawn duration.

# Method 2: delta_t

1. Open your bot in File Explorer and go to `ballsdex/packages/countryballs`

The directory that you are in now should look like this:

<img width="733" height="183" alt="image" src="https://github.com/user-attachments/assets/fc71b1e3-88e0-49ba-87e8-f55b3baf766f" />

2. Open the `spawn.py` file in your text editor of choice.

3. Go to line 182, it should look like this:
```py
        # at this point, the goal is reached
        if delta_t < 600:
            # wait for at least 10 minutes before spawning
            return False
```

4. Change 600 to the amount of seconds you want. For example, if you want the bot to spawn every 5 minutes, change it to 300.

> [!TIP]
> If you are still unsure what to put here, I suggest you look up "X minutes to seconds" (replace X with the amount of minutes you would like) and put the amount of seconds that comes up. Otherwise, use this [online minutes to seconds converter](https://www.unitconverters.net/time/minutes-to-seconds.htm)

5. Save your changes once you are done, and restart using `docker compose restart`. Once your bot is back up, test your new spawn duration.