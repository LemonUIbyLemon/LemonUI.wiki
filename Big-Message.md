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
    Type = MessageType.Customizable,
    Visible = true
};
```

![image](https://github.com/user-attachments/assets/018b65b7-12f1-4d11-ac82-9f2abd8990e9)
