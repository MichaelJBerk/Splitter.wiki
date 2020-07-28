## Hotkeys aren't working/Hotkeys only work when I'm using the app. How do I fix this?
First, make sure that you didn't accidentally turn it off - go to the Hotkey preferences (see "How do I set hotkeys"), and make sure that "Enable Global Hotkeys" is checked. You'll need to fully quit Splitter and reopen it for this setting to take effect.

Note that using the function key in a hotkey is not supported at this time.

## How do I set hotkeys?
In the menubar, click Splitter -> Preferences (or press ⌘->comma). In  the Preferences window that opens, click "Hotkeys". You'll see a list of the hotkeys you can set, so just click "record hotkey" next to the one you want to set, and press whatever hotkey/key-combonation you like to set it.

If that doesn't solve the issue, you may have to make a short trip to System Preferences. [See this page for more details](https://mberk.com/splitter/notAnotherTripToSystemPreferences.html)


## How accurate is Splitter's timer?
Splitter uses LiveSplit-core to handle the mechanics of keeping track of time. As a result, Splitter is as accurate as LiveSplit when it comes to timing your run.

## I got an idea for a feature. How do I suggest it?
Bring it up in the #feature-requests channel in the [Discord Server](https://discord.gg/S6zCHYq)

## There's a bug in Splitter. How do I report it?
Bring it up in the #issues channel in the [Discord Server](https://discord.gg/S6zCHYq), or file an issue on GitHub

## How do I customize hotkeys?
Hotkey settings are in the Preferences menu. In the menubar, go to "Splitter" -> "Preferences", then click "Hotkeys" 


## Does Splitter automatically split a run?
No

## Why doesn't Splitter feature an Autosplitter?
There's a few reasons for this:
- MacOS' security limitations. Many Autosplitters work by hooking directly into the game itself. As a sandboxed app, it require Splitter to jump through some hoops to do such a thing, (and that's assuming the game isn't _also_ sandboxed)
- Autosplitters are designed to be used with LiveSplit, and support for them is not included in LiveSplit-Core. Supporting existing Autosplitters would require Splitter to interact with them in the _exact_ same way that LiveSplit does, adapting to any changes LiveSplit makes to their implementation. It's not something impossible, but it's much, much easier said than done.
    - An alternative would be if Splitter had its own system for Autosplitters, with nothing to do with Livesplit. However, this would require any Autosplitter to be written from the ground up for Splitter in order to be compatible, and I can't imagine there's a lot of people willing to do that.
- Ultimately, there are other things that I've deemed more important for Splitter to have (like increased layout customization, subsplit support, among other things) before adding Autosplitter support is at the top of my priorities. 


# Techie Questions
## Why is Splitter in the Mac App Store? Why not just release it on your website or GitHub?
When I first started working on Splitter, I  considered distributing it myself so I could have some extra freedom. However, as I continued working on it, I realized that Splitter doesn't really do anything that isn't allowed in the Mac App Store anyway, and have no plans to make money directly from it, so there really wasn't a reason not to use the App Store. It makes it easier for people to find, and gets updated alongside other App Store apps you have installed, and generally makes life easier for me (as a developer) and you (as a user).

 