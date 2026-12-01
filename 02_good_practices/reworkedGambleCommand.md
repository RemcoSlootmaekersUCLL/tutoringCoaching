# Gamble Command in KuroBot v4.1.0

```py
    @commands.command(name="gamble")
    async def gamble(self, ctx, amount=None):
        user = ctx.author.name
        user_id = ctx.author.id

        if user in self.bot.gamble_cooldown.keys() and self.bot.gamble_cooldown[user] == 5:
            print(self.bot.gamble_cooldown.keys())
            await ctx.send(f"@{user} You can only use gamble 5 times per stream.")
            return

        if user_id not in self.bot.user_points or self.bot.user_points[user_id] == 0:
            await ctx.send(f"@{user} You don't have any points to gamble with! Send messages to gain points!")
            return

        try:
            amount = int(amount) # filter out text like 'ff' or '3k'
        except Exception:
            await ctx.send(f"@{user} Enter the number you want to gamble (text like '3k' won't be accepted)")
            return

        if not amount:
            await ctx.send(f"@{user} You didn't specify an amount. Usage: '!gamble <amount>'")
            return

        if amount < 0:
            await ctx.send(f"@{user} You tried gambling with a negative value? Take this: https://youtu.be/dQw4w9WgXcQ?si=l32ZYljZ4vhSA5hC")
            return

        if amount > self.bot.user_points[user_id]:
            await ctx.send(f"@{user} You cannot afford this gamble!")
            return

        if user in self.bot.gamble_cooldown.keys():
            self.bot.gamble_cooldown[user] += 1
        else:
            self.bot.gamble_cooldown[user] = 1

        self.bot.remove_points(user_id, user, amount)

        won = random.choice([0,1])

        if not won:
            await ctx.send(f"@{user} Sadge, you lost {amount} point{"" if amount == 1 else "s"}...")
            write_log(LOG_FILE, f"[INFO] - {user} lost {amount} point{"" if amount == 1 else "s"} by gambling.")
            return

        dice = random.choice([1, 2, 3, 4, 5, 6])
        dice_to_multiplier_mapping = {
            1: 0,
            2: 0.1,
            3: 0.2,
            4: 0.3,
            5: 0.4,
            6: 0.5
            }
        multiplier = dice_to_multiplier_mapping.get(dice)

        if multiplier == 0:
            self.bot.add_points(user_id, user, amount)
            await ctx.send(f"@{user} You didn't win, you didn't lose.. You got your {amount} point{"" if amount == 1 else "s"} back.")
            write_log(LOG_FILE, f"[INFO] - {user} gambled {amount} point{"" if amount == 1 else "s"} and broke even.")
        else:
            won_points = round(amount + (amount * multiplier)) if round(amount * multiplier) != 0 else amount + 1
            await ctx.send(f"@{user} Congrats, you won {won_points} point{"" if won_points == 1 else "s"}!")
            self.bot.add_points(user_id, user, won_points)
            write_log(LOG_FILE, f"[INFO] - {user} won {won_points} points by gambling {amount} points")
```
