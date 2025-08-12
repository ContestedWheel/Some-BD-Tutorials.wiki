
# Correct way to indent IDs

```yaml
  guild-ids:
    - 1125408494288379904
```

```yaml
  root-role-ids:
    - 1352765288529268833
```

```yaml
  admin-role-ids:
    - 1365417876223299584
```

Here is an example of incorrect indentation:


![image](https://github.com/user-attachments/assets/33484791-63f8-4d9c-843e-4adc4044f323)


# Collectible name error

A while ago, you used to get a long error about localization when filling out the config. This was because people were putting capital letters or spaces for `collectible-name`, `plural-collectible-name`, and/or `players-group-cog-name`. 

This has now been fixed in the official Ballsdex repo with a PR [(#630)](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/pull/630) and spaces for `collectible-name` and `plural-collectible-name` are now allowed.

<img width="618" height="259" alt="image" src="https://github.com/user-attachments/assets/addbec8c-c7e9-4f04-9227-21a10844d241" />

The bot will also automatically lowercase any capital letters you put in `collectible-name` and `plural-collectible-name`. However, keep in mind you **cannot put spaces or capital letters in `player-group-cog-name`** because Discord does not allow it.

In short, this error has been fixed by someone and we no longer need to worry about it. 

I will only keep this section here because the function is not released in a version yet and others are still stuck on old versions where this issue still occurs.

# Correct way to indent spawn messages

```yaml
  caught_msgs:
    - "{user} You caught **{ball}**!"
```

```yaml
  wrong_msgs:
    - "{user} Wrong name!"
```

```yaml
  caught_msgs:
    - "{user} You caught **{ball}**!"
```

```yaml
  spawn_msgs:
    - "A wild {collectible} appeared!"
```

```yaml
  slow_msgs:
    - "{user} Sorry, this {collectible} was caught already!"
```