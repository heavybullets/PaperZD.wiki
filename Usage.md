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