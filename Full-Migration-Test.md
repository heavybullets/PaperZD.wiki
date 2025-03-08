<!DOCTYPE html>
<html lang="es-CL">
<head>
</head>
<body>
    <details>
        <summary>OVERVIEW</summary>
					</div>
					<div id="elementor-tab-content-2511" class="elementor-tab-content elementor-clearfix" data-tab="1" role="tabpanel" aria-labelledby="elementor-tab-title-2511"><p>PaperZD exists as an answer for Unreal Engine’s lack of support for 2D based games, and seeks to help its users to easily create complex animated characters, by binding the logic in a similar fashion as it&#8217;s done in usual 3D development, while adjusting the experience to better serve a 2D game.</p><p>The plugin comes with its own “Animation Blueprint” implementation (paired with a custom blueprint compiler) with its own Animation Graph, this allows for easy to follow animation logic for each character or entity.</p><p> </p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/1_Overview.png" /></p><p> </p><p>Support for specialized “Animation Notifies” is also present and can be added to each animation sequence that requires it.</p><p> </p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/2_Overview.png" /></p><p> </p><p>Besides this, a plethora of other 2D specific features are available for the user which will help create rich and complex characters without the fuss of having to manage the timings themselves.</p><p>PaperZD also allows for “Extensions” to be added to the system, which can allow for other types of animation sources to be used with the tool. These extensions can give access to manage skeletal 2d animation sources like “Spine2D”, “DragonBones” or “Creature2D” (or any custom one defined by the user).</p><p>The current version of the plugin (called V2.0) heavily re-writes the old architecture and aims for creating a tool that can serve both big and small projects alike, becoming a pivotal piece of software for any user that aims to develop 2D games in Unreal Engine.</p></div>
				</div>
    </details>
    <details>
        <summary>INSTALLATION</summary>
        If downloaded via the marketplace, installation is already done and the plugin should just be enabled via the “Plugins” menu (An engine restart will be required).</p><p> </p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/3_Installation.png" /></p><p> </p><p>For installing PaperZD as a <b>“Project Plugin”</b>, follow the same steps that on any plugin, simply add the plugin inside a folder called “Plugins” inside your project folder.</p><p>Installation of extensions can be performed by adding “Plugin Extensions”, which are intermediary plugins that give PaperZD the ability to manage other types of animation sources besides Paper2D. Due to the nature of these tools being external to the engine, said extensions cannot be provided in the marketplace and must be installed separately (More information in the <b>“Adding support for custom animation sources”</b> section).</p><p class="quota"><strong>Note for C++ users:<br /></strong>If you require importing and using the PaperZD classes in your game project (like inheriting from PaperZDCharacter or creating custom notifies in c++), then the “PaperZD” module should be added on your project’s “PublicDependencyModules” otherwise a linker error will trigger.</p><p class="quota"><b>Note for v1.0 users:<br /></b>Whenever the system loads an AnimationBlueprint that was created with a previous version (v.1.4.3) for the first time, it will update it and create an “Animation Source” for it, while also re-targeting every AnimSequence to now have said object as parent. Due to the nature of Unreal Engine’s Loading protocols, we cannot force the packages to save and can only mark them dirty, it is up to the user to ensure they are properly saved.</p><p> </p><h4 style="text-align: center;"><b>PLEASE M</b><b>AKE SURE YOU SAVE ALL YOUR CHANGES, FAILURE TO DO SO OR PARTIALLY SAVING THE SEQUENCES BUT NOT THE ANIMATION BLUEPRINT WILL ORPHAN YOUR DATA.</b></h4>
    </details>
    <details>
        <summary>1 - CREATION OF AN ANIMATION SOURCE</summary>
        The first step when creating a new character, is to create what’s called an “Animation Source”. This object works as the source of animations that the AnimationBlueprints can use to render the character and control its playback.

By default PaperZD comes with a <b>“Flipbook Animation Source”</b> which lets the system know how to manage and render flipbook animated characters, but other different sources can be created which can have other features (like being skeleton based and thus, being able to opt-in for blending support).

First, right click on your content browser and go to the “PaperZetaD” section and create a new <b>“Animation Source”</b>:

<img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/4_Creation-of-the-Animation-Source.png" alt="" width="1200" height="428" />

<p class="quota"><b>Note: If there aren’t any extra Animation Sources supported besides Paper2D Flipbooks, the system will now create a new asset, otherwise it will ask you to first identify which type of Animation Source you want to create.</b></p>

With the newly created Animation Source, which we named “MyAnimSource” we will begin the setup of the animations for our character.

<img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/5_Creation-of-the-Animation-Source.png" alt="" width="1201" height="516" />
    </details>
    <details>
        <summary>2 - ANIMSEQUENCE CREATION AND SETUP</summary>
    </details>
    <details>
        <summary>3 - THE ANIMATION EDITOR</summary>
    </details>
    <details>
        <summary>4 - THE ANIMATION BLUEPRINT EDITOR</summary>
    </details>
    <details>
        <summary>5 - THE ANIMATION COMPONENT AND PAPERZDCHARACTER</summary>
    </details>
    <details>
        <summary>6 - ADDING EVENTS AND NOTIFIES TO ANIMATIONS</summary>
    </details>
    <details>
        <summary>7 - CUSTOMIZING ANIMATION OUTPUT WITH ANIMATION NODES</summary>
    </details>
    <details>
        <summary>8 - CREATING MORE COMPLEX BEHAVIOUR WITH STATE MACHINES</summary>
    </details>
    <details>
        <summary>9 - CREATING COMPACT GRAPHS WITH JUMP NODES</summary>
    </details>
    <details>
        <summary>10 - IMPROVING FLOW WITH INTERMEDIATE STATES AND THE PROBLEMS THEY BRING</summary>
    </details>
    <details>
        <summary>11 - IMPROVING ANIMATION FLOW WITH "TRANSITIONAL ANIMATIONS"</summary>
    </details>
    <details>
        <summary>12 - MANAGING PLAYBACK AND PLAYBACK EVENTS</summary>
    </details>
    <details>
        <summary>13 - ADDING SUPPORT FOR MULTI-DIRECTIONAL GAMES (TOP-DOWN, ISOMETRIC, ETC)</summary>
    </details>
    <details>
        <summary>14 - ADDING SUPPORT FOR CUSTOM ANIMATION SOURCES</summary>
    </details>
    <details>
        <summary>15 - CREATING CUSTOM NOTIFIES</summary>
    </details>
    <details>
        <summary>TIPS, TRICKS AND BEST PRACTISES</summary>
    </details>
</body>
</html>
