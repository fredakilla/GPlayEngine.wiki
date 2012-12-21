The gameplay framework has a full set of Lua script bindings allowing users to write the majority of their game completely from scripts. Also included is an open-source tool that can be used to generate bindings for user-defined classes (including classes that depend on features and technology of the gameplay framework itself).

## Writing Lua scripts

To write Lua scripts, you can use any text editor or IDE. If Visual Studio is your editor of choice, it is recommended that you install the Lua Language Support extension, which adds syntax highlighting to the editor (available here: http://vslua.codeplex.com/).

To generate your own bindings, you will need to download and install Doxygen (available here: http://www.doxygen.org).

## Lua Basics

For an introductory look at scripting with Lua, including basic language features, visit http://www.lua.org/pil/. Note that the documentation available at this link is aimed at Lua 5.0 and will contain some outdated APIs. However, the basic usage of the language remains the same.

There are two conventions that gameplay uses within its Lua script bindings. First, in order to create a new object, the user calls the **new** function on the class and passes the correct arguments for the corresponding C++ constructor. e.g.

```lua
-- Create a new Vector2 object.
local v = Vector2.new(1.0, 3.7)
```

## Game – Script Event Callbacks

In order to write a game primarily using Lua scripts, one must register for the main game events (initialize, update, render, and finalize), along with the desired input event handlers. To do this, you must edit the ‘scripts’ section of the game’s game.config file. If the user has a Lua script with functions for the four major events and functions that handle the key and touch input, the ‘scripts’ section would look something like this:

```
scripts
{
    initialize = res/script.lua#initialize
    update = res/script.lua#update
    render = res/script.lua#render
    finalize = res/script.lua#finalize
    keyEvent = res/script.lua#keyEvent
    touchEvent = res/script.lua#touchEvent
}
```

Then on the C++ side, as usual, you must derive a class from Game and create a static instance on the stack. However, in the case of a script-based game, the .h file can simply contain the class definition with all empty implementations while the .cpp file would contain the static instance. For example,

MyScriptGame.h

```c++
class MyScriptGame: public Game
{
protected:
    void initialize() {};
    void finalize() {};
    void update(float elapsedTime) {};
    void render(float elapsedTime) {};
 
};
```

MyScriptGame.cpp

```c++
#include "MyScriptGame.h"
// Declare our game instance
MyScriptGame game;
```

The sample does not require any other C++ implementation. For a complete sample game using the techniques described above, see sample05-lua as one-to-one mapping of sample00-mesh with a box instead of a duck. It also has some additional scripting code showcasing AIAgent and AIStates.

## Extending ScriptTarget 

To add scriptable events to your own class, you simply derive from the class `gameplay::ScriptTarget` and add the required function calls. First, to define the scriptable events that are supported for the class, we call addScriptEvent with the name of the event and, optionally (depending on if the callback takes arguments or not), the parameter string for a valid script callback function for that event (the parameter string follows the format of the parameter string argument to `ScriptController::executeFunction`). For example, to add a ‘notify’ event that passes an integer to the callback, we would do the following:

```lua
addScriptEvent("notify", "i");
```

The supported format identifiers for passed parameters are as follows:
