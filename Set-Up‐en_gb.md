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
* **[Events](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Events%E2%80%90zh_hk#%E6%AD%A4%E5%8A%9F%E8%83%BD%E7%82%BA%E4%BB%98%E8%B2%BB%E7%89%88%E7%8D%A8%E6%9C%89)**

## Development

* **[Possible Problems](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90en_gb/_edit#possible-problems)**

***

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