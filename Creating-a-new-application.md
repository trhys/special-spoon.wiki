# Defining an application

_There is no main.cpp in the source tree for this project. The entry point is in the EntryPoint.h file in Special-Spoon/Core/._

In order to hit the entry point for the engine you need to define the CreateApp() method found in the Special-Spoon/Core/Application.h file:

`Application* CreateApp();`

This is an extern that is invoked here in EntryPoint.h:
```
extern Spoon::Application* Spoon::CreateApp();

int main(int argc, char** argv)
{
    Spoon::Logger::Get().Initialize("spoon_debug.log");
    
    SS_DEBUG_LOG("Starting application...")
    Spoon::Application* app = Spoon::CreateApp();

    SS_DEBUG_LOG("Running application...")
    app->Spoon::Application::Run();
    
    SS_DEBUG_LOG("Shutting down application...")
    Spoon::Logger::Get().Close();

    delete app;
}
```

So to begin we need to define the create app method.

Here is an example from Sandbox:

```
Spoon::Application* Spoon::CreateApp()
{
	AppSpecifications spec;
	spec.m_WindowSize = {1080, 1080};
	spec.m_WindowName = "Sandbox";
	spec.m_EditorEnabled = true;
	return new Sandbox(spec);
}
```

You must create an AppSpecifications struct and pass that into the constructor for the Application class (the constructor can be found in Application.h, it just takes a single app spec struct).

As long as the CreateApp method is implemented correctly (it returns an application object) main will be invoked and begin `app->Run()`

# The Run() loop

The Run() function starts with initializing the final couple objects needed for the main loop: `while (m_IsRunning)`

Nothing needs to be done here but to understand the flow of a single frame of this application:

1. The window will poll and dispatch events
2. The input system will update
3. The system manager will iterate over it's initialized systems
4. The state system will check for state changes
5. The renderer will perform is clear->draw->display cycle.

We'll cover each part of the main loop in it's own page.