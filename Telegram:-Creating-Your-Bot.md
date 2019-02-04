# Creating Your Bot

> If you don't have a Telegram account already, download the app and sign-up for a free account. You can find more information, as well as links to the apps at [Telegram.org](https://telegram.org).

Screenshots in this guide are taken from the Telegram Desktop app, but the process should be the same on the mobile app.

1. Search for the "@BotFather" bot and select the bot seen in the screenshot below.
    
    @BotFather is an official Telegram bot used to create and manage bots.

    ![image](https://user-images.githubusercontent.com/47304512/52226687-81236f80-2862-11e9-85bb-f52ef601c0f1.png)

2. Click "Start" to begin interacting with the bot.

    ![image](https://user-images.githubusercontent.com/47304512/52226741-a7490f80-2862-11e9-921a-ca5d0ff4fa4f.png)

    After you click "Start" you'll see a long list of commands you can use to interact with the bot.

    ![image](https://user-images.githubusercontent.com/47304512/52226865-f42ce600-2862-11e9-9312-600eb54294fc.png)

3. Click or write "/newbot"

    ![image](https://user-images.githubusercontent.com/47304512/52226961-29393880-2863-11e9-8206-2ea42844d0d5.png)

    We're prompted to give our bot a new name, so type and send the name of your bot.

    For this example, I'll use "nxbot-test".

    ![image](https://user-images.githubusercontent.com/47304512/52227056-5ab20400-2863-11e9-8a03-d45558f7ce16.png)

    We're asked to specify a username, ending in "bot", in this example i'll use "nxbottestbot". (Hyphens [-] are not allowed)

    ![image](https://user-images.githubusercontent.com/47304512/52227148-9a78eb80-2863-11e9-827f-47c5221240f5.png)

4. Copy the token. We've successfully created our bot. We'll need to copy the token as seen in this message for use in NxBot configuration.

    ![image](https://user-images.githubusercontent.com/47304512/52227148-9a78eb80-2863-11e9-827f-47c5221240f5.png)

    The token for this test bot is: `786286827:AAEMFqGM8Ry2RHt4IlP-CfyBvRVZ8DXCY9k`

    This will become our `TG_TOKEN` (env) / `tg_token` (yaml) in our NxBot configuration.