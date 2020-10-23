Emojis can be added to the `description.ext` and `config.cpp`. The mod will search the `missionConfigFile` for emojis before the `configFile` which allows for overwriting modded emojis on a per-mission basis.

Emojis must be placed inside of `class CfgEmoji {};`.  
Use the following class template to define your emojis:
```cpp
class unique_emoji_class {
    displayName="Emoji Display Name";
    icon="file\path\to\my\emoji.paa";
    keywords[]={"emoji_keyword"}; // will be recognized as :emoji_keyword: in chat
    shortcuts[]={">:D"}; // >:D will also be recognized as this emoji (optional)
    condition="true"; // Restrict who can use this emoji to whoever meets the condition
};
```

A complete emoji pack is available in the [release](https://github.com/ConnorAU/A3ExtendedChat/releases) files, containing 1807 "Twemoji" emojis.
