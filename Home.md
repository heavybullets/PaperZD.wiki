# Overview

PaperZD exists as an answer for Unreal Engine’s lack of support for 2D based games, and seeks to help its users to easily create complex animated characters, by binding the logic in a similar fashion as it’s done in usual 3D development, while adjusting the experience to better serve a 2D game.

The plugin comes with its own “Animation Blueprint” implementation (paired with a custom blueprint compiler) with its own Animation Graph, this allows for easy to follow animation logic for each character or entity.

![1_Overview](https://github.com/user-attachments/assets/224d91e1-a7d1-43a6-a178-2bb9d77d77b2)

Support for specialized “Animation Notifies” is also present and can be added to each animation sequence that requires it.


![2_Overview](https://github.com/user-attachments/assets/c4945a4d-d3d8-450c-9b0a-80494e71b018)

Besides this, a plethora of other 2D specific features are available for the user which will help create rich and complex characters without the fuss of having to manage the timings themselves.

PaperZD also allows for “Extensions” to be added to the system, which can allow for other types of animation sources to be used with the tool. These extensions can give access to manage skeletal 2d animation sources like “Spine2D”, “DragonBones” or “Creature2D” (or any custom one defined by the user).
Currently only "Spine2D" and "Paper2D" are supported.

The current version of the plugin (called V2.0) heavily re-writes the old architecture and aims for creating a tool that can serve both big and small projects alike, becoming a pivotal piece of software for any user that aims to develop 2D games in Unreal Engine.
