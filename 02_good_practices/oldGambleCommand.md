# Gamble Command in KuroBot v4.0.0

```py
    @commands.command(name="gamble")
    async def gamble(self, ctx, amount=None):
        user = ctx.author.name
        user_id = ctx.author.id

        if not amount:
            amount = 0

        try:
            amount = int(amount)
        except Exception:
            await ctx.send(f"@{user} Enter the number you want to gamble (text like '3k' won't be accepted)")
            return

        if user in self.bot.gamble_cooldown.keys() and self.bot.gamble_cooldown[user] == 5:
            await ctx.send(f"@{user} You can only use gamble 5 times per stream.")
            return

        if amount < 0:
            await ctx.send(f"@{user} You tried gambling with a negative value? Take this: https://youtu.be/dQw4w9WgXcQ?si=l32ZYljZ4vhSA5hC")
            return

        if amount == 0:
            await ctx.send(f"@{user} You didn't specify an amount. Usage: '!gamble <amount>'")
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
        if won:
            dice = random.choice([1, 2, 3, 4, 5, 6]) # roll a dice 1-6
            dice_mapping = {1: 1, 2: 1.1, 3: 1.2, 4: 1.3, 5: 1.4, 6: 1.5} # multiplier mapping
            multiplier = dice_mapping.get(dice)

            match round(multiplier - 1, 1):
                case 0:
                    self.bot.add_points(user_id, user, amount)
                    await ctx.send(f"@{user} You didn't win, you didn't lose.. You got your {amount} points back.")
                    write_log(LOG_FILE, f"[INFO] - {user} gambled {amount} points and broke even.")
                case _:
                    won_points = round(amount * multiplier) if amount * multiplier != 0 else 1
                    await ctx.send(f"@{user} Congrats, you won {won_points} point{"" if won_points == 1 else "s"}!")
                    self.bot.add_points(user_id, user, won_points)
                    write_log(LOG_FILE, f"[INFO] - {user} won {won_points} points by gambling {amount} points")
        else:
            await ctx.send(f"@{user} Sadge, you lost {amount} points...")
            write_log(LOG_FILE, f"[INFO] - {user} lost {amount} points by gambling.")
```
