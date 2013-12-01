![Torque Logo](http://static.garagegames.com/static/pg/logokits/Torque-Logo_H.png)

**Torque 2D** is an extremely powerful, flexible, and fast open-source engine dedicated to 2D game development.  Used in hundreds of professional games, Torque 2D was developed with OS X, Windows, and iOS devices in mind and works equally well on all the platforms.   It includes an OpenGL batched rendering system, Box2D physics, the TorqueScript scripting language, audio, animation, asset management, a team-oriented modular project structure, and much more...  [read more...](http://www.garagegames.com/products/torque-2d)

<table><tr>
<td>
<a href="http://www.youtube.com/watch?v=iuMj3ZISc44"><img src="https://raw.github.com/wiki/doodaddy64/Torque2D/Home_images/truckVideo.png"></a>
</td>
<td>
<a href="http://www.youtube.com/watch?v=f7tEsMThYx8"><img src="https://raw.github.com/wiki/doodaddy64/Torque2D/Home_images/liveEdit.png"></a>
</td>
<td>
<a href="http://www.youtube.com/watch?v=aJ7PDygUbyM"><img src="https://raw.github.com/wiki/doodaddy64/Torque2D/Home_images/particles.png"></a>
</td>
<td>
<a href="http://www.youtube.com/watch?v=yOMqokOGGs8"><img src="https://raw.github.com/wiki/doodaddy64/Torque2D/Home_images/bouyancy.png"></a>
</td>
</tr></table>

### Downloads
* [Source](https://github.com/GarageGames/Torque2D)
* [Binaries](https://github.com/GarageGames/Torque2D/releases) for Windows and Mac OSX

### Tutorials
If you prefer to immerse yourself in a new framework with examples, here you'll find a great tutorial video series, and a few tutorials you can follow as you edit code and run the results.

If you would like to jump right in, perhaps you could download a release for your operating system from above?  (Note that GIT is a blocking point for many brave souls so avoiding it up front is up to you.)  

When you are convinced there is something here for you, checkout out the references in a later section!

* [Video Tutorials](http://www.youtube.com/playlist?list=PL2qcFH6DaIoeVS8PH8ouXcOKULMRvVzoW)
* Basic Game Scripting
 * [Scripting Tutorial](wiki/Scripting-Tutorial)
 * [Behavior Tutorial](wiki/Behavior-Tutorial)
* Getting Started with T2D
 * [Cloning the repository & working with Git](wiki/Cloning-the-repo-and-working-with-Git)
 * [Getting Started Guide](wiki/Getting-Started-Guide)
* GUI
 * [Intro to the GUI: Part 1](wiki/Intro-to-the-GUI:-Part-1)
 * [Intro to the GUI: Part 2](wiki/Intro-to-the-GUI:-Part-2)
* Platform Development
 * [Android Development Guide](wiki/Android-Development-Guide)

### Community
Find your fellow travelers!  The forums are a good place to ask newbie questions.  The Google+ community keeps up with news and general interest.  Feel free to post indie, marketing and other news there.  But mostly post your progress and screenshots!

* [Beginner Forum](http://www.garagegames.com/community/forums/84)
* [Professional Forum](http://www.garagegames.com/community/forums/85)
* [Google+ Community Page](https://plus.google.com/u/0/communities/118124517940659501789)
* [IRC](http://www.wsirc.com/?username=gg_newb_***&server=irc.maxgaming.net%3A6667&channel=%23garagegames&autojoin=false&color=%23FFFFFF&dark=false): irc.maxgaming.net#garagegames
* [Feature Requests](https://garagegames.uservoice.com/forums/194449-torque-2d-mit) at UserVoice
* [Trello Boards](https://trello.com/torque2dmit)

### TorqueScript
Torque2D was designed so that many games can be written using only the scripting language.  And we're talking powerful features here!  Using just scripts you can render sprites, draw moving backgrounds, play sounds, show scores, handle input, make sophisticated GUIs, and control your game's behaviors.  You can efficiently organize your game into replaceable modules, and load/unload graphical assets using an asset manager.

When you are doing advanced work, feel free to add C++ code (and share it hint hint).  But for now, you can get very far with TorqueScript.  As you progress, Torque has many components that you will want to become familiar with while writing your game. 

* [TorqueScript Overview](wiki/TorqueScript-Overview)
* [TorqueScript Reference](http://garagegames.github.com/Torque2D/TorqueScriptDocs/html/index.html) (Doxygen)
    * [TorqueScript Syntax](http://garagegames.github.com/Torque2D/TorqueScriptDocs/html/md_syntax_ScriptPage.html)
    * [Engine Functions](http://garagegames.github.com/Torque2D/TorqueScriptDocs/html/modules.html)
    * [Engine Classes](http://garagegames.github.com/Torque2D/TorqueScriptDocs/html/classes.html)

### Torque 2D Engine References
Now that you are more familiar with a few concepts like the asset manager, the module manager, scripting, behaviors, etc, this section will provide very specific documentation for these features.  Note that these documents will talk of using TorqueScript of C++ interchangeably.  In most cases, you can call functions from either.

* [Asset Manager](wiki/Asset-Manager-Guide)
    * [All Assets](wiki/AssetBase-Guide)
    * [Animation Asset](wiki/AnimationAsset-Guide)
    * [Audio Asset](wiki/AudioAsset-Guide)
    * [Image Asset](wiki/ImageAsset-Guide)
    * [Particle Asset](wiki/ParticleAsset-Guide)
* [Batch Rendering](wiki/Batch-Rendering-Guide)
* Behaviors
    * [Behavior Connections](wiki/Behavior-Connections)
* [Blending Modes](wiki/Blending-Guide)
* [Input](wiki/Input-Guide)
* [Physics](wiki/Physics-Guide)
    * [Joints](wiki/Joints-Guide)
* [Project Directory Structure](wiki/Directory-Structure)
* Render Objects
    * [SpriteBase](wiki/SpriteBase-Guide)
* [Scene _(Coming Soon)_](wiki/Scene-Guide)
* Scene Objects
    * [CompositeSprite](wiki/CompositeSprite-Guide)
    * [ImageFont](wiki/ImageFont-Guide)
    * [ParticlePlayer](wiki/ParticlePlayer-Guide)
    * [Scroller](wiki/Scroller-Guide)
    * [ShapeVector](wiki/ShapeVector-Guide)
    * [Sprite](wiki/Sprite-Guide)
    * [Trigger](wiki/Trigger-Guide)
* [Torque2D Reference](http://garagegames.github.com/Torque2D/Torque2DDocs/html/index.html) (Doxygen)
    * [TAML](http://garagegames.github.com/Torque2D/Torque2DDocs/html/group__taml_group.html)
    * [Module Manager](http://garagegames.github.com/Torque2D/Torque2DDocs/html/group__module_group.html)

### More
* [Contributing](wiki/Contributing)
* [Pull Requests and Coding Standards](wiki/Pull-Requests-Coding-Standards)
* [Steering Committee Charter](wiki/Steering-Committee-Charter)
* [GarageGames Homepage](http://www.garagegames.com/)
* [GarageGames Professional Services](http://services.garagegames.com/)