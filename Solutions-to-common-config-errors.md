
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

If you get this very long error (full not shown, this is just a part of it):

![458164245-cae7730c-c0be-4570-b855-4c5f54538e03](https://github.com/user-attachments/assets/b33fa723-b278-4ed1-a5dc-d722123caddf)

It means that you entered either symbols/unknown characters or capital letters in the `collectible-name`, `plural-collectible-name`, or `players-group-cog-name`.

Here are screenshots below to show you how to enter them correctly. Keep in mind that these screenshots **apply for all three**, meaning that you need to follow the same rules for `collectible-name`, `plural-collectible-name`, and `players-group-cog-name`.

![Screenshot 2025-07-01 003713](https://github.com/user-attachments/assets/f8e0522f-c3c8-4ddd-8af3-ed074faebf98)

![Screenshot 2025-07-01 003759](https://github.com/user-attachments/assets/83e8abdc-d406-4442-aacf-a863ea91c617)

![Screenshot 2025-07-01 003841](https://github.com/user-attachments/assets/91f67462-f68d-4168-afa5-1c0752dddec8)

![Screenshot 2025-07-01 003926](https://github.com/user-attachments/assets/36072a8c-ecfb-4f1f-89af-4c962ba19ef1)

There is currently a PR [(#630)](https://github.com/Ballsdex-Team/BallsDex-DiscordBot/pull/630) on the official Ballsdex GitHub that will hopefully fix this collectible name issue so that I can remove it from this page.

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