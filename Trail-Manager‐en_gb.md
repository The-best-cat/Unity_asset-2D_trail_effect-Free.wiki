# Languages
**[English (UK)](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki)**  
**[中文（繁體）](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Home%E2%80%90zh_hk)**

## Base

* **[Home](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki#introduction)**
* **[Set Up](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Set-Up%E2%80%90en_gb#set-up)**
* **FAQ** (Unavailable yet)

## Main

* **[Trail Manager](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Trail-Manager%E2%80%90en_gb#trail-manager)**
* **[Trail Instance](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Trail-Instance%E2%80%90en_gb#pro-version-exclusive-features-are-marked-with-a-)**
* **[Extension Methods](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Extension-Methods%E2%80%90en_gb#this-feature-is-exclusive-to-pro-version)**
* **[Events](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Events%E2%80%90en_gb#this-feature-is-exclusive-to-pro-version)**

## Development

* **[Possible Problems](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90en_gb)**

***

# Trail Manager
The Trail Manager is the only thing you need to set up, and is the one crucial thing that makes this work. There are 3 things you can adjust on the manager.

### Auto Clean Up
Since this tool uses object-pooling, pooling many objects is unavoidable. Luckily, the manager will clear things up automatically. When this is toggled on, the manager will automatically destroy the pooled trail objects if too much time has passed since the last trail has stopped.

### Clean Up After Seconds
The time you want the manager to automatically clean up pooled trail objects since the last trail ended in seconds. The manager will clear up things after 10 seconds by default.

### Number Of Trail Remains
Auto cleanup is amazing, but surely you might want it to leave some alone. This will be the number of pooled trail objects you want to keep after cleanup.

## Manual Clean Up
If you really can't stand the sea of pooled trail objects, you can call this function to destroy them manually:
```
BlackCatTrail.TrailManager.Instance.DestroyTrail(int);
```
“int” is an integer that represents the number of pooled trail objects you wish to destroy.

# Debugging
At the bottom, you will see a **Debug Mode** toggle. If you turn it on, it will be activated when you enter Play Mode.

When debugging is activated, you can drag a game object in your scene into the **Debug Game Object** field. It will then display whether the game object is spawning a trail, which processor is responsible for it (press **Ping Processor** to ping it in the hierarchy) and the amount of active trail object of the trail.

There are also 2 buttons **Start Trail** and **Stop Trail** so you can manually start and stop them in debug mode.
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/5f175b67-1d79-4caa-b737-7461aff33378.png)

In the meantime, in the hierarchy, the processor will be highlighted by blue, the pooled trail objects that were used by the trail of the debug game object and were not yet used by other trails will be hightlighted by red, and the active trail objects of the trail of the debug game object will be hightlighted by green. 
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/3564716b-0524-4c0c-be41-767d262f50a1.png)

If the debugging information is not being updated, simply hover your mouse there and it will update immediately. 

### Please avoid turning debug mode on when you don't need it.