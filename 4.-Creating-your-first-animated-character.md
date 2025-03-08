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
