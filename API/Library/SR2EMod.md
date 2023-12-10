# The api documentation for this topic is changed for most commits, and the full release does not always include stuff shown in the docs.

The `SR2EMod` class is a class that is used like `MelonMod`.
Here is a example of a mod using SR2E's mod class:

```cs
public class SlimeMain : SR2EMod
{


    public static Texture2D LoadImage(string filename)
    {
        Assembly executingAssembly = Assembly.GetExecutingAssembly();
        Stream manifestResourceStream = executingAssembly.GetManifestResourceStream(executingAssembly.GetName().Name + "." + filename + ".png");
        byte[] array = new byte[manifestResourceStream.Length];
        manifestResourceStream.Read(array, 0, array.Length);
        Texture2D texture2D = new Texture2D(1, 1);
        ImageConversion.LoadImage(texture2D, array);
        texture2D.filterMode = FilterMode.Bilinear;
        return texture2D;
    }

    public static string var1 = "This is a example";
    public static int var2;

    public override void SaveDirectorLoaded()
    {
	// Code that creates a slime
    }
}
```

There are the MelonMod functions included, but here are some of the new `override void`s
- `OnPlayerSceneLoaded`: Calls when `PlayerCore` scene loads
- `OnSystemSceneLoaded`: Calls when `SystemCore` scene loads
- `OnGameCoreLoaded`: Calls when `GameCore` scene loads
- `OnZoneCoreLoaded`: Calls when `ZoneCore` scene loads
- `OnSavedGameLoaded`: Calls when a save is loaded
- `SaveDirectorLoaded`: Calls when `AutoSaveDirector` finishes setting up
- `SaveDirectorLoading`: Calls when `AutoSaveDirector` is about to start setting up