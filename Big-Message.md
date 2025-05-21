### What are Big Message's

Big Message's are the a special kind of Scaleform used to show a big message on the screen like the Wasted screen, Mission Passed and more.

There are 8 kinds of Big Message styles that you can use in LemonUI.

### Basics

As most LemonUI elements, you need to add them to an Object Pool. Feel free to check the [Object Pool section of the Quick Start Guide](https://github.com/LemonUIbyLemon/LemonUI/wiki/Quick-Start#the-object-pool) and come back once you have your Pool ready to work.

Once you have your Big Message set up, you need to make it Visible, just like a menu. You can do this by setting the `Visible` property to `true`.

### Customizable

The default mode is called Customizable. This is just a simple Big Message with a Title and Message, alongside customizable colors. The colors are HUD Colors, you can find a list of them in the [FiveM Docmentation](https://docs.fivem.net/docs/game-references/hud-colors/).

Here is an example with the text color set to HUD_COLOUR_NET_PLAYER3 and background color set to HUD_COLOUR_NET_PLAYER19:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    TextColor = 30,
    BackgroundColor = 46,
    Type = MessageType.Customizable
};
```

![image](https://github.com/user-attachments/assets/018b65b7-12f1-4d11-ac82-9f2abd8990e9)

### Rank Up

The Rank Up mode shows a simple white text message in a black background. It is used for the Rank Up messages in GTA Online.

Here is an example with just a title and message:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Type = MessageType.RankUp
};
```

![image](https://github.com/user-attachments/assets/bf2d5133-9230-430d-8c2d-03bbfe8540ef)

### Mission Passed Old Gen

The Mission Passed Old Gen mode also shows a simple white text message in a black background, but it uses the old Xbox 360/PS3 mission passed banner.

Here is an example with just a title and message:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Type = MessageType.MissionPassedOldGen
};
```

![image](https://github.com/user-attachments/assets/1a202547-943e-4505-a347-a7fabdbeae02)

### Wasted

The Wasted mode is pretty much the same as the Rank Up mode, but its shown on the center of the screen. It was used for the wasted screen in the Xbox 360/PS3 versions of the game.

Here is an example with just a title and message:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Type = MessageType.Wasted
};
```

![image](https://github.com/user-attachments/assets/f03a275b-57a3-4f1d-b0b6-80161773228c)

### Plane

The Plane mode is the banner used for the Freemode Events in GTA Online.

Here is an example with just a title and message:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Type = MessageType.Plane
};
```

![image](https://github.com/user-attachments/assets/f236a48c-9979-42b8-9475-b9f1120a0030)

### Cops and Crooks

The Cops and Crooks mode is the banner originally used for the beta era Cops and Crooks mode that can be seen in an archived version of [Josimar's/Steven Walsh portfolio](https://archive.fo/Hw6py).

Here is an example with a title, message and rank:

```cs
BigMessage message = new BigMessage("Title", "Message", "12")
{
    Type = MessageType.CopsAndCrooks
};
```

![image](https://github.com/user-attachments/assets/13d77870-e860-477d-982a-b72c307a335f)

### Weapon

The Weapon mode is similar to the Customizable mode, but without color support and it allows you to show the image of a weapon.

Here is an example with a title, message and weapon:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Weapon = WeaponHash.Pistol,
    Type = MessageType.Weapon
};
```

> [!WARNING]
> The Weapon property is not supported in RageMP and AltV. You will need to use the WeaponHash property and set the hash number for the weapon. For example, 453432689 or 0x1B06D571 for the Pistol:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    WeaponHash = 0x1B06D571,
    Type = MessageType.Weapon
};
```

![image](https://github.com/user-attachments/assets/f0e093f3-39cb-4bcc-a75b-f72aa5249351)

### Centered Large

> [!CAUTION]
> It is not recommended to use this mode because the Scaleform itself is incomplete.

The Centered Large mode is an incomplete version of the Customizable scaleform.

Here is an example with just a title and message:

```cs
BigMessage message = new BigMessage("Title", "Message")
{
    Type = MessageType.CenteredLarge
};
```

![image](https://github.com/user-attachments/assets/ada021d5-9992-4f0f-8b7e-780aabe2a835)
