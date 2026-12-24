<div align="center">

# 🐺 The Wolf Among Us VR

**Play the original The Wolf Among Us in VR, with real 3D and head tracking**

`version 0.4.0-alpha` · `OpenXR` · `any headset` · `any store`

<img src="docs/vr_panel.png" width="720" alt="The VR panel">

</div>

---

## 📦 Install

1. Open the game's folder. In Steam: right-click the game → **Manage** → **Browse local files**.
2. Copy both files from the **`mod`** folder into it: `version.dll` and `twauvr_config.txt`.
3. Start your VR software, put the headset on, and start the game as usual.

✅ Press **INSERT**, or press **both sticks (L3 + R3)** and hold them for a moment, to open the VR panel.

🖱️ Use a controller, the mouse or the arrow keys in it.

> 💡 **Nothing happens, or another mod already uses `version.dll`?** Take **one** of these from the `mod-alternative` folder instead. The game loads all of them, and they do the same.
>
> | File | Good to know |
> |---|---|
> | `d3d9.dll` | The usual name for a DirectX 9 game |
> | `dinput8.dll` | When ReShade or another graphics mod uses `d3d9.dll` |
> | `winmm.dll` | When the other names are taken |

> ⚠️ This is for the **original** game, not *The Wolf Among Us Remastered*.

**Uninstall:** delete the DLL you copied, `twauvr_config.txt` and the `TWAUVR` folder.

**Update from an older version:** if you used `dxgi.dll`, delete it.

---

## 🎮 Keys

| Key | What it does |
|---|---|
| **INSERT** or **L3 + R3** | Open or close the VR panel |
| **END** | First person on / off |
| **HOME** | First person: right stick looks around / moves the pointer |
| **F9** | Recentre |
| **F8** | Next 3D mode |
| **F7** | HUD on / off |
| **DELETE** | Screenshot |

You can change them in the panel, on the **Hotkeys** page.

**In the panel**

| | 🎮 Controller | 🖱️ Mouse | ⌨️ Keyboard |
|---|---|---|---|
| Move | D-pad or left stick | Point or wheel | Arrow keys |
| Choose | **A** | Click | **ENTER** |
| Change a value | Left / right | Click or drag the slider | Left / right |
| Next page | **LB / RB** | Click the tab | **PAGE UP / DOWN** |
| Close | **B** | Click *Close* | **BACKSPACE** |

---

## ✨ Features

| | Feature | What you get |
|---|---|---|
| 👀 | **Native stereo** | Both eyes drawn in every frame: real 3D at the full frame rate |
| 🙂 | **Mono, tracked** | One picture with head tracking. Faster, for slower PCs |
| 🖥️ | **Flat screen** | The whole game on a big screen |
| 🐺 | **First person** | See through Bigby's eyes, with his body and hands. The END key switches it |
| 🕹️ | **Right stick camera** | In first person the right stick looks around, smoothly or in steps. You aim with your head |
| 📋 | **Flat menus** | Menus, videos and loading screens appear on a big screen that fills your view |
| 🎯 | **HUD in its own layer** | Choices and the pointer stand out in front of the scene. **HUD pop-out** sets how far |
| 🥽 | **Any headset** | Wide, tall, square and canted displays. Picture, menus and HUD fit themselves to yours |
| 🔍 | **Real VR resolution** | Size, shape and field of view come from your headset |
| 👁️ | **Nothing cut off** | Objects at the edge of a wide or tall headset view stay visible |
| 🖼️ | **Edge fill** | Picture instead of black at the edges when you turn fast or the frame rate drops |
| 🧭 | **Level horizon** | The world stays level when the game's camera tilts |
| 🪟 | **Always windowed** | The mod keeps the game in a window, as VR needs |
| 🐾 | **VR panel** | Every setting inside VR, on a see-through neon panel |

---

## 🛠️ Quick fixes

| Problem | Try this |
|---|---|
| No picture in the headset | Start the VR software first. Make it the active OpenXR runtime |
| Runs slowly | Lower **Resolution** on the Picture page, or use **Mono** |
| A menu shows in 3D, or a scene shows flat | Report it with your log. The log lists the scene names |
| Things pop in at the edge | Raise **Keep objects beyond the view** on the Picture page |
| The mouse does nothing in the panel | Click the game's window once, so that it is in front |
| The controller does nothing in the panel | Report it with your log. The `pad:` lines show what was found |
| The HUD is too small in close-ups | Raise **Smallest HUD** on the HUD page |
| First person: parts of Bigby get in the way | Raise **Eyes forward** on the Camera page |
| First person: the view turns too much | Switch off **Turn with him**. **F9** lines you up again |
| First person: turning feels bad | Set **Snap turn** to 30 or 45 on the Camera page |
| The HUD is hard to focus on | Lower **HUD pop-out** on the HUD page |
| A menu is too big or small | Change **Menu size** on the View page |
| The world feels too big or small | Change **World size** on the View page |
| Another mod already uses the same DLL name | Use another DLL from `mod-alternative`. Or rename the other mod's file, for example `d3d9.dll` to `d3d9_chain.dll`, and both run |

---

## 🐞 Report an issue

1. Make the problem happen, then close the game.
2. Open the **`TWAUVR`** folder inside the game's folder.
3. Send these two files: **`twauvr.log`** and **`xrhost.log`**.
4. Add: your headset, your VR software, your graphics card, your store, and what you saw.

📸 A screenshot helps (**DELETE** key, saved next to the game's program).

If the `TWAUVR` folder is not there, look in `%LOCALAPPDATA%\TWAUVR`.

---

## 🙏 Credits

| Who | What |
|---|---|
| **mark-mon** | The VR framework: OpenXR host, VR panel, DLL loader |
| **GOTGVR** | The mod this one is based on |
| **Tsuda Kageyu** | MinHook |
| **Omar Cornut** | Dear ImGui |
| **Khronos Group** | OpenXR |
| **The Barlow Project** | Barlow, the panel's font |
| **Telltale Games** | The Wolf Among Us |

<sub>Unofficial fan mod. No game files are included. You need your own copy of the game.</sub>
