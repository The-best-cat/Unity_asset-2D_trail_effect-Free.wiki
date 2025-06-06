# Possible Problems

## Gap Inconsistency
Due to frame-rate inconsistency which causes the delta time to be imprecise, inconsistent gaps between each trail object are possible. I implemented some calculations to calculate the spawn positions as precisely as possible so that you will likely not notice it, but I can’t guarantee the inconsistent gaps will never appear.

## Auto Stop On Destroy
This tool can automatically stop trails if the game objects are destroyed or disabled. However, I cannot guarantee that it always stops before object destruction. If you get into cases where it doesn’t, simply stop the trails before destroying the game objects. But in general, it should work 99.9% of the time.

## Game Scene Maximisation Failure
Unity throws an error when I try to maximise the game scene after modifying the animation curve. This is a Unity bug as far as I know, and it shouldn’t affect the game. If you don’t want to see this, the only work around currently is to **1)** restart the editor everytime which probably no one would do, or **2)** click on **Window/Layouts/Reset All Layouts** every time after you edit the animation curve. Otherwise, just ignore it. _**This problem should be fixed on version 6000.2.0a2 according to the Unity team.**_