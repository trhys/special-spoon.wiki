This is a kind of cheatsheet to reference the key value pairs of components being parsed in your data.json files.

The important thing to know about components is that they are loaded by a defined "Component Loader", of which several are provided by default for core tasks, but the developer can define their own custom components and load them into the engine.

The component loaders can be found in Special-Spoon/src/Core/ComponentLoaders.cpp.

For the default components and loaders, the key : value pair being parsed in your data file is shown below:

## Components

**General**

Input -
Physics -
StateAction -
Status -
Transform -

**Animation**

Animation -
Blink -
Fade -

**Rendering**

Color -
RenderLayer -
Sprite -
Text -


***
**InputComp** : this struct holds two unordered maps: key bindings, and key state.

example JSON:
```
"Input": {
    "KeyBindings": {
    "W": "MoveUp",
    "S": "MoveDown",
    "A": "MoveLeft",
    "D": "MoveRight",
    "Esc": "SceneChange"
    }
}
```

KeyBindings is handled by the component loader and key state is handled by the input system.

When a key is pressed that is bound in an input component, the input system will push the bound action string to the Entity Manager's actions buffer for use later.

***
**PhysicsComp** : TODO

***
**StateActionComp** : this struct holds an unordered map of <string, string> whose implementation are <action id, desired state/scene>.

Action id is read from the Entity Manager's actions buffer each frame by the state system by default, though you can read this in your own systems as well.

The flow is as follows:

* The input system reads an input action (a key is pressed), and it exists in an input component's key bindings.
* The input system pushed the action string mapped to that key into the action buffer.
* The state system reads the buffer and maps that action id to the StateActionComps being read.
* If the action id is found in a StateActionComp, request a scene change with ID actionID->second (or if actionID->second = Quit, Application::Close())

example JSON:
```
"StateAction": {
  "Actions": 
   {
      "SceneChange": "Level1",
      "Exit": "Quit"
   }
}
```

***
**TransformComp** - 

TODO ...