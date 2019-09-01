This tutorial describes how to setup a blank gameplay project that uses Sleep Engine. For this, you need to build the engine first.

After performing all the steps, we will have a solution with 2 projects - one for engine and one for your game.
The repository is a solution that already contains a project for engine, and projects for each demo game, that were setupped using this process.

To create your own, you need to:

1. **Add new project to the solution - our game project**.
1. **Add the engine project as a dependency for the game project.**

    _Right Click on Solution -> Properties -> Common Properties -> Build Dependencies -> Put a tick near the SleepEngine Project_
    
    This will automatically link game project with engine's static library.

1. **Setup project to use engine's precompiled header**

    We provide a visual studio property sheet that defines all the project settings for this. To use it:\
    Open Property Manager in Visual Studio:
    _View -> PropertyManager (if you can't find it here, see this [SO question](https://stackoverflow.com/questions/10179201/cannot-find-property-manager-option-in-visual-studio-not-express-version))_

    Add properties to the project:\
    _RMB on game project -> Add Existing Property Sheet -> Select Props/SleepSharedPch.props_

    Otherwise, game projects would need to include all the std and 3d-party libraries headers manually, in their precompiled headers.

1. **Setup the include/lib directories, and post-build steps**

    Using the process from the previous step, add another sheet - Props/SleepProps.props. Then add one more for your configuration (currently only Props/SleepPropsDebug is available). Make sure to position them in right order in the Property Manager:

    (from top to bottom) _SleepPropsDebug -> SleepProps -> SleepSharedPch_

1. **Add the packages that engine depends on to the game project**

    To do this, add the same nuget package that you used for setuping Engine Project, to the game project. Open the nuget console and run:

    Install-Package sleep_dependencies -Source "{path to repository root}\packages\sleep_dependencies.1.0.0"\
    Be sure to select your project under the _Default Project_ dropdown


