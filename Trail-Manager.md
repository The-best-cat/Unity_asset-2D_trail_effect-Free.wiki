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

***
