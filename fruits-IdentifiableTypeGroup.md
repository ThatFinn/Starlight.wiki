`fruits`: 
Is a variable with the type `IdentifiableTypeGroup`. 

It holds food items with the group name 'FruitGroup' and that are labeled as fruit.
This is way less computationally expensive then Get<T>(), but it only allows you to get fruit items that are available in game.

**MUST BE CALLED IN `SaveDirectorLoading` OR LATER**

If you need members of the group earlier, use Get<IdentifiableType>(name);