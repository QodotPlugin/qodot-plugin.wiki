[TrenchBroom](https://kristianduske.com/trenchbroom/) is a cross platform level editor for Quake-engine based games. It supports Quake, Quake 2, and Hexen 2 and runs on Windows (XP and newer), Mac OS X (10.6 and newer) and Linux. TrenchBroom is easy to use and provides many simple and advanced tools to create complex and interesting levels with ease.

### Trailer

[![TrenchBroom 2 Trailer](https://img.youtube.com/vi/shcAvnYp9ow/0.jpg)](https://www.youtube.com/watch?v=shcAvnYp9ow)

### Qodot Integration

To integrate Qodot with TrenchBroom, copy the contents of the `extras/TrenchBroom` folder into your TrenchBroom install folder. You should end up with `[your TrenchBroom install]/games/Qodot`:

![](https://i.ibb.co/zVcPvrS/qodot-trenchbroom-folder.png)

Then, either open a Qodot-compatible map in TrenchBroom or create a new map from the user interface and select the new Qodot profile. You will need to set the game directory to the parent directory of your project's textures folder in order for TrenchBroom to detect them.

![](https://i.ibb.co/68gLhsC/qodot-profile.png)

The Qodot profile can be copied for use as the basis of a game-specific profile, but any maps created prior will need to be manually updated using a text editor to point at the new game name and .fgd file.

#### Note

TrenchBroom will create an 'autosaves' folder containing map backups alongside any maps you edit with it, so make sure to create a .gdignore file within to prevent Godot from repeatedly importing several versions of the same map.