# Animations

This page describes the main techniques used to animate a model in a game. By animation, I mean here the manner how a character is animated, **not** the manner how an object moves in a 3d world.

There are essentially 2 ways to animate a model, which are:

* [Animations based on frames](https://github.com/Jeanmilost/CompactStar/wiki/Framed-animations). This is the way how models are animated in old school engines, like the Quake I to Quake III engines, as well as the first versions of the Source engine. This technique is very simple to understand and apply (it's the same technique as in 2d games, but applied to the 3d), but it is very limited, and modern games no longer use it. However it may be enough for a small game.
* **Animations based on bones**. This is the modern way to animate a character, and many 3d engines use this technique, among others the Unity and Unreal engines. This technique is more complex to understand than the framed animations, but very more powerful, and it is essential for any games which pretend to show realistic animations.