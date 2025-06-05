Pro version exclusive features are marked with a *.

# Trail Instance
This is where you customise your trails. Each field will be explained below.

## *Profile
Profile allows you to save a trail instance and load it on other trail instances, saving you the time and energy to copy and paste the values over and over again.

* **Create a profile:** Give it an identifier (aka a name) on the **Profile Identifier** field, and click **Create**.  
* **Load a profile:** On the trail instance, on the **Profile** field, select the profile you want to load, then simply click **Load**.  
* **Delete an existing profile:** Select the profile on the **Profile** field, then click **Delete**.  
* **Rename an existing profile:** Select the profile on the **Profile** field, type the new name into the **Profile Identifier** field, then click **Rename**.

### Switch Profile At Runtime
To change the profile of a trail instance, call this function:
```
gameObject.GetTrailInstance().SetProfile(string);
```
Or if you are already holding the reference to the trail instance, just call SetProfile(string) on it.
"string" is the identifier of the profile, which is the **Profile Identifier** field when you create a new profile. If the profile is not found using the identifier, it throws an error.

## Order In Layer
As straightforward as it is, controls the **Order In Layer** field on the sprite renderer component. 

## *Trail Sprite
If you want your trail to have different sprites instead of just using the game object's sprite, you can set this field to **SPECIFIC**.

When you do, you will see 2 fields: **Sprites** and **Appear Order**.

### Sprites
This is where you specify the sprites you want to use.