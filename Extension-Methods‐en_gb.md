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

### **This feature is exclusive to Pro version**

I added some extension methods so you ~~and I~~ can write shorter code.

# Game Object
### GetTrailInstance()
This returns the trail instance attached to the game object. 

Instead of writing
```
gameObject.GetComponent<TrailInstance>();
```
You can just write
```
gameObject.GetTrailInstance();
```

***

### StartTrail()
This will start a trail from the game object.

Originally, you need to write
```
BlackCatTrail.TrailManager.Instance.StartTrail(gameObject);
```
and pass the game object to the method.  

Now, just write
```
gameObject.StartTrail();
```

***

### StopTrail()
This will stop the trail of the game object.

Originally, you need to write
```
BlackCatTrail.TrailManager.Instance.StopTrail(gameObject);
```
and pass the game object to the method.  

Now, just write
```
gameObject.StopTrail();
```

***

### IsSpawningTrail()
This tells you if the game object is spawning a trail.

Instead of writing
```
BlackCatTrail.TrailManager.Instance.IsObjectSpawningTrails(gameObject);
```
and pass the game object to the method,

you can just write
```
gameObject.IsSpawningTrail();
```

Or even, if you hold the reference to the trail instance, you can just write
```
TrailInstance instance = gameObject.GetTrailInstance();
//...
if (instance.IsSpawningTrail) 
{
    //Your Actions...
}
```
This approach actually improves performance as well.

***

### IsTrailObject()
When you want to check if a game object is a trail object, instead of writing
```
the_gameobject.TryGetComponent(out var TrailObject);
```
Just write
```
the_gameobject.IsTrailObject();
```

***

### GetTrailSource()
This is when you want to get the game object that is spawning the trail object, you can write
```
GameObject trailSource = the_trailobject.GetTrailSource();
```

If this method returns a null, that means either the trail source is destroyed or disabled, or the game object you are calling this method from is actually not a trail object.

**Avoid using IsTrailObject() and GetTrailSource() together since this will cause a double TryGetComponent. Most of the time, you will know that the game object is not a trail object if GetTrailSource() returns null.**

# Gradient
If you want to copy the colour keys and the alpha keys from one gradient to another, you can call this method:
```
destination_gradient.CopyKeys(source_gradient);
```

# Animation Curve
If you want to copy the key frames from one animation curve to another, you can call this method:
```
destination_curve.CopyKeys(source_curve);
```