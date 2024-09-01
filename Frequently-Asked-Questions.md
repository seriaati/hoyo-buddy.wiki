# Something is not working!1!1!!
If there is an issue with Hoyo Buddy, you can tag @seria_ati in the [Discord server](https://dsc.gg/hoyo-buddy) or [directly message](https://discord.com/users/410036441129943050) me about it.

# Is Hoyo Buddy safe to use?
It depends on what you mean by "safe", please read the [account security](<https://github.com/seriaati/hoyo-buddy/wiki/Account-Security>) page for more information.

# Some texts are still being shown as English, even though I've selected other languages through /settings
This is because the translation for the texts you're seeing are not ready yet, Hoyo Buddy only has a small group of volunteers to translate the texts, and we all have our personal life to enjoy with. So, if you want to speed up this process, you're very welcomed to join the translation team! If you're interested, read the [contribution guidelines](<https://github.com/seriaati/hoyo-buddy/blob/main/CONTRIBUTING.md>) for more information.

# How is my data being used?
Your data is never shared with third parties; for more information, please read the [privacy policy](<https://github.com/seriaati/hoyo-buddy/blob/main/PRIVACY.md>) page.

# Is Hoyo Buddy open source?
Yes, Hoyo Buddy is open source. You can find the source code on [GitHub](<https://github.com/seriaati/hoyo-buddy/>) , please comply with the [license](<https://github.com/seriaati/hoyo-buddy/blob/main/LICENSE>) when using the code.

## Can I self-host Hoyo Buddy?
I won't provide any assistance to self-hosting, but with enough technical skills, it's possible to set up your own instance of Hoyo Buddy. However, due to copyright purposes, I have locked the assets that Hoyo Buddy uses in a private repository, this means that all image generation features on your instance will not work (except the 3rd party card templates in `/profile`).

# Why are the buttons/selects disabled?
To save resources, UI (user interface) elements expire after 3 minutes. To avoid confusion, UI elements are disabled when they expire.

# Why do I get "Cookie Token Expired" errors with code redemption related features, even though other features (like auto daily check-in) work just fine?
To put simply, Hoyoverse uses a special cookie (cookie token) for code redemption that expires very quickly (3 days to be exact). As far as I know, cookie token is **only** used in code redemption, so that's why other features still work. To refresh your cookie token, you need to re-add your accounts using `/accounts`, which gets a fresh cookie token from Hoyoverse. However, this cookie token will still expire after 3 days; therefore, to avoid the hassle, you can add your accounts through the email and password method, so Hoyo Buddy can refresh your cookie token automatically through the same technique used by Hoyoverse.

# Why do I see "interaction failed" error?
Most of the time this is caused by bot restarts (to apply code updates), and you just need to re-type the command again. However, if this keeps on happening, that means something is broken and you should notify the developer via /feedback.