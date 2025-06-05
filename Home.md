### ***Important: Please avoid touching anything in my Resources folder unless you are just moving them to another Resources folder, thank you <(_ _)>.**

# Set Up
Before you can use the trails, you need to set some things up. 

1. Create an empty game object, name it whatever you want, and attach the “Trail Manager” script.
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/set_up.png?raw=true)

2. On the game object you want to spawn trails of, attach the “Trail Instance” script.
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/6f7fc855-435d-4417-a6fe-0a4e24943001.png?raw=true)

3. Just freely customise the trail!
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/7ff000de-dc33-4f89-aca7-38cd0348d069.png?raw=true)

# Basic Usage
### Start A  Trail
At a place of a script where you want to start a trail, add the following line:

```
BlackCatTrail.TrailManager.Instance.StartTrail(gameObject);
```
***PRO ONLY FEATURE**
Or this line:
```
gameObject.StartTrail();
```

“gameObject” is literally the game object your script is attached to. If you want to start the trail on another game object, simply pass that game object to the bracket as the parameter instead.

Note that starting a new trail on a game object that is already spawning trails will immediately stop that trail and start the new trail.

***
### Stop A Trail
At a place of a script where you want to stop a trail, add the following line:
```
BlackCatTrail.TrailManager.Instance.StopTrail(gameObject);
```
***PRO ONLY FEATURE**
Or this line:
```
gameObject.StopTrail();
```

Just like StartTrail, “gameObject” is the game object your script is attached to. If you want to stop the trail of another game object, simply pass that game object to the bracket as the parameter instead.

Passing a game object that is not spawning any trails will not give you any errors.

***

### Check If A GameObject Is Spawning A Trail
If you want to check if a game object is spawning a trail, use this line:
```
BlackCatTrail.TrailManager.Instance.IsObjectSpawningTrails(gameObject);
```
***PRO ONLY FEATURE**
Or this line:
```
gameObject.gameObject.IsSpawningTrail();();
```
***
### Destroy Some Inactive Trails
This trail manager uses object pooling, which might cause a lot (and I mean A LOT!) of inactive trail objects being pooled in the scene. 

If you find it too disturbing, the manager can automatically destroy some of them for you if too much time has passed since the last trail ended, but you can also call this function to destroy them manually:
```
BlackCatTrail.TrailManager.Instance.DestroyTrail(int);
```
“int” is an integer that represents the number of inactive trail objects you wish to destroy. 