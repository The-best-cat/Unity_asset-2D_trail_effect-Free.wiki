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

# Trail Manager
The Trail Manager is the only thing you need to set up, and is the one crucial thing that makes this work. There are 3 things you can adjust on the manager.

### Auto Clean Up
Since this tool uses object-pooling, pooling many objects is unavoidable. Luckily, the manager will clear things up automatically. When this is toggled on, the manager will automatically destroy the pooled trail objects if too much time has passed since the last trail has stopped.

### Clean Up After Seconds
The time you want the manager to automatically clean up pooled trail objects since the last trail ended in seconds. The manager will clear up things after 10 seconds by default.

### Number Of Trail Remains
Auto cleanup is amazing, but surely you might want it to leave some alone. This will be the number of pooled trail objects you want to keep after cleanup.

***

### Manual Clean Up
If you really can't stand the sea of pooled trail objects, you can call this function to destroy them manually:
```
BlackCatTrail.TrailManager.Instance.DestroyTrail(int);
```
“int” is an integer that represents the number of pooled trail objects you wish to destroy.
