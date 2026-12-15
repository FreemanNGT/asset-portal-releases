# What Asset Portal touches

Asset Portal organizes the asset files you already have and searches free online libraries. This is everything it reads, writes and sends.

**No analytics or tracking · Your files are never uploaded · No administrator rights · Never erases your files**

## Stays on this computer

- **Your folders**: Read where they are. Nothing is moved unless you press Consolidate, and that has Undo.
- **Tags, favorites, collections, history**: Kept in the app's own database on this computer.
- **Personal documents**: PDFs, office files and pictures named like bank, tax or passport files are never indexed.
- **Site keys**: Kept in Windows Credential Manager, not in a file.
- **AI tools**: Run on your own graphics card. No picture goes to an AI service.
- **Deleting**: Goes to the Windows Recycle Bin, so you can put it back.

## Goes online only when you ask

| What | Online | No uploads | Offline |
|---|:-:|:-:|:-:|
| **Search words**: To the libraries you search (Poly Haven, ambientCG, Openverse...). | yes | yes | no |
| **Downloads**: Straight from the library's own site into Downloads\AssetPortal. | yes | yes | no |
| **Look-alikes of your own picture**: A small copy goes to SerpApi, only if you added your own SerpApi key. | yes | no | no |
| **Send feedback**: Only when you press Send. You see the message, screenshot and log first. | yes | no | no |
| **Update check**: Your version and update channel, at start and every 6 hours. | yes | yes | no |
| **AI model downloads**: Only the models you pick in Settings > Modules. | yes | yes | no |
| **Graphics card report**: Off until you turn it on. Card name, memory, driver, worked or not. | yes | no | no |

- **Online**: Everything works.
- **No uploads**: Search and download still work. Nothing of yours leaves.
- **Offline**: Nothing leaves this computer. Your folders only.

## Writes only here

- **The program**: Your user's programs folder. No administrator needed.
- **Its data**: %LOCALAPPDATA%\AssetPortal: database and thumbnails. You can move it in Settings.
- **Downloads**: Downloads\AssetPortal
- **File Explorer**: "Portal here" in the right-click menu, for your user only. Turn it off in Settings.
- **Start with Windows**: Off until you turn it on.
- **3D-app add-ons**: Blender, Cinema 4D, Krita and others, only when you press Install.

## For studio IT

Lock every install to Offline or No uploads with a file only an administrator can write:

```
%PROGRAMDATA%\AssetPortal\studio.json   {"net_mode": "offline"}
```

Or set ASSET_PORTAL_NET_MODE=offline. Users then see the lock and can't change it.
