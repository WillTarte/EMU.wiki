# This is a guide to explain the "Weapons" feature for the game
## Important things
  - WeaponData (Scriptable Object)
  - ProjectileData (Scriptable Object)
  - WeaponShootStrategy (Scriptable Object*)
  - Weapon (GameObject/Prefab)
  - Projectile (GameObject/Prefab)
  - WeaponOnGroundBehaviour (GameObject/Prefab)
  - WeaponBehaviourScript (Monobehaviour)
  - WeaponOnGroundInteractBehaviour (Monobehaviour)
  - ProjectileBehaviourScript (Monobehaviour)
## How to create a new Weapon: A top-down approach
1. Drag and drop the "Weapon" prefab into the Hierarchy.
2. In the inspector, look for "Weapon Behaviour Script" which is what we'll modify.
4. Assign a new "WeaponData" instance to the correct field in the inspector.  
  a. Create a new "WeaponData" scriptable object by right clicking > Create > ScriptableObjects > WeaponData (put this is the Assets/ScriptableObjects/WeaponData folder pls)  
  b. Rename to an appropriate name (e.g. M16).  
  c. Create a new "ProjectileData" instance (right clicking > Create > ScriptableObjects > ProjectileData), modify its fields and assign it to the new "WeaponData" instance.  
  d. Create a new "WeaponShootStrategy" instance (right clicking > Create > ScriptableObjects > WeaponShootStrategy > "strategy"), modify its fields if needed, and assign it to the new "WeaponData" instance.  
  e. Change the fields of the new "WeaponData" instance to suit your needs.  
  f. Once done, you can assign this new WeaponData instance to the "Weapon Behavior Script" mentioned earlier.
5. You should be good to go!
## Wtf are Scriptable Objects ?
- [Scriptable Object Unity Manual](https://docs.unity3d.com/Manual/class-ScriptableObject.html)
- [Scriptable Object Unity API](https://docs.unity3d.com/ScriptReference/ScriptableObject.html)
- Basically, they are a way to serialize data (objects) which can still hook into the Unity systems.
- In this use case, we use them as a serializable data container (WeaponData, ProjectileData), and also as an implementation of the strategy pattern (WeaponShootStrategy)
___
### WeaponData
- magazineCapacity: max number of ammunition in the weapon's magazine
- maxAmmunitionCount: (Doesnt currently do anything) max ammuniton that a character can hold for this weapon
- fireRate: number of projectiles fired per second
- reloadTime: time to reload in seconds
- ProjectileData: a ProjectileData instance (defines the projectiles that are fired from the weapon)
- fireMode: will probably remove
- shootStrategy: a WeaponShootStrategy instance (defines the shooting logic for the weapon)
- onGroundSprite: the Sprite the weapon should use when in the OnGround state
- inInventorySprite: the Sprite the weapon should use when in the InInventory state
- inactiveSprite: the Sprite the weapon should use when not active (In the Inactive state)
- activeSprite: the Sprite the weapon should use when actively used by a character (In the Active state)
### ProjectileData
- projectileSprite: the Sprite to use when the projectile is active
- destroyedSprite: probably a a placeholder for now, but what particle effects to play when the projectile is destroyed
- projectileSpeed: the speed of the projectile
- projectileBaseDamage: the base damage the projectile deals
- isKinematic: Always set this to true for now
- projectilePrefab: currently we only have 1 prefab that goes here, but this leaves the possibility of having complex projectiles
### WeaponShootStrategy
- This is the abstract base class that encompasses different shooting behaviours. If a developer wants to add a new shooting behaviour, they should inherit from this class.
- AutoWeaponShootingStrategy:
  - For weapons that want automatic fire.
- BurstWeaponShootingStrategy:
  - For weapons that shoot multiple bullets at each fire.
  - spread: the spread of the shot in degrees.
  - numProjectiles: the number of projectiles to fire at once
- MeleeWeaponShootStrategy:
  - For melee weapons* (can define a possibly infinite range)
  - meleeShapeType: defines the shape of the hitbox for the melee weapon
  - attackRate: the number of attacks possible per second
  - size: the size of the box (if a box hitbox is selected)
  - direction: the direction to send the cast in (if a cast hitbox is selected)
  - distance: the distance to send the cast in (if a cast hitbox is selected)
  - angle: the angle to rotate the box (if a box hitbox is selected)
  - raidus: the radius of the circle (if a circle hitbox is selected)
- SemiAutoWeaponShootStrategy:
  - For weapons that shoot only once per click
- SingleWeaponShootStrategy
  - For weapons that shoot only one bullet before having to reload (think rocket launcher)

