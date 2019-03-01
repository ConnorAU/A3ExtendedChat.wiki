Emojis can be added to the `description.ext` and `config.cpp`. The mod will search the `missionConfigFile` for emojis before the `configFile` which allows for overwriting modded emojis on a per-mission basis.

Emojis must be placed inside of `class CfgEmoji {};`.  
Use the following class template to define your emojis:
```cpp
class unique_emoji_class {
    displayName="Emoji Display Name";
    icon="file\path\to\my\emoji.paa";
    keyword="emoji_keyword"; // will be recognized as :emoji_keyword: in chat
    shortcut=">:D"; // >:D will also be recognized as this emoji (optional)
    condition="true"; // Restrict who can use this emoji to whoever meets the condition
};
```

An example emoji pack is available on the [releases](https://github.com/ConnorAU/A3ExtendedChat/releases) page, containing 52 popular "Twemoji" emojis. Simply add the client files into the ExtendedChat mod folder.
