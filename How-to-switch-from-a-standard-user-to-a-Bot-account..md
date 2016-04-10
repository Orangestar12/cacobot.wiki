This is woefully undocumented, so hopefully this page should help you get through with upgrading to a bot account.

Casual shoutout to Danny and his work on [the discord.py library.](https://github.com/Rapptz/discord.py/tree/async) That guy has been a massive help and does amazing work on the library to make it friendly and useful. Sorry for badgering you the other day in the channel.

#Step 1: Upgrade

**Ensure you're running the latest discord.py version.** This was just updated yesterday (2016-4-10) so you're most likely already out of date.

If you have git: `pip install --upgrade git+https://github.com/rapptz/discord.py@async`

Otherwise: `pip install --upgrade https://github.com/rapptz/discord.py/zipball/async`

#Step 2: Application

You will need to create a new Discord Developer Application for your bot. Go to [the Discord Developer Documentation](https://discordapp.com/developers/applications/me) and fill in the prompts. Leave the redirect URI alone. **Do not create a bot user through the web interface!**

We're done on this page for now, but keep it open. We'll need the Client ID later.

#Step 3: User Tokens

Now we need your user token. This is the part that requires some looking into because it's not documented at all and never will be. You will need to log into your main account AND your bot account to do this and get your tokens.

Make sure to keep the tokens in order, but don't worry about screwing up: Discord won't let you convert a user account with Developer Applications on them into a bot account.

##Using the Discord App or Chrome

Press `ctrl+shift+i` to open up the Developer's Tools. Press the `Network` tab, and then make a request. (Open a guild, switch a channel, start typing something, etc). Requests should show up in the tab.

Look for a request that requires authorization. (Usually requests with the names `messages` or `typing` will have authorization on them.) Right click that request and press "Copy as cURL". (Either `cmd` or `bash` will do.) Paste the result into a text document.

You're looking for a header that looks like this: `-H 'authorization: <gobbledygook>'`. That gobbledygook is your authentication token. Isolate it and you're good.

Repeat this with your bot account.

(If someone can tell me how this works on Firefox, let me know or edit the page.)

#Step 4: Submit Request

There is no formal UI for converting a user to a bot and there won't ever be, since the functionality is being removed on March 1st. From then on bot accounts must be created through the web interface from the start. (It's easier than signing up for a new account anyway.) Hence, we will have to submit the requests using `curl` on Linux or PowerShell on Windows. (Unless you have `curl` installed already, in which case don't let me stop you.)

##Windows: using PowerShell
Open PowerShell using one of these methods:

 - Hold the Windows key and press R. Then, type "`powershell`" and press enter.
 - Search your PC using the search widget or Cortana for Powershell. (Windows Key + S will open either up, depending on your system. You can also open Start and begin typing instead.)
 - Right click the start button and select "Command Prompt". Then, in the prompt, type `powershell` and press enter.

In the prompt, type the following command:

```ps
Invoke-WebRequest -Uri https://discordapp.com/api/oauth2/applications/:id/bot \
    -Headers @{ 'Authorization' = 'YOUR_TOKEN'; 'Content-Type' = "application/json"} \
    -Method Post -Body '{"token": "YOUR BOT USERS TOKEN"}'
```

However, you must replace the following content:

 - `:id` should be the Client ID in the web page you were at earlier. See the image for further information:

   ![A screenshot of the Discord Developers webpage, showing the Client ID.](http://i.imgur.com/5BDfmW4.png)

 - `YOUR_TOKEN` should be the authorization token we got in step 3 for **your user account**, not the bot's.

 - `YOUR BOT USERS TOKEN` should be the authorization token from step 3 for **your bot's account.**

##Linux with `curl`

Same as above, but your command will look like this:

```bash
curl -H 'Authorization: YOUR TOKEN' \
     -H "Content-Type: application/json" \
     -X POST -d '{"token": "YOUR BOT USERS TOKEN"}' \
     https://discordapp.com/api/oauth2/applications/:id/bot
```

(Original code by Jake#0001, thanks bruh!)

You will get a response back that will include information about the new Bot account that has been created. You can safely ignore it unless the only `content` you received is a string with `'{message': []}`, which means that the call didn't go through and you forgot something. The reason I say to safely ignore it is all the information you need will be on the web page from now on.

Speaking of which, go ahead and refresh that web page: your bot's account should now show up!

![A screenshot of the Discord Developers webpage, showing the Bot User information for CacoBot#6817](http://i.imgur.com/SfbgMtL.png)

Now for the final step, we're going to finally change our bot.

#Step 5: Add to the config.

Merge with or download the latest version of CacoBot, then add this to your config:

```
"token" : "Your Bot's Token from your Developer page.",
"client_id" : "Your application's Client ID.",
```

there you go.