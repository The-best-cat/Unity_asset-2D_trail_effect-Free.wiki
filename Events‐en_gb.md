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

* **[Possible Problems](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90en_gb/_edit#possible-problems)**

***

### **This feature is exclusive to Pro version**

I made some events that you can subscribe to.

# onProfileChanged
This event will invoke when the profile of a trail instance is changed. This event returns the trail instance whose profile has changed.

For instance, if you find the profile is not switching correctly, you can subscribe to the event and see what is going on:
```
TrailEvents.onProfileChanged += OnProfileChanged;

private void OnProfileChanged(TrailInstance instance)
{
    Debug.Log(instance.Profile.Identifier);
}
```

# onTrailStarted
This event will invoke when a trail starts. This event returns the game object that started the trail.

For instance, if you want to play a sound when a trail starts:
```
TrailEvents.onTrailStarted += OnTrailStarted;

private void OnTrailStarted(GameObject obj)
{
    AudioManager.Play("trail_start_sound");
}
```

# onTrailStopped
This event will invoke when a trail stops. This event returns the game object whose the trail has stopped.

For instance, if you want to change the profile of a trail instance after its trail has stopped:
```
TrailEvents.onTrailStopped += OnTrailStopped;

private void OnTrailStopped(GameObject obj)
{
    if (gameObject == obj)
    {
        gameObject.GetTrailInstance().SetProfile("Another Trail");
    }
}
```

# onTrailObjectInitialised
This event will invoke after a trail object is initialised. This event returns the TrailObject component of the trail object and the trail processor responsible for spawning this trail object.

For instance, if you want to change the material of the trail object spawned by a specific game object after it is initialised, you can do this:
```
TrailEvents.onTrailObjectInitialised += OnTrailStarted;

private void OnTrailObjectInitialised(TrailObject trailObject, TrailProcessor processor)
{
    if (trailObject.gameObject.GetTrailSource() == the_gameobject)
    {
        trailObject.gameObject.GetComponent<SpriteRenderer>().material = the_material;
    }            
}
```
Or
```
TrailEvents.onTrailObjectInitialised += OnTrailStarted;

private void OnTrailObjectInitialised(TrailObject trailObject, TrailProcessor processor)
{
    if (processor.TrailInstance.gameObject == the_gameobject)
    {
        trailObject.gameObject.GetComponent<SpriteRenderer>().material = the_material;
    }            
}
```

# onTrailObjectDisabled
This event will invoked when a trail object is disabled due to expiration or early deactivation (by toggling **Disable All Trail On Stop** on). This event returns the TrailObject component of the trail object and the trail processor responsible for spawning this trail object.

For instance, if you want to spawn a explosion at the trail object after it disappears if the trail is spawned by a specific game object, you can write:
```
TrailEvents.onTrailObjectDisabled += OnTrailObjectDisabled;

private void OnTrailObjectDisabled(TrailObject trailObject, TrailProcessor processor)
{
    if (processor.TrailInstance.gameObject == the_gameobject)
    {
        Vector2 position = trailObject.transform.position;
        SpawnExplosion(position);
    }
}
```

# onWillDestroyTrailObject
This event will invoke when a pooled trail object is going to be destroyed. This event returns the TrailObject component of the trail object and the trail processor responsible for spawning this trail object.

For instance, if you want to keep track of how many pooled trail object has been destroyed automatically by the trail manager, which I have no idea why you would ever need to do this, then you can do:
```
TrailEvents.onWillDestroyTrailObject += OnWillDestroyTrailObject;

private void OnWillDestroyTrailObject(TrailObject trailObject, TrailProcessor processor)
{
    if (_Counting == null)
    {
        _Counting = CountDestroyedTrail();
        StartCoroutine(_Counting);
    }
    count++;
}

private IEnumerator CountDestroyedTrail()
{
    yield return null;
    Debug.Log(count);
}
```
