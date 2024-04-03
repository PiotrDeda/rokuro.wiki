# Creating a game

## 1. Creating a project

0. LINUX USERS ONLY: If you're running the editor on Linux, you need to install all SDL libraries first:
    - `sudo apt install libsdl2-dev libjpeg-dev libwebp-dev libtiff5-dev libsdl2-image-dev libmikmod-dev libfishsound1-dev libsmpeg-dev liboggz2-dev libflac-dev libfluidsynth-dev libsdl2-mixer-dev libfreetype6-dev libsdl2-ttf-dev -y`
1. Download and open [Rokuro Editor](https://github.com/PiotrDeda/rokuro-editor). If no builds are available or if you want to run the latest development version, see [Running Rokuro Editor from code](https://github.com/PiotrDeda/rokuro/wiki/Running-Rokuro-Editor-from-code).
2. Click "File > New Project".
3. Select a directory and name. The name will be used both as a folder name and as a .NET solution and project name.
4. Wait for the program to build project. Note that currently the Rokuro package is stored in Github Packages which requires authentication. You might need to manually restore the project by following [the official guide](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry#authenticating-with-a-personal-access-token).

## 2. Using the editor

### 2.1. Editor window

After opening up a project, the editor allows you to edit scenes by adding new objects and cameras.

![Main editor window](images/editor_guide.png)

1. File menu allows to creating, opening, saving and closing projects, as well as accessing editor settings
2. List of objects in the selected scene
3. List of cameras in the selected scene
4. List of scenes in the loaded project
5. Scene preview (very work-in-progress)
6. Save and run game
7. Kill running game
8. Reload assets/code without saving changes
9. Console shows editor/.NET output (ideally it will show game log as well but this feature doesn't work yet)
10. Object/camera/scene properties (when you select an object, a camera or a scene you want to edit, you have to switch the tab manually)
11. All public properties of objects and cameras show up here and can be set for a specific instance of an object
12. Delete object/camera/scene (warning: you can't undo this)

### 2.2. Object properties

* Name – currently only used in the editor list
* Class – `GameObject`-derived class to use (note: when you hover over a class in the list, it's full name is shown, e.g. `Rokuro.Objects.GameObject`)
* Sprite type – static, animated, playable (fire an animation once) and text sprite types are available (generally you shouldn't select the text sprite here – instead select TextObject class above)
* Sprite – path to sprite omitting the `.png` extension, e.g. "tiles/wall" means a texture file "ProjectName/assets/textures/tiles/wall.png"
* Camera – camera to use for this object, retrieved during runtime by name
* Position – X and Y position in pixels
* Scale – X and Y scale where 1 is no scaling, 0.5 is twice as small and 2 is twice as large
* Rotation – rotation in degrees
* Flip X/Y – mirror reflection on X and Y axis

### 2.2. Camera properties

* Name – currently only used in the editor list
* Class – `Camera`-derived class to use (note: when you hover over a class in the list, it's full name is shown, e.g. `Rokuro.Graphics.Camera`)

### 2.3. Scene properties

* Name – currently only used in the editor list

## 3. Editing the code

### 3.1. Base code

The default `Program.cs` generated when creating a new project looks like this (`using` and `namespace` directives are ommitted for brevity):

```
public class ProjectName
{
	static void Main()
	{
		App.Setup(new("ProjectName", new(0, 0, 0), 1280, 720));
		Init();
		App.Run();
	}

	public override void Init() {}
}
```

The `App` class comes from the Rokuro library which is automatically installed by the editor when creating a project. The game is setup (along with passing some basic properties) and then run. Setting it up first initializes SDL and loads json-based scenes, among other things. This allows to perform further actions in `Init()` such as loading additional resources before the game boots up.

### 3.2. Creating a new object type

You can create a new object type by inheriting `GameObject` or its derivatives.

For example, create a new file `QuitButton.cs` :

```
using Rokuro.Core;
using Rokuro.Graphics;
using Rokuro.MathUtils;
using Rokuro.Objects;

namespace ProjectName;

public class QuitButton : InteractableObject
{
	public QuitButton(Vector2D position, Sprite sprite, Camera camera) : base(position, sprite, camera) {}

	public override void OnClick() => App.Quit();
}
```

Deriving from `InteractableObject` allows the sprite to be clicked with the left mouse button, executing the `OnClick()` function (which closes the app in this example). Note that you need to recreate the base constructor for this to work, otherwise the library wouldn't be able to load this object dynamically.

After you created this new class and reloaded the editor, it should be available in the "Class" menu in object properties.