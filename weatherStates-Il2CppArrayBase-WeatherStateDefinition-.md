`weatherStates`: 
Is a variable with the type `Il2CppArrayBase<WeatherStateDefinition>`. 

It holds all weather states.
This only includes vanilla ones.
This is way less computationally expensive then Get<T>().

**MUST BE CALLED IN `OnGameCoreLoaded` OR LATER**