SR2E includes some utility methods, some are really useful!

`SR2EUtils.Get<T>(string name)` - Run this to get any object using only its type and its name.

`GameObject.getObjRec<T>(string name)` - Gets a child from the game object its called on, only using its name and type.
`Transform.getObjRec<T>(string name)` - Read above.

`GameObject.getAllChildren()` - Returns a list of GameObject which are all children of this object.
`Transform.getAllChildren()` - Read above.

`SR2EUtils.KeyToKeyCode(Key key)` - Takes a key and returns a KeyCode.

`SR2EUtils.inGame` - Use this boolean to tell if the game is loaded in. (in gameplay, such as on the ranch)