Upgrading from NativeUI to LemonUI is pretty straight forward. Most of the classes present on NativeUI are implemented on LemonUI with slight variations.

If a feature that you use in NativeUI is missing on LemonUI, [create a new issue](https://github.com/justalemon/LemonUI/issues/new) to take a more in depth look.

# TL;DR

NativeUI Classes | LemonUI Class | Additional Info
--- | --- | ---
NativeUI.MenuPool | [LemonUI.ObjectPool](#Object_Pools) | Object Pools support any class that implements **LemonUI.IProcessable**.
NativeUI.TimerBarPool | [LemonUI.TimerBarCollection](#Timer_Bars) | N/A
NativeUI.UIMenu | [LemonUI.Menus.NativeMenu](#Menus) | N/A
NativeUI.InstructionalButton | LemonUI.Scaleform.InstructionalButton | N/A
NativeUI.BigMessageHandler | [LemonUI.Scaleform.BigMessage](#Big_Message_Scaleform) | [LemonUI.Scaleform.BigMessage](#Big_Message_Scaleform) needs to be created with specific parameters for the message that you want to use.
NativeUI.Elements.NativeElement | LemonUI.Elements.BaseElement | **LemonUI.Elements.BaseElement** is an abstract class, unlike **NativeUI.Elements.NativeElement**.
NativeUI.Elements.NativeRectangle | LemonUI.Elements.ScaledRectangle | N/A
NativeUI.Elements.NativeSprite | LemonUI.Elements.ScaledTexture | N/A
NativeUI.Elements.NativeText | LemonUI.Elements.ScaledText | N/A
NativeUI.Elements.TextAlignment | LemonUI.Alignment (**SHVDN 2 Only**) | Use **CitizenFX.Core.UI.Alignment** on FiveM and **GTA.UI.Alignment** on SHVDN3.
NativeUI.IListItem | LemonUI.Menus.ISlidableItem | Completely different interface fields, but provides the same features overall.
NativeUI.UIMenuItem<br>NativeUI.UIMenuColoredItem | [LemonUI.Menus.NativeItem](#Normal_Items) | N/A
NativeUI.UIMenuCheckboxItem | [LemonUI.Menus.NativeCheckboxItem](#Checkbox_Item) | N/A
NativeUI.UIMenuListItem | [LemonUI.Menus.NativeListItem](#List_Items) | You need to specify the type of object that the menu item will store (**NativeListItem\<T\>**). The name is fetched from the **T.ToString()** function.
NativeUI.UIMenuDynamicListItem | [LemonUI.Menus.NativeDynamicItem](#Dynamic_Items) | You need to specify the type of object that the menu item will store (**NativeDynamicItem\<T\>**). The name is fetched from the **T.ToString()** function.
NativeUI.UIMenuSliderItem | [LemonUI.Menus.NativeSliderItem](#Slider_Items) | N/A
NativeUI.UIMenuDynamicListItem.ChangeDirection | LemonUI.Menus.Direction | N/A
System.ComponentModel.CancelEventHandler | LemonUI.CancelEventHandler (**FiveM Only**) | Only in FiveM, where **System.ComponentModel.CancelEventHandler** is not implemented, see https://forum.cfx.re/t/1415267/2 for more information.
System.ComponentModel.CancelEventArgs | LemonUI.CancelEventArgs (**FiveM Only**) | Only in FiveM, where **System.ComponentModel.CancelEventArgs** is not implemented, see https://forum.cfx.re/t/1415267/2 for more information.

# Object Pools

All of the NativeUI Pools have been replaced by **LemonUI.ObjectPool**. They behave almost the same and support any item that implements **LemonUI.IProcessable**.

The only difference is that you can't access the menu related options on the Pool, unless you use **LemonUI.ObjectPool.With\<NativeMenu\>**.

MenuPool Field/Property/Function | LemonUI Replacement
--- | ---
MouseEdgeEnabled | NativeMenu.RotateCamera
ControlDisablingEnabled | None
ResetCursorOnOpen | NativeMenu.ResetCursorWhenOpened
FormatDescriptions | None (Descriptions are formatted automatically)
AUDIO_LIBRARY | See the other AUDIO_* Properties below
AUDIO_UPDOWN | NativeMenu.SoundUpDown
AUDIO_UPDOWN | NativeMenu.SoundUpDown
AUDIO_SELECT | NativeMenu.SoundActivated
AUDIO_BACK | NativeMenu.SoundClose
AUDIO_ERROR | NativeMenu.SoundDisabled
WidthOffset | NativeMenu.Offset.Width
CounterPretext | None
DisableInstructionalButtons | NativeMenu.InstructionalButtons.Enabled
BannerInheritance | None
OffsetInheritance | None
AddSubMenu(UIMenu, string)<br>AddSubMenu(UIMenu, string, Point)<br>AddSubMenu(UIMenu, string, string)<br>AddSubMenu(UIMenu, string, string, Point) | NativeMenu.AddSubMenu(NativeMenu)
RefreshIndex() | None (Index Refreshing is done automatically)
ToList() | None
ProcessControl()<br>ProcessKey(Keys)<br>ProcessMouse(Keys) | None (Control Processing is done on the IProcessable.Process() implementation of each item)
Draw() | None (Drawing is done on the IProcessable.Process() implementation of each item)
IsAnyMenuOpen() | ObjectPool.AreAnyVisible
ProcessMenus() | NativeMenu.Process()
CloseAllMenus() | ObjectPool.HideAll()
SetBannerType(NativeSprite)<br>SetBannerType(IRectangle)<br>SetBannerType(string) | NativeMenu.Banner
SetKey(MenuControls, Control)<br>SetKey(MenuControls, Control, int)<br>SetKey(MenuControls, Keys) | None
ResetKey(MenuControls) | None
