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

#### Pro version exclusive features are marked with a *.

# Trail Instance
This is where you customise your trails. Each field will be explained below.

## Profile (PRO ONLY FEATURE)
Profile allows you to save a trail instance and load it on other trail instances, saving you the time and energy to copy and paste the values over and over again.

* **Create a profile:** Give it an identifier (aka a name) on the **Profile Identifier** field, and click **Create**.  
* **Load a profile:** On the trail instance, on the **Profile** field, select the profile you want to load, then simply click **Load**.  
* **Delete an existing profile:** Select the profile on the **Profile** field, then click **Delete**.  
* **Rename an existing profile:** Select the profile on the **Profile** field, type the new name into the **Profile Identifier** field, then click **Rename**.

When creating a profile, if there is already a profile with the same identifier, that profile will be overridden by the new one, and every game object and prefab that has the trail instance conponent and the prodile identifier is the same as the new one created will all be updated.

### Switch Profile At Runtime
To change the profile of a trail instance, call this function:
```
gameObject.GetTrailInstance().SetProfile(string);
```
Or if you are already holding the reference to the trail instance, just call SetProfile(string) on it.
"string" is the identifier of the profile, which is the **Profile Identifier** field when you create a new profile. If the profile is not found using the identifier, it throws an error.

## Order In Layer
As straightforward as it is, controls the **Order In Layer** field on the sprite renderer component. 

## Trail Sprite (PRO ONLY FEATURE)
If you want your trail to have different sprites instead of just using the game object's sprite, you can set this field to **SPECIFIC**.

When you do, you will see 2 fields: **Sprites** and **Appear Order**.

### Sprites
This is where you specify the sprites you want to use. If you haven't provided any sprites, then the sprite of the game object will be used instead.

### Appear Order
You can specify whether you want the sprite to be used in the order you provided (**IN_ORDER**), or randomly picked (**RANDOM**).

## Trail Colour
You can control the colour gradient of the trail over time. If **Affected By Easing** is toggled on, then the easing or the animation curve **(PRO ONLY FEATURE)** used to smooth the size of the trail will also be applied to the colour.

And yes, this asset is developed using the URP render pipeline, so blooming colour is supported.

*The colour will normally be tinted into the sprite colour. If you want the colour to override the colour of the sprite completely, toggle **Override Trail Sprite** on.

## Trail Size
You can specify whether you want the size of the trail to be following the world scale of the game object (**FOLLOW_REAL_SIZE**) or to be the fixed scale you specify (**FIXED_SIZE**). Specify the type and the values for the trail's starting and ending sizes.

**FOLLOW_REAL_SIZE:** You can specify the multiplier of the scale in **Start Multiplier** or **End Multiplier** fields. The x and y scale multiplier can be adjusted separately.

**FIXED_SIZE:** You can provide the fixed scale in **Start Size** and **End Size** fields.

## Scale Over Time
In order to make the size changes look smoother, you can choose from using **CURVE (PRO ONLY FEATURE)** or **EASE** in the field **Scale Over Time Type**. (For free version, this field doesn't exist and you are only able to use **EASE**) 

### Easing
There are 4 types of easings built in: **Exponential**, **Sine**, **Circle** and **Elastic**. You can choose an easing type in the **Ease Type** field. 

If **Exponential** easing is selected, you can adjust the exponent within a range of 2~5.

Feel free to use the easing equations in your own project if you need them. They are in the BlackCatTrail.Equations class.

### Animation Curve (PRO ONLY FEATURE)
If you want more customisations than just built-in easing equations, you can adjust the animation curve however you want in the **Scale Curve** field.

## Lifespan
You can adjust the lifespan aka the existing time of a trail object in seconds in the **Lifespan** field.

To immediately spawn a trail object after a trail started, toggle **Spawn Trail On Start** on.

If you want the trail to immediately disappear after it is stopped, toggle **Disable All Trail On Stop** on.

## Auto Start And Stop (PRO ONLY FEATURE) (Experimental)
You can specify the condition for the game object to automatically start and stop a trail.

### Auto Start
The current built-in conditions for auto-starting a trail is when the speed of the game object is fast enough.

To enable auto-start by speed, select **ABOVE_WORLD_SPEED** or **ABOVE_LOCAL_SPEED** in the **Auto Start Condition** field.

Those 2 works basically the same. However, world speed is the speed relative to the world, where the local speed is the speed relative to the rotation of the game object.

To make this work, you need to move the game object using the **Rigidbody2D** by **linear velocity**. The Rigidbody2D needs to be dynamic and with **simulated** turned on.

### Auto Stop
You can choose from 3 types of built-in conditions: **AUTO_START_CONDITION_NOT_MET**, **AFTER_TIME** or **AFTER_DISTANCE**.

**AUTO_START_CONDITION_NOT_MET:** The trail stops immediately as soon as the condition to auto-start a trail is no longer met. For instance, if the trail starts when the game object is moving, then the trail will stop as soon as the game object stops moving.

**AFTER_TIME:** The trail stops after a specific time has passed since the trail has started.

**AFTER_DISTANCE:** The trail stops after the game object has moved for a specific distance.

### Custom Condition
If none of the built-in conditions fit you, you can write your own conditions. 

For instance, if you want the trail to start when an int **buff_count** is above 3:
```
gameObject.GetTrailInstance().SetCustomAutoStart(() => buff_count > 3); 
```

Then if you want the trail to stop when "buff_count" has dropped back to 0:
```
gameObject.GetTrailInstance().SetCustomAutoStop(() => buff_count == 0); 
```

Both of these methods should be written in the **Awake** function in a script that is attached to that game object.

**Please note that the custom conditions will not be changed after profile changes. If you want to change the custom conditions on profile change, please manually set them using code.**

## Spawn Condition
This is the condition to spawn each trail object when a trail is active. There are 3 conditions: **TIME**, **DISTANCE_SINCE_PREV** AND **DISTANCE_MOVED**.

**TIME:** Each trail object will be spawned with a specific time interval in between.

**DISTANCE_SINCE_PREV:** A trail object will spawn as soon as the game object is far away enough from the previous position that spawned a trail object.

**DISTANCE_MOVED:** A trail obejct will spawn after the game object has moved in total for a specific distance regardless of its current position.

## Trail Physical Collision (PRO ONLY FEATURE)
If you want to detect collisions with the trails, you can toggle **Enable Trail Collision** on. You will then see 2 more fields: **Collider Size Multiplier** and **Allow Collision Period**.

### Collision Size
To adjust the size of the collider box of the trail objects, you can provide a multiplier in the **Collider Size Multiplier** field. The x and y scale multiplier can be adjusted separately. Note that the collider of the trail object is a box collider.

### Collidable Time Period
If you want the trail to only be collidable within a time period, you can adjust the slider in the **Allow Collision Period** field. It is a double slider, so you can adjust the time to enable and disable collision. The maximum time will be the lifespan of the trail.

### Code Usage
Let's say in OnTriggerEnter2D, a collision is detected. In order to check if the collided game object is a trail object, you can write this:
```
private void OnTriggerEnter2D(Collider2D collision)
{
    if (collision.gameObject.IsTrailObject())
    {
        //your actions...
    }
}
```

***

Additionally, let's say only the trail of a specific game object should take effect, write this instead:
```
private void OnTriggerEnter2D(Collider2D collision)
{
    if (collision.gameObject.GetTrailSource() == the_specific_gameobject)
    {
        //your actions...
    }
}
```

**Avoid using IsTrailObject() and GetTrailSource() together since this will cause a double TryGetComponent. Most of the time, you will know that the game object is not a trail object if GetTrailSource() returns null.**