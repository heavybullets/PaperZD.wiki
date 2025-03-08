<!DOCTYPE html>
<html lang="es-CL">
<head>
</head>
<body>
    <details>
        <summary>OVERVIEW</summary>

			PaperZD exists as an answer for Unreal Engine’s lack of support for 2D based games, and seeks to help its users to easily create complex animated characters, by binding the logic in a similar fashion as it&#8217;s done in usual 3D development, while adjusting the experience to better serve a 2D game.

            The plugin comes with its own “Animation Blueprint” implementation (paired with a custom blueprint compiler) with its own Animation Graph, this allows for easy to follow animation logic for each character or entity.

            <img src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/1_Overview.png" />

            Support for specialized “Animation Notifies” is also present and can be added to each animation sequence that requires it.

            <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/2_Overview.png" />

            Besides this, a plethora of other 2D specific features are available for the user which will help create rich and complex characters without the fuss of having to manage the timings themselves.</p><p>PaperZD also allows for “Extensions” to be added to the system, which can allow for other types of animation sources to be used with the tool. These extensions can give access to manage skeletal 2d animation sources like “Spine2D”, “DragonBones” or “Creature2D” (or any custom one defined by the user).</p><p>The current version of the plugin (called V2.0) heavily re-writes the old architecture and aims for creating a tool that can serve both big and small projects alike, becoming a pivotal piece of software for any user that aims to develop 2D games in Unreal Engine.
    </details>
    <details>
        <summary>INSTALLATION</summary>

        If downloaded via the marketplace, installation is already done and the plugin should just be enabled via the “Plugins” menu (An engine restart will be required).

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/3_Installation.png" />

        For installing PaperZD as a <b>“Project Plugin”</b>, follow the same steps that on any plugin, simply add the plugin inside a folder called “Plugins” inside your project folder.</p><p>Installation of extensions can be performed by adding “Plugin Extensions”, which are intermediary plugins that give PaperZD the ability to manage other types of animation sources besides Paper2D. Due to the nature of these tools being external to the engine, said extensions cannot be provided in the marketplace and must be installed separately (More information in the <b>“Adding support for custom animation sources”</b> section).</p><p class="quota"><strong>Note for C++ users:<br /></strong>If you require importing and using the PaperZD classes in your game project (like inheriting from PaperZDCharacter or creating custom notifies in c++), then the “PaperZD” module should be added on your project’s “PublicDependencyModules” otherwise a linker error will trigger.</p><p class="quota"><b>Note for v1.0 users:<br /></b>Whenever the system loads an AnimationBlueprint that was created with a previous version (v.1.4.3) for the first time, it will update it and create an “Animation Source” for it, while also re-targeting every AnimSequence to now have said object as parent. Due to the nature of Unreal Engine’s Loading protocols, we cannot force the packages to save and can only mark them dirty, it is up to the user to ensure they are properly saved.</p><p> </p><h4 style="text-align: center;"><b>PLEASE M</b><b>AKE SURE YOU SAVE ALL YOUR CHANGES, FAILURE TO DO SO OR PARTIALLY SAVING THE SEQUENCES BUT NOT THE ANIMATION BLUEPRINT WILL ORPHAN YOUR DATA.</b></h4>
    </details>
    <details>
        <summary>1 - CREATION OF AN ANIMATION SOURCE</summary>

        The first step when creating a new character, is to create what’s called an “Animation Source”. This object works as the source of animations that the AnimationBlueprints can use to render the character and control its playback.

        By default PaperZD comes with a <b>“Flipbook Animation Source”</b> which lets the system know how to manage and render flipbook animated characters, but other different sources can be created which can have other features (like being skeleton based and thus, being able to opt-in for blending support).

        First, right click on your content browser and go to the “PaperZetaD” section and create a new <b>“Animation Source”</b>:

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/4_Creation-of-the-Animation-Source.png" alt="" width="1200" height="428" />

        <b>Note: If there aren’t any extra Animation Sources supported besides Paper2D Flipbooks, the system will now create a new asset, otherwise it will ask you to first identify which type of Animation Source you want to create.</b>

        With the newly created Animation Source, which we named “MyAnimSource” we will begin the setup of the animations for our character.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/5_Creation-of-the-Animation-Source.png" alt="" width="1201" height="516" />
    </details>
    <details>
        <summary>2 - ANIMSEQUENCE CREATION AND SETUP</summary>

        The AnimSequence is the object that contains the “Animation” to be rendered, and any metadata pertaining to events inside it (like AnimNotifies). AnimSequences live inside an “Animation Source” and thus, we need to specify one when creating a new Animation Sequence.</p><p>One can create a new Animation Sequence either by right clicking on the content browser and selecting from the drop-down, like in the previous step, or inside the <strong>“Animation Source Editor”</strong>.</p><p>When creating an AnimSequence from the drop-down the system will ask the user to specify to which Source this sequence should be attached. The type of the AnimSequence to be created depends on the Animation Source you select, selecting an Animation Source for Paper2D Flipbooks will create a specialized AnimSequence for them, the user doesn’t need to worry about it.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/6_AnimSequence-creation-and-setup.png" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/7_AnimSequence-creation-and-setup.png" alt="" width="1198" height="358" />

        We’ll call this AnimSequence “MyFirstAnimSequence”

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/8_AnimSequence-creation-and-setup.png" alt="" width="1194" height="562" />

        After that, double click on either your <strong>Animation Source</strong> or your <strong>AnimSequence</strong>, to enter the Animation Editor.
    </details>
    <details>
        <summary>3 - THE ANIMATION EDITOR</summary>

        When first opening the asset, you’ll find yourself with the following view:

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/9_The-Animation-Editor.png" />

        To the left, an asset browser will display all the <strong>AnimSequences</strong> that are currently parented to this <strong>Animation Source</strong>, a single one should be displayed if you proceeded with the creation of your first AnimSequence in the previous step

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/10_The-Animation-Editor.png" alt="" width="1198" height="1243" />

        Clicking on this Animation Sequence will open the asset for edition, you should see a new tab appearing on the bottom-center part of the screen.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/11_The-Animation-Editor.png" />

        To the right side of the screen the “Asset Details” tab should also have been filled with the pertaining information of your AnimSequence.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/12_The-Animation-Editor.png" alt="" width="1080" height="1266" />

        Now, let&#8217;s specify the Flipbook that we want to use for rendering this sequence, we’ll use the Paper2D example content project animations, and select the “Idle” animation. After we select the animation, the Viewport and Timeline on the center should reflect the newly created Animation

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/13_The-Animation-Editor.png" alt="" width="1091" height="873" /></p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/14_The-Animation-Editor.png" />

        <span style="font-weight: 400;">We now have a simple animation sequence setup, we can proceed and create another one for the “walking” behavior. Instead of creating it from the content browser, we can create one directly in this editor, by clicking on the “+Add New” button on top of the AnimSequence list.</span></p><p><span style="font-weight: 400;">This will create and select a new AnimSequence with a default new name</span>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/15_The-Animation-Editor.png" />

        <span style="font-weight: 400;">We can then set its Flipbook to be the “Walking” animation</span>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/16_The-Animation-Editor.png" /></p><p> </p><p class="quota"><b>NOTE: By default the AnimSequences created via this method are stored in a folder called “AnimSequences” which will be created on the same level as the Animation Source. This behavior can be changed in the “PaperZD Editor” section in the Project’s settings.</b></p><p>We can also proceed to rename our Animation Sequences with a more recognizable name, let’s call them “Idle” and “Walk” respectively. Renaming can be done in the Animation Editor by simply clicking the animation and pressing <strong>“F2”</strong>.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/17_The-Animation-Editor.png" alt="" width="1055" height="527" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/18_The-Animation-Editor.png" alt="" width="1032" height="1038" />

        With this we have the backbone for creating our animation logic, while there are other things we can do in this part of the editor, we’ll get back to those in later chapters.</p><p><span style="font-weight: 400;">For now, we will create our Animation Logic, by creating a new Animation Blueprint that uses our Animation Source as base. As always, right click on your content browser, and select the following option (when prompted, choose your Animation Source as base).</span>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/19_The-Animation-Editor.png" />

        <span style="font-weight: 400;">We’ll call it “</span><b>MyAnimBP</b><span style="font-weight: 400;">”</span>

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/20_The-Animation-Editor.png" alt="" width="1201" height="638" />

        <span style="font-weight: 400;">This asset will open the “</span><b>Animation Blueprint Editor</b><span style="font-weight: 400;">”
    </details>
    <details>
        <summary>4 - THE ANIMATION BLUEPRINT EDITOR</summary>

        When opening the Animation Blueprint Editor for the first time, you’ll see a familiar Blueprint Editor window, with an Event Graph and an added “Animation Graph”</span>

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/21_The-Animation-Blueprint-Editor.png" alt="" width="1203" height="486" />

        <span style="font-weight: 400;">Double clicking the Animation Graph enables you to modify the logic that the blueprint will follow to render the final animation.</span>

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/22_The-Animation-Blueprint-Editor.png" alt="" width="1203" height="487" />

        <span style="font-weight: 400;">As a simple approach, we will use a “Select” node to switch between our two already created animations, depending on the velocity of the Character, displaying the </span><b>Walk</b><span style="font-weight: 400;"> animation when moving and the </span><b>Idle</b><span style="font-weight: 400;"> animation when not.</span>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/23_The-Animation-Blueprint-Editor.png" />

        <span style="font-weight: 400;">Other nodes can also be used to specify more complex behavior, like using animation state machines. Those we’ll be explained in later chapters.
    </details>
    <details>
        <summary>5 - THE ANIMATION COMPONENT AND PAPERZDCHARACTER</summary>

        With the animation logic created, we need to now specify that we want to use it with our character, for this PaperZD comes with a <b>“PaperZDAnimationComponent” </b>that can be added to any Class/Object to drive their animations.</p><p>The Animation Component requires the following data to be set to ensure correct behavior.</p><ul><li>AnimInstanceClass: This is the class of the Animation Blueprint you have created and that you wish to use for driving the animations of this component.</li><li>RenderComponent: The PrimitiveComponent that will be rendering the actual animation, for default behaviors (using Paper2D), this should be a <b>FlipbookComponent</b>.</li></ul><p class="quota">Note: The RenderComponent should be compatible with the AnimationBlueprint that you specified.</p><p>For default Paper2D characters, PaperZD comes with a<strong> PaperZDCharacter</strong> that already sets up the RenderComponent to the main <strong>PaperFlipbook</strong>. If your goal is to create a simple Paper2D character, then inheriting from this class is a good option.</p><p>For example purposes, we’ll grab a default PaperZD Character and create a subclass of it. The character will simply route the Left/Right inputs

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/24_The-Animation-Component-and-PaperZDCharacter.png" alt="" width="1194" height="759" />

        and we’ll set the AnimInstanceClass to point to our created Animation Blueprint.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/25_The-Animation-Component-and-PaperZDCharacter.png" alt="" width="1034" height="450" />

        If we now hit play, we should be able to see the animation changing between walk/Idle when moving and standing still.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/26_The-Animation-Component-and-PaperZDCharacter.png" /><
    </details>
    <details>
        <summary>6 - ADDING EVENTS AND NOTIFIES TO ANIMATIONS</summary>

        For having rich animations, you not only need to be able to correctly display the animation in the correct time and situation (which we accomplished by using the Animation Blueprint), but you also need to be able to play effects, trigger events and play sounds at very precise timings.</p><p>For this, PaperZD comes with its own <strong>“AnimNotify”</strong> system, similar to the one that comes with the Engine.</p><p>Opening the “Walk” animation sequence should display the animation editor that we used previously, below the viewport, there’s a <strong>“Timeline”</strong> that we can use for setting up events.</p><p>In this timeline, you can add as many AnimNotifies and NotifyStates as you want. The plugin comes with some default ones, but you can always create custom Blueprint and C++ subclasses to create your own behavior.</p><p>For illustrating the point, we’ll create a <strong>“Source AnimNotify”</strong>, which is a type of Notify that lives inside the <strong>AnimationSource</strong> and it can be implemented by any Animation Blueprint that inherits from this source.</p><p>Right click on the timeline, and click <strong>NewNotify</strong>, filling the name when prompted, let&#8217;s call it “Footstep”

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/27_Adding-events-and-notifies-to-animations.png" alt="" width="1202" height="535" />

        We’ll move it to the correct place (just when the foot hits the floor) and then we’ll create another <strong>Footstep</strong> notify, by selecting from the already created ones.

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/28_Adding-events-and-notifies-to-animations.png" alt="" width="1201" height="490" />

        <span style="font-weight: 400;">The timeline should look like this:</span>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/29_Adding-events-and-notifies-to-animations.png" />

        Normally, just setting the notify and correctly configuring it would be enough, but <strong>Source Notifies</strong> need to be implemented by the Animation Blueprints that derive from this Source.</p><p>If we go back to our Animation Blueprint, by simply clicking the top-right selector hotlink, we will see that the Animation Blueprint has automatically created a new function for us.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/30_Adding-events-and-notifies-to-animations.png" alt="" width="787" height="906" />

        Source Notify Functions will automatically be created on every child Animation Blueprint and they will all share the same naming convention: <strong>Receive Notify: </strong>.</p><p>We’ll simply double click on this function and put some really simple behavior for now.

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/31_Adding-events-and-notifies-to-animations.png" alt="" width="1203" height="487" />

        If we compile and play, we should be able to see the behavior being triggered at the correct times.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/32_Adding-events-and-notifies-to-animations.png" />
    </details>
    <details>
        <summary>7 - CUSTOMIZING ANIMATION OUTPUT WITH ANIMATION NODES</summary>

        The animation graph comes with a set of “Animation Nodes”, that tell the system which animation it should use at a specific time. In previous chapters we’ve used the <strong>“Select Animation by Bool”</strong> to select between two outputs depending on a boolean value.</p><p>An important note is that the “Animation Pin” that goes inside the node (drawn like a papercut character), can be the output of any Animation node, these nodes can be concatenated to create complex behavior and switch between nodes.</p><p>An example follows:

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/33_Customizing-animation-output-with-Animation-Nodes.png" />

        The output of an animation node can only be connected to a single animation pin, this is to ensure that the “Update” sequence runs as intended and doesn’t trigger multiple times. If you want to use the output of the same node multiple times (like using a state machine in different places), you’ll need to use the <strong>“CacheAnimation”</strong> node as follows.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/34_Customizing-animation-output-with-Animation-Nodes.png" /></p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/35_Customizing-animation-output-with-Animation-Nodes.png" />

        This example is illustrative, the same output can be used as many times as needed, as we are only obtaining the cached version of it and only updating it once.</p><p>Another point of interest is that each animation node has settings that can be changed to modify how they behave, let&#8217;s take the “Play Idle” node as an example.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/36_Customizing-animation-output-with-Animation-Nodes.png" alt="" width="1194" height="601" />

        You can see that you can actually change different values like the PlayRate, whether to start the animation from the beginning or another playback position and even if we should loop the animation. This variables can actually be made “dynamic” by selecting on the <strong>checkbox</strong> that is to the right, which will create a new <strong>PIN</strong> on the node, which you can then bind to dynamic variables and logic into the Animation Graph

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/37_Customizing-animation-output-with-Animation-Nodes.png" alt="" width="1194" height="591" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/38_Customizing-animation-output-with-Animation-Nodes.png" alt="" width="1196" height="551" />

        In this specific case, we could change how quick the Idle animation would play, and make it run slower if the character is tired or even pause it entirely.</p><p>There are multiple nodes and settings, to ensure the animations work as intended with the least amount of code as possible.
    </details>
    <details>
        <summary>8 - CREATING MORE COMPLEX BEHAVIOUR WITH STATE MACHINES</summary>

        In previous chapters we created a very simple 2 state animation character that simply switched between animations depending on its velocity. While this was easy to follow, it doesn’t scale well and the more the character increases in size, the more complex the animation logic becomes.</p><p>For these instances, PaperZD comes with a custom <strong>StateMachine</strong> node that is optimized for 2D usage. Let’s improve our walking character and migrate the logic into a new state machine.</p><p>First, we’ll create a new StateMachine node on the Animation Graph, we’ll call it <strong>“Locomotion”</strong> for the purpose of this example.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/39_Creating-more-complex-State-Machines.png" alt="" width="1204" height="600" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/40_Creating-more-complex-State-Machines.png" alt="" width="1198" height="610" /></p><p> </p><p class="quota">Note: As any other Animation Node, the state machine can be outputted to any other node and concatenated as we did in the previous chapter.</p><p>Double clicking the state machine allows us to modify its underlying graph, inside of it we’ll find a single “Out” node, that serves as the root of the state machine, from here we can start building our logic.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/41_Creating-more-complex-State-Machines.png" alt="" width="1197" height="671" />

        We will recreate the logic of the previous chapters first, for this we’ll drag from the Out node and put a <strong>“State”</strong>, this will be our Idle.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/42_Creating-more-complex-State-Machines.png" alt="" width="1203" height="756" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/43_Creating-more-complex-State-Machines.png" alt="" width="813" height="547" />

        Double clicking on the state we’ll bring us to the state’s internal animation graph, which works just like the root graph we’ve been using; here we’ll simply put a <strong>“Play Idle”</strong> node.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/44_Creating-more-complex-State-Machines.png" alt="" width="1197" height="616" />

        After that, exiting this animation graph back to the state machine, we’ll dragon from the edges of the state and create another <strong>State</strong>, we’ll call it Walking.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/45_Creating-more-complex-State-Machines.png" alt="" width="1007" height="783" />

        As you can see, an intermediate node has also been created, this is the <strong>Transition</strong> that will govern the logic that will trigger the state traversal from <strong>Idle</strong> to <strong>Walking</strong>. We’ll double click here and put the same logic we had on the previous example.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/46_Creating-more-complex-State-Machines.png" />

        With this the Idle will change onto “Walking” whenever this condition is evaluated to <strong>true</strong>. We’ll need another condition for going back to Idle again, so we’ll drag from the edges of the <strong>Walking</strong> node onto <strong>Idle</strong> and put the reverse condition, also putting a <strong>Play Walk</strong> node on the state’s internal animation graph

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/47_Creating-more-complex-State-Machines.png" alt="" width="1201" height="763" /></p><p><img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/48_Creating-more-complex-State-Machines.png" alt="" width="1189" height="447" />

        If we now press play, we can see how the state machine works exactly as the example in the previous chapters. We’ll expand on them now, but first need to modify our character and add some extra sequences.</p><p>First we’ll create the other animation sequences that we are missing, these are: <strong>Jump, Fall, Run, AirTrans.</strong>

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/49_Creating-more-complex-State-Machines.png" alt="" width="1198" height="338" />

        And we’ll add a simple “boolean” into our character, that changes a “IsRunning” variable. This action should also change the character’s movement max speed, but we’ll leave that out as we’re only interested in rendering rather than gameplay code. Inside the character we will add a Run mechanic and a Jump mechanic.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/50_Creating-more-complex-State-Machines.png" alt="" width="1128" height="696" />

        We’ll also go to our Animation Blueprint’s event graph and create a variable for our character, so we can query it when needed. We&#8217;ll use the event <strong>OnInit</strong> that gets called whenever the Animation Instance (class that this blueprint builds into) gets created.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/51_Creating-more-complex-State-Machines.png" />

        Now, we can go into the state machine’s node <strong>Walk</strong> and change its internal animation graph to display either <strong>Walk or Run</strong> depending if the character is running

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/52_Creating-more-complex-State-Machines.png" alt="" width="1197" height="570" />

        If we press play now, we’ll see that the character changes behavior and alternates not only between being Idle or Moving, but it can distinguish if it should run or walk. The logic for this is tightly packed in easy to modify sections and modularized, which ensures that it&#8217;s as easy to iterate as it was to create.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/53_Creating-more-complex-State-Machines.png" />
    </details>
    <details>
        <summary>9 - CREATING COMPACT GRAPHS WITH JUMP NODES</summary>

        We’ve used the state machine to drive the animations of our character in a standard way, the features we’ve seen up until now are shared with the default behavior from the state machines present on the Engine’s Animation Blueprints, but there are some 2D specific features that we can use to make 2D development easier and more manageable, and to overcome hurdles that come with the nature of frame by frame animations like Paper2D flipbooks are.</p><p>We will learn about these features while continuing the development of our character, by adding a <strong>Jump</strong> functionality to it, first we’ll want to make sure our Character can jump, for that we’ve already added the needed code in the previous chapter.</p><p>Imagine having a very big animation state machine driving your character, and you want to add airborne animations to it. Airborne animations can happen at almost any state, and if the animation graph is big enough, this would mean you need to create a connection from every state to an <strong>Airborne</strong> state if you wanted to keep the behavior on the same graph. While it is true that there are multiple ways to implement the jumping (like creating a separate state machine for it, and then switching between them on the root animation graph), we’ll approach this by implementing the <strong>Jump</strong> functionality on the same graph, as a matter of example.</p><p>PaperZD comes with <strong>JumpNodes</strong>, which are “shortcut” nodes that you can put wherever in your state machine that can be triggered by code to force the state machine to go to said node. These nodes are useful for interrupting the state machine usual flow for things like being damaged or, like in this case, jumping or being airborne, while still keeping the logic inside the same state machine.</p><p>We’ll first create the logic of our <strong>Airborne</strong> states, for this we’ll first create a <strong>JumpNode</strong> called <strong>“Airborne”</strong>, the name is important as it is the identifier used for later triggering said jump.</p><p>Add a JumpNode by simply right clicking and adding a node as you would do a state or a conduit, then change the name to “Airborne”.

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/54_Creating-compact-graphs-with-Jump-Nodes.png" alt="" width="1201" height="543" /></p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/55_Creating-compact-graphs-with-Jump-Nodes.png" />

        After that we want to create the jumping logic: When starting a jump (or being airborne) we’ll first run the <strong>Jump</strong> animation (even though we could have just fallen), we’ll explain this after the base logic is completed.</p><p>After Jumping, one would start falling (after the apex completes), we’ll add the <strong>Falling</strong> state. Passing from <strong>Jumping</strong> to<strong> Falling</strong> happens when the upwards velocity of the fall becomes negative (meaning we are falling and not going up). Finally we reach the “grounded” states, either walking or Idle, we’ll connect to <strong>Walking</strong>, as it’s more likely we’ll be moving and not perfectly still, but this could change depending on how the landing logic works in a game.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/56_Creating-compact-graphs-with-Jump-Nodes.png" />

        We’ll also put the Jumping and Falling animations in their respective states, making sure the <strong>Play Animation Nodes</strong> are set to <strong>not loop</strong>, as these animations were made with this in mind.

        <img loading="lazy" class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/57_Creating-compact-graphs-with-Jump-Nodes.png" alt="" width="1199" height="402" />

        Inside the link between <strong>Jumping</strong> to<strong> Falling</strong>:

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/58_Creating-compact-graphs-with-Jump-Nodes.png" />

        And inside the link between <strong>Falling</strong> to <strong>Walking:</strong>

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/59_Creating-compact-graphs-with-Jump-Nodes.png" />

        By default, Animation Blueprints have <strong>“Allow Transitional States”</strong> setting enabled on their class defaults. This makes the state machine continue evaluating the states until a stable one is found. In the example above, if your character falls (without jumping), the state machine will first evaluate the <strong>Jump</strong> state, and right away evaluate the transition and move to the <strong>Falling</strong> state, as the velocity is negative; the state machine would then stop there, as no other transitions are available and <strong>the Falling state would render, the Jump state won’t.</strong> The <strong>Jump</strong> state in this example becomes a<strong> transitional state</strong>, which helps create a more compact state machine, removing the need of extra connections by allowing the state machines to flow naturally to their stable state.</p><p>Now that the State machine is ready, we simply need to trigger the <strong>JumpNode</strong> by getting the <strong>AnimInstance</strong> that is stored on our <strong>Animation Component.</strong> As explained before the AnimInstance is the instance of the <strong>Animation Blueprint</strong> we’re building and that it&#8217;s used to drive the animations of the component.</p><p>In our character’s blueprint we will add the following nodes, to detect Jump and Falling behavior, both of them will trigger the same JumpNode and the state machine will do the rest.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/60_Creating-compact-graphs-with-Jump-Nodes.png" />

        If you test now, the character will have a Jump/Fall animation setup, but it will have no intermediate animation and will look very stiff.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/61_Creating-compact-graphs-with-Jump-Nodes.png" />
    </details>
    <details>
        <summary>10 - IMPROVING FLOW WITH INTERMEDIATE STATES AND THE PROBLEMS THEY BRING</summary>

        Skeleton animations have a distinct advantage over frame by frame animations and frameworks like Paper2D, these allow for the animations to blend naturally between states, and make sure the flow of the action never feels too cut. Frame by frame animations, because of their very nature, cannot blend naturally and the “blending” animation needs to be added as an extra asset that will play in between 2 animations.</p><p>While PaperZD has support for blending of skeletal animation sources (assuming the extensions are set up), it also has some tools to add intermediate animations in an easy manner, creating rich characters that flow extremely well, while keeping the graph side at a manageable size.</p><p>In the previous chapter, we added a Jump/Fall behavior which looked stiff because it lacked the intermediate state. We’ll first see how an intermediate animation would be added normally without the use of <strong>“Transitional Animations”</strong>, to see why adding intermediate states is not sustainable.</p><p>For reference, we will add an extra intermediate state between the <strong>Jump</strong> and <strong>Fall</strong> animation, that we will call <strong>JumpApex</strong>.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/62_Improving-flow-with-Intermediate-states-and-the-problems-they-arise.png" alt="" width="1199" height="566" />

        The link between <strong>Jumping</strong> to <strong>JumpApex</strong> is the same one as we had before, it triggers when the upwards velocity becomes negative. Inside the JumpApex we add the <strong>AirTrans</strong> animation sequence and we make sure it&#8217;s set to <strong>non-looping.</strong> This last point is important.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/63_Improving-flow-with-Intermediate-states-and-the-problems-they-arise.png" />

        After that, we need to set the transition between <strong>JumpApex</strong> and falling. Because this is an intermediate animation, we want to stop playing this animation when its playback is complete, for this we can query the <strong>Anim Player</strong> that lives inside the AnimInstance that this class compiles into. The Anim Player will be explained in more detail in later chapters, but as a quick explanation, it’s the object responsible for driving the playback of the animations inside the blueprint.</p><p>We go inside the transition and trigger the rule when the Animation Player’s progress gets close enough to completion.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/64_Improving-flow-with-Intermediate-states-and-the-problems-they-arise.png" />

        We’ll also need to add a check against the current <strong>AnimSequence</strong> that’s rendering is actually the <strong>AirTrans</strong> one. This is because we enabled <strong>“Transitional States”</strong>, and these tests will run before actually rendering our transition animation, meaning that the <strong>PlaybackProgress</strong> will be stuck at <strong>1.0</strong> due to the <strong>Jump</strong> animation still being rendered.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/65_Improving-flow-with-Intermediate-states-and-the-problems-they-arise.png" /></p><p> </p><p class="quota">Note: It’s important that the animation is set to non-looping, as the playback progress could loop before we trigger this rule, this is especially true in low framerate environments.</p><p class="quota">Note2: The animation player can manage multiple animations at the same time, the Playback Progress will refer to the animation with the biggest weight that is being processed currently. This is not something that non-blendable animation sources (like Paper2D Flipbooks) need to take into consideration, as blending is not available and thus, there’s only one animation running at any time.</p><p>With this setup, we now can see how the flow of the character improves dramatically due to the intermediate animation, but this also brings a new issue. What happens if we’re in the middle of the <strong>AirTrans</strong> animation and suddenly hit the floor? The animation would still continue playing until it reaches the end, as per the transition rule. We need to add an extra check for being grounded. The animation logic starts to bloat and the more intermediate states we want to add to make a richer character, the more the graph becomes unmanageable.</p><p>We can fix this issue by replacing these intermediate states with a custom feature from PaperZD:<strong> Transitional Animations</strong>.
    </details>
    <details>
        <summary>11 - IMPROVING ANIMATION FLOW WITH "TRANSITIONAL ANIMATIONS"</summary>

        As we saw in the previous chapter, adding intermediate animations is a cumbersome process that requires adding more states (and thus more logic) to an animation graph which in turn bloats it extremely quickly, making it really hard to debug and manage for even medium-sized projects. PaperZD comes with a feature that attempts to solve this: <strong>Transitional Animations.</strong></p><p>Transitional animations work by enabling the user to add a custom and optional animation graph on a <strong>transition node</strong>, this transitional graph runs a <strong>single loop</strong> of an animation and <strong>cannot</strong> have internal state machines, it’s meant to be a simple graph for filling the animation data required in between. When the single loop of the animation completes, the system will continue rendering the <strong>state</strong> node <strong>Animation Graph.</strong></p><p>Transitional animations are “optional” in nature, and if the target state they point to stops being the active one, they stop rendering. Only the last transitional graph will run, as an <strong>“introduction”</strong> to the target state it points to.</p><p>Let’s first go back a few steps, from before we added the intermediate state.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/66_Better-flow-and-control-with-Transitional-Animations.png" alt="" width="1198" height="562" />

        Adding a transitional graph is easy, simply click on the transition that you want to animate, in this case the <strong>Jumping to Falling</strong> transition, and click <strong>“Use transitional animations”</strong> on its details panel. You’ll see that the transition itself changes its icon, to reflect the change and showing that it’s being animated.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/67_Better-flow-and-control-with-Transitional-Animations.png" />

        Now we can click on the<strong> “Open Animation Graph”</strong> button that is at the side of the checkbox we enabled. We’ll enter an animation graph. Let’s add the <strong>AirTrans</strong> animation sequence to it.

        <img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/68_Better-flow-and-control-with-Transitional-Animations.png" /></p><p> </p><p class="quota">Note: You’ll see that inside this graph, you will be unable to add state machines and set the animations to loop. Every animation in this graph is meant to have an end, and thus, looping will be disabled.</p><p>With this, the transitional animation has been correctly set up, no more code nor configuration is needed. If you run the example now, you’ll see that the character works just as before, but it now also aborts the transitional animation when touching the ground before it finishes.</p><p>Transitional animations are a key feature of PaperZD and a very powerful way to give more life and movement to a character without increasing the complexity of the animation graph.
    </details>
    <details>
        <summary>12 - MANAGING PLAYBACK AND PLAYBACK EVENTS</summary>

        There comes times when adding animations is not enough to implement certain features of a game, and a more granular control of the playback is required. Because of this, multiple ways of managing the playback of the animations are present, to enable users to accomplish their goals as easily as possible.</p><p>As shown before, Playback rate can be managed in a “per-node” instance on the Animation Graph.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/69_Managing-playback-and-playback-events.png" alt="" width="1189" height="597" />

        With this one could implement <strong>“climbing ladder”</strong> animations depending if the character is moving or not, like old platformers, by pausing the animation when not moving or even reversing it when going down the ladder.</p><p>Sometimes though, more global control is needed, and adding a variable on every <strong>Play Node</strong> wouldn’t be scalable enough, in these situations it’s more sensible to directly interface with the <strong>AnimPlayer.</strong></p><p>PaperZD’s playback control is centralized via a central object that works as the <strong>Playback manager</strong> which ticks animation nodes, triggers notifies and calls events pertaining to the state of the animation sequences being run. You can access this object by simply calling the following node:

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/70_Managing-playback-and-playback-events.png" alt="" width="1195" height="350" />

        This object comes with a set of interesting callbacks and events for managing the global state of the playback of animations.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/71_Managing-playback-and-playback-events.png" alt="" width="1190" height="474" />

        Using this object, you can easily pause the playback, change the playback mode (forward or reversed) and query the current state of rendering (knowing the time of the current animation, which animation is playing, etc).</p><p class="quota">Note: Certain calls like the current animation or animation time, only take into account the biggest weighted animation on the mix. This is only important on skeleton and blending enabled animation sources, as those can mix multiple animations into a final blend.</p><p>The AnimPlayer also comes with a set of events that get automatically called during playback:

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/72_Managing-playback-and-playback-events.png" alt="" width="1197" height="688" />

        Two of these are already implemented by the Animation Instance and can be overridden directly:

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/73_Managing-playback-and-playback-events.png" alt="" width="1187" height="710" />

        These events (specifically “Playback Complete”) are how the <strong>Transitional Graphs</strong> detect that the transitional animation has finished its playback. You can bind or implement them to be notified when the rendering of an animation changes.
    </details>
    <details>
        <summary>13 - ADDING SUPPORT FOR MULTI-DIRECTIONAL GAMES (TOP-DOWN, ISOMETRIC, ETC)</summary>

        Up until this point we’ve shown how to animate a sidescroller game. These kinds of games usually just have 2 views (left/right) and will realistically only use one animation per “state” of the player, the reversed direction usually is mirrored. In practice this means that for every one action, there’s only one “animation” that needs to be rendered.</p><p>Obviously this isn’t always the case, and other types of 2D games exist that in fact, require multiple animations for different directions of the same action.</p><p>Games like top-down, isometric, boomer-shooters heavily rely on simulating a fake 3d animation by drawing the same animation multiple times in different angles, and then placing them depending on an angle variable. This already presents a big challenge in the art department by increasing the work by 4 or even 8 times, depending on how many directions are being shown. Obviously when implementing the animations, we would rather streamline the process of adding directionality as much as possible.</p><p>Usually the answer that engines and tools present to users that need to add directionality to their sprite, is either force them to create “Blend Spaces” and setup every animation on a graph, or forcing them to change the animations by code; both of which require too much time to configure and increases the amount of time the user would stay in this section, thus increasing the cost of these projects.</p><p>PaperZD streamlines this step as much as possible and presents a powerful feature that can help in these situations: <strong>Multi-Directional Sequences.</strong></p><p>Because AnimSequences are an abstraction of an animation to play, and strictly speaking, every rotation of an animation still is the same animation (for the game’s purposes), we added the ability to add “rotations” inside a sequence.</p><p>As an example, we will go into our Animation Source and create a new Animation Sequence, we will call it <strong>“MyDirectionalSequence”.</strong></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/74_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1026" height="624" /></p><p>If we open this new Sequence and see its details on the right, we will see a checkbox that says <strong>“Multi-Directional Sequence”</strong></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/75_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1201" height="542" /></p><p>Clicking on it will show the directionality widget, used for setting up the directional information of the AnimSequence</p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/76_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1183" height="883" /></p><p>You’ll see that this new widget contains 4 corners, and the bottom “Animation Data” has been replaced by <strong>“Animation Node 0”</strong>. The golden section is the currently selected direction, clicking on another square will select that position</p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/77_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1185" height="882" /></p><p>We can also modify the number of directions and even the offset angle of them</p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/78_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1196" height="830" /></p><p>Because the example project doesn’t contain a top-down animation, we’ll use the flipbooks we already have for demonstration purposes. Set the directionality to N = 4, and fill the directions with different animations.</p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/79_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1172" height="1125" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/80_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" alt="" width="1125" height="1095" /></p><p class="quota">Note: Directional sequences are meant to represent the same animation, and thus, assumes that all of the sequences have the same length. The length of the sequence will be inferred by the first node (Node 0).</p><p>If we focus on the widget and hold the shift key we can move around the preview node that will display which animation would be displayed depending on the angle we’re inputting to the sequence.</p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/81_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" /></p><p>In this case, even if the selected node is the right one (Jump), we’re displaying the top one (Fall).</p><p>The resulting AnimSequence can then be used, the notifies will be triggered as normal and the flipbook to use for rendering this animation will change depending on a directional input that we must provide.</p><p>Going back to the <strong>Animation Blueprint</strong>, we will now let the<strong> Animation Graph</strong> know which direction we want the system to render the animation (and thus, which flipbook will be displayed). For this we simply concatenate a <strong>“Set Directionality”</strong> node, that will set up the correct metadata for the correct animation data to be evaluated.</p><p>We will use the character’s velocity as the directionality input to the node, this is a <strong>FVector2D</strong> that will mirror the <strong>green preview node</strong>. This input can be whatever your project needs, for example:</p><ul><li>The angle difference between the camera and the forward direction of an enemy (for boomer shooters).</li><li>The actor forward vector for top-down games.</li><li>Last non-zero velocity.</li><li>Or even be a value to be used for simply rendering different animations (like sprites having different states that change), it can be non-directional information (although the system is made with directionality in mind to give users an easier time creating those games).</li></ul><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/82_Adding-support-for-multi-directional-games-top-down-isometric-etc.png" /></p><p class="quota">Note: Changing directions won’t reset the playback time of the animation.</p><p>With this we have added directionality to our character. The directionality information is made per-character and not per-animation which ensures that set-up is fast. The system will not fail if a non-directional sprite is presented even if directionality is set.</p><p>This way of implementing the characters should be fast to iterate, simply add as many directional animations as needed, then feed the angle in which you are “rendering” the animation, the system will select the correct animation to render for you.
    </details>
    <details>
        <summary>14 - ADDING SUPPORT FOR CUSTOM ANIMATION SOURCES</summary>

        PaperZD is coded in an “agnostic” way, using different objects to abstract the functionality without assuming anything about the nature of them. Because of this, PaperZD can be made compatible not only with <strong>Paper2D</strong> but with potentially any other external animation source, even skeletal animations like <strong>Spine2D</strong> or <strong>Creature2D.</strong></p><p>By default PaperZD adds Flipbook support as this comes bundled with the engine, but any other animation source cannot be bundled with the plugin due to them not necessarily existing in the engine.</p><p>Because of this, PaperZD needs to be “extended” with other plugins that can give external support to any Animation Source that you want to support.</p><p>A good example is Spine2D support: <strong>PaperZDForSpine2D</strong> is a plugin that extends the rendering classes, installing this plugin alongside of <strong>PaperZD</strong> and <strong>Spine2D,</strong> will give you access to new Animation Sources and new animation sequences and features for use with Spine2D characters.</p><p>If you want to code your own support module or plugin, simply check the flipbook support added to PaperZD, for this you need to create child classes for the following:</p><ul><li>PaperZDAnimSequence</li><li>PaperZDAnimationSource</li><li>PaperZDAnimPlaybackHandle</li></ul><p>With these classes implemented, you can tell PaperZD how to handle and even render the animation sources, and even let it know if the animation source supports blending (and thus, enabling blending nodes for it).</p><p>The support is given “as is” and changes in the external plugin can destroy the support as we don’t have a way of knowing nor handling the changes that external plugins decide to make.
    </details>
    <details>
        <summary>15 - CREATING CUSTOM NOTIFIES</summary>

        You can create your own notifies by inheriting from <strong>PaperZDAnimNotify</strong> and <strong>PaperZDAnimNotifyState.</strong> These notifies can be shared through different animation sources and are a great place to build common functionality.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/83_Creating-custom-notifies.png" alt="" width="1199" height="416" />

        If we create a notify called “MyNotify”, and then going to the Animation Timeline, we’re able to see that it exists.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/84_Creating-custom-notifies.png" alt="" width="1199" height="517" />

        These blueprint objects will work as any normal blueprint, but will have access to a method <strong>“OnReceiveNotify”,</strong> and Start/End events when it&#8217;s a <strong>State Notify.</strong>

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/85_Creating-custom-notifies.png" alt="" width="1197" height="394" />

        Adding public variables on this blueprint, will enable you to modify their values directly on the timeline.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/86_Creating-custom-notifies.png" alt="" width="1201" height="649" /></p><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/87_Creating-custom-notifies.png" />

        When implementing the notify events, a member called <strong>“OwningInstance”</strong> will be given to you, this is the AnimInstance that is calling this notify. This object can be null if called from the editor.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/88_Creating-custom-notifies.png" alt="" width="1163" height="725" />

        If needed, you can obtain the <strong>“Render Component”</strong>, that is used to render the animations, which you can use to add sounds, particles, or even debug boxes for displaying.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/89_Creating-custom-notifies.png" alt="" width="1171" height="577" />

        In the following example, we use the Render component location to identify where a sound should be played while playing the game. In Editor logic we draw a debug box, that will only be displayed during the Animation Source Editor window. This can be useful for creating “Hitboxes” that are drawn on the editor window (so we can adjust them as needed), while the game-behavior would actually apply the Hitbox without showing it.

        <img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/90_Creating-custom-notifies.png" alt="" width="1190" height="623" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/91_Creating-custom-notifies.png" alt="" width="1191" height="594" /></p><p>
    </details>
    <details>
        <summary>TIPS, TRICKS AND BEST PRACTISES</summary>
        
        In this section, we’ll share assorted information that couldn’t be added on other chapters.</p><ul><li>Animation blueprints can be made to ignore time dilation, this is specially useful if you need to add slow-motion effects without changing the framerate of your game. Value can be changed on the <strong>Animation Blueprint’</strong>s class default data.</li></ul><p><img class="aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/92_Tips-Tricks-and-Best-Practices.png" /></p><ul><li>Don’t call custom events of the animation blueprint directly from the character if you can avoid it. If for some reason there’s an event on the character that needs to trigger something on the Animation Blueprint, then either poll it on the <strong>Animation Blueprint</strong>, or bind a delegate inside the <strong>OnInit</strong> method and handle the event there.</li></ul><ul><li>You can be notified when a specific State on the StateMachine gets called. When clicking on the State, you can input an “Event Name”, creating a custom event on the Animation Blueprint and then putting said name on that field will ensure the event gets called. This is extra useful for changing behaviors that are bound to an event (example, not being able to move while on the damaged state, and then giving back control).</li></ul><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/93_Tips-Tricks-and-Best-Practices.png" alt="" width="414" height="301" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/94_Tips-Tricks-and-Best-Practices.png" alt="" width="1201" height="435" /></p><ul><li>When adding notifies to modify some state of the game (like removing movement capabilities due to charging your attack), don’t assume the actions are gonna complete. It could happen that while charging, your character suddenly becomes airborne, overriding the charging behavior and thus the “Give back control to the player” notify never happens, softlocking your game. For these events the best way to go is to implement the “State End” or “OnAnimSequenceUpdate” calls and make sure the control is given back to the player.</li></ul><ul><li>PaperZD has full <strong>Sequencer</strong> support, and can be used to create Level and Master Sequences; AnimNotifies will also be triggered on it.</li></ul><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/95_Tips-Tricks-and-Best-Practices.png" alt="" width="1199" height="475" /></p><p><img loading="lazy" class="min-img aligncenter" src="https://www.criticalfailure-studio.com/wp-content/uploads/2022/06/96_Tips-Tricks-and-Best-Practices.png" alt="" width="1199" height="229" />
    </details>
</body>
</html>
