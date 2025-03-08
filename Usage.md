# Creating Animation Objects
## Creation of Animation Source

The first step when creating a new character, is to create what’s called an “Animation Source”. This object works as the source of animations that the AnimationBlueprints can use to render the character and control its playback. By default PaperZD comes with a **“Flipbook Animation Source”** which lets the system know how to manage and render flipbook animated characters, but other different sources can be created which can have other features (like being skeleton based and thus, being able to opt-in for blending support). First, right click on your content browser and go to the “PaperZetaD” section and create a new **“Animation Source”**:

![4_Creation-of-the-Animation-Source](https://github.com/user-attachments/assets/3e788b2c-ae06-4210-95eb-4f6c7d5bfd3e)

> Note: If there aren’t any extra Animation Sources supported besides Paper2D Flipbooks, the system will now create a new asset, otherwise it will ask you to first identify which type of Animation Source you want to create.


With the newly created Animation Source, which we named “MyAnimSource” we will begin the setup of the animations for our character. 

![5_Creation-of-the-Animation-Source](https://github.com/user-attachments/assets/0217c20c-fc8e-4413-8d02-6fe65e6523ac)

## AnimSequence creation and setup

The AnimSequence is the object that contains the “Animation” to be rendered, and any metadata pertaining to events inside it (like AnimNotifies). AnimSequences live inside an “Animation Source” and thus, we need to specify one when creating a new Animation Sequence.

One can create a new Animation Sequence either by right clicking on the content browser and selecting from the drop-down, like in the previous step, or inside the **“Animation Source Editor”**.

When creating an AnimSequence from the drop-down the system will ask the user to specify to which Source this sequence should be attached. The type of the AnimSequence to be created depends on the Animation Source you select, selecting an Animation Source for Paper2D Flipbooks will create a specialized AnimSequence for them, the user doesn’t need to worry about it.


![6_AnimSequence-creation-and-setup](https://github.com/user-attachments/assets/7b172ee2-9391-4ad8-a811-2c7fa0e3921b)

![7_AnimSequence-creation-and-setup](https://github.com/user-attachments/assets/31662264-195f-4bea-83c2-e2e277c74805)


We’ll call this AnimSequence “MyFirstAnimSequence”



![8_AnimSequence-creation-and-setup](https://github.com/user-attachments/assets/5811d984-fe29-4596-b7cb-c99667ed6cb7)

After that, double click on either your Animation Source or your AnimSequence, to enter the Animation Editor.

# Editors
## The Animation Editor

When first opening the asset, you’ll find yourself with the following view:

![9_The-Animation-Editor](https://github.com/user-attachments/assets/c00e97d3-8c34-4c78-b189-fec489102660)

To the left, an asset browser will display all the AnimSequences that are currently parented to this Animation Source, a single one should be displayed if you proceeded with the creation of your first AnimSequence in the previous step


![10_The-Animation-Editor](https://github.com/user-attachments/assets/587a7c8a-6e8b-416c-bee4-a16ce5c48f04)

Clicking on this Animation Sequence will open the asset for edition, you should see a new tab appearing on the bottom-center part of the screen.


![11_The-Animation-Editor](https://github.com/user-attachments/assets/1e315492-b07e-4791-b6e1-17f2a57bc5f3)

To the right side of the screen the “Asset Details” tab should also have been filled with the pertaining information of your AnimSequence.


![12_The-Animation-Editor](https://github.com/user-attachments/assets/ac320cb8-5e0c-4ea8-80ea-9c7eb4c511e6)

Now, let’s specify the Flipbook that we want to use for rendering this sequence, we’ll use the Paper2D example content project animations, and select the “Idle” animation. After we select the animation, the Viewport and Timeline on the center should reflect the newly created Animation


![13_The-Animation-Editor](https://github.com/user-attachments/assets/c7c6818b-db8e-4d89-a9d5-52b744bdf4bb)

![14_The-Animation-Editor](https://github.com/user-attachments/assets/8417510a-50e6-4149-b9b3-187a4ff78fb1)

We now have a simple animation sequence setup, we can proceed and create another one for the “walking” behavior. Instead of creating it from the content browser, we can create one directly in this editor, by clicking on the “+Add New” button on top of the AnimSequence list.

This will create and select a new AnimSequence with a default new name


![15_The-Animation-Editor](https://github.com/user-attachments/assets/c93741e3-71ad-4225-931c-b8803fba8a93)

We can then set its Flipbook to be the “Walking” animation


![16_The-Animation-Editor](https://github.com/user-attachments/assets/2408b158-9d6d-494a-8df3-f29dd7bb705e)

> NOTE: By default the AnimSequences created via this method are stored in a folder called “AnimSequences” which will be created on the same level as the Animation Source. This behavior can be changed in the “PaperZD Editor” section in the Project’s settings.

We can also proceed to rename our Animation Sequences with a more recognizable name, let’s call them “Idle” and “Walk” respectively. Renaming can be done in the Animation Editor by simply clicking the animation and pressing “F2”.

![17_The-Animation-Editor](https://github.com/user-attachments/assets/3982bd6b-0500-45c4-8b0f-67343ecd744a)

![18_The-Animation-Editor](https://github.com/user-attachments/assets/54e8494f-3e2e-49e7-8ccf-b4ace7e17d33)

With this we have the backbone for creating our animation logic, while there are other things we can do in this part of the editor, we’ll get back to those in later chapters.

For now, we will create our Animation Logic, by creating a new Animation Blueprint that uses our Animation Source as base. As always, right click on your content browser, and select the following option (when prompted, choose your Animation Source as base).

![19_The-Animation-Editor](https://github.com/user-attachments/assets/461e2f82-6d70-4f07-8739-578af521e9c5)

We’ll call it “MyAnimBP”

![20_The-Animation-Editor](https://github.com/user-attachments/assets/f9bb6fff-522a-44ea-9c34-1d1a7e4d1a51)

This asset will open the “Animation Blueprint Editor”

## The Animation Blueprint Editor

When opening the Animation Blueprint Editor for the first time, you’ll see a familiar Blueprint Editor window, with an Event Graph and an added “Animation Graph”

![21_The-Animation-Blueprint-Editor](https://github.com/user-attachments/assets/3d55bfaf-2039-47bd-87ce-02bef6723e57)

Double clicking the Animation Graph enables you to modify the logic that the blueprint will follow to render the final animation.

![22_The-Animation-Blueprint-Editor](https://github.com/user-attachments/assets/d05212f9-26e0-4ab4-bba8-5a0ff4d16f2a)

As a simple approach, we will use a “Select” node to switch between our two already created animations, depending on the velocity of the Character, displaying the Walk animation when moving and the Idle animation when not.

![23_The-Animation-Blueprint-Editor](https://github.com/user-attachments/assets/2815da49-03e4-4c51-bf0b-d2fac607e4c3)

Other nodes can also be used to specify more complex behavior, like using animation state machines. Those we’ll be explained in later chapters.

# Setting up your Character
## The Animation Component and PaperZDCharacter

With the animation logic created, we need to now specify that we want to use it with our character, for this PaperZD comes with a “PaperZDAnimationComponent” that can be added to any Class/Object to drive their animations.

The Animation Component requires the following data to be set to ensure correct behavior.
* AnimInstanceClass: This is the class of the Animation Blueprint you have created and that you wish to use for driving the animations of this component.
* RenderComponent: The PrimitiveComponent that will be rendering the actual animation, for default behaviors (using Paper2D), this should be a **FlipbookComponent**.

> Note: The RenderComponent should be compatible with the AnimationBlueprint that you specified.

For default Paper2D characters, PaperZD comes with a PaperZDCharacter that already sets up the RenderComponent to the main PaperFlipbook. If your goal is to create a simple Paper2D character, then inheriting from this class is a good option.

For example purposes, we’ll grab a default PaperZD Character and create a subclass of it. The character will simply route the Left/Right inputs

![24_The-Animation-Component-and-PaperZDCharacter](https://github.com/user-attachments/assets/e60d62b1-49fb-451d-87ec-903a2f3133aa)

and we’ll set the AnimInstanceClass to point to our created Animation Blueprint.

![25_The-Animation-Component-and-PaperZDCharacter](https://github.com/user-attachments/assets/74096b77-bfb8-4d90-a22e-a7d9665891ea)

If we now hit play, we should be able to see the animation changing between walk/Idle when moving and standing still.


![26_The-Animation-Component-and-PaperZDCharacter](https://github.com/user-attachments/assets/14d7eff7-6914-48d4-b4e5-45bd5f58a4c1)
