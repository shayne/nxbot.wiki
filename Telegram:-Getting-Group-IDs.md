# Getting Group IDs

When communicating with NxBot via group you'll need to do two things. 1) Add your NxBot Telegram Bot to your group and 2) Get the group's ID to add to the appropriate NxBot configuration variables.

Screenshots in this guide are taken from the Telegram Desktop app, but the process should be the same on the mobile app.

Unfortunately there isn't a straightforward way to obtain group IDs from the Telegram app, but there is a bot that can make it really easy!

1. Search for "@Telegram Bot Raw" (note the spaces)

    ![image](https://user-images.githubusercontent.com/47304512/52227486-85e92300-2864-11e9-9901-549fbe801b47.png)

2. Click "Start"

    ![image](https://user-images.githubusercontent.com/47304512/52227563-b92bb200-2864-11e9-98ed-7c2346f20224.png)

    Immediately, the bot will send you detailed information. This is useful for [obtaining your user ID](./Telegram:-Getting-User-IDs), but we're going to get a group ID.

3. Add the bot to your group

    Click the "..." button in the top right of the bot chat screen. Choose "Add to Group", shown below:

    ![image](https://user-images.githubusercontent.com/47304512/52228380-13c60d80-2867-11e9-884c-e6ed474f0923.png)

    Choose the group we're looking to get the ID of. Click OK to confirm.

    ![image](https://user-images.githubusercontent.com/47304512/52228540-77503b00-2867-11e9-8ba4-a9b4f226f9e9.png)

4. Locate the group ID

    After clicking OK the bot will be added to your group and after a second you should see a dump of information.

    What we're after is the group's id. It's referred to, in this dump, under `"chat"` and it's the `"id"` value. You may need to scroll up to see the value.

    ![image](https://user-images.githubusercontent.com/47304512/52228904-59370a80-2868-11e9-80ce-ddc39b66fb1b.png)<br>
    *Group ID value underlined. For privacy reasons, I've blurred and omitted my personal values.*

5. Copy the group ID

    Telegram group IDs are, generally, negative (- prefixed) 9-digit numbers: e.g. `-123456789`. Copy the ID shown.

    This can be used in the `TG_GROUP_WHITELIST` (env) / `tg_group_whitelist` (yaml) configuration for NxBot. It can also be used in the `TG_MOTION_RECIPIENT` (env)  / `tg_motion_recipient` (yaml) value, to receive motion-event action camera snapshots.

6. Remove "@Telegram Bot Raw" from your group.

    Now that we have the information we were after, you'll want to remove the bot from your group. Otherwise, you'll receive endless replies with data dumps for every message. Useful for certain situations, but probably not what you want.

   To remove the bot:
   1. Click the "..." in the top right of the group chat screen
   2. Choose "Manage Group"
   3. Choose "Members"
   4. Choose "Remove" next to "Telegram Bot Raw"
   5. Confirm by clicking "Remove"