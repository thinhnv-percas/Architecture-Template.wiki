# Voodoo Dev Manual
*To quickly organize your project and your code*
 
> This document is intended for the external studios working with Voodoo. These guidelines are not mandatory of course, but we highly recommend you to follow them. They impact game development speed, game performance (thus KPIs, especially when scaling), and will also help anyone (from Voodoo or elsewhere) to join you during game development.
 
---
 
## 1. Organize Your Project
 
- **Create a clear folder hierarchy** in the root of your project, containing only basic categories:

| ❌ DON'T | ✅ DO |
|----------|-------|
| Character | Animations |
| Materials2 | Fonts |
| Meshes | Materials |
| Models | Models |
| PolyBrush | Prefabs |
| PolygonWesternPack | Scenes |
| Prefabs | Scripts |
| Scenes | Shaders |
| Shaders | Sprites |
| Sprites | StorePackages |
| Textures | TextMeshpro |
| ToonyColor | Textures |
| UI | |
 
- **Put any downloaded assets** in a single folder named `StorePackages`:
  ```
  StorePackages > PackageName > asset.png
  ```
 
- **Every part of your project must be written in English.**
- **Separate your scripts.** A class should have only one job.
---
 
## 2. Unity-Specific Folders
 
- **`Resources`**
  This folder can be used to store assets that need to be loaded at runtime with `Resources.Load()`.
  > ⚠️ Be careful: every asset included in any `Resources` folder will be included in your build, even if they're not used.
- **`Editor`**
  This folder should contain scripts used only in the editor, like tools and other development helpers. Those scripts won't be included in your build.
---
 
## 3. Github and Sourcetree
 
- These are versioning tools that allow you to keep track of your production changes. They allow you to share your project with other people and teams.
- When you work on your game it is **essential** to use one of these programs in order to organize your production. They are needed to work with Voodoo's devs.
  - [Get Github](https://github.com)
  - [Get SourceTree](https://www.sourcetreeapp.com)
> If you're already using some other versioning interface, it's alright — use your favorite, but it's recommended to stay on **Github** or **Bitbucket** for the versioning part.
 
---
 
## 4. Prefabs Are Essential
 
- **Convert each object / group of objects** into distinguishable prefabs.
- Pay attention that the **prefab parents' scale are at `1,1,1`** to avoid deformations.
- **Use prefabs as an autonomous set of objects** (no hard references).
---
 
## 5. Scriptable Objects
 
- **Avoid putting all values and data directly on objects.** You will save time if you want to change them in the future.
- **Favor the use of Scriptable Objects** to store the main configurations.
- Data kept inside Scriptable Objects should **not** be used to store user-created information (e.g. skin purchase status) but rather should contain **static info**, such as skin name and icon.
---
 
## 6. Physics
 
- **Avoid using `MeshCollider`** for simple shapes — you can often replace them with primitive colliders (such as cube or sphere).
- **Use layers** to determine if an item should interact with another item.
- When trying to identify an item after a collision, it is better to **check the layer rather than tags**.
---
 
## 7. Use Events (`System.Action`)
 
- Events allow you to listen to events happening in the game.
- Listening this way allows you to **avoid hard links between objects**.
---
 
## 8. How to Get References to Your Objects
 
There are a lot of different methods to get a reference to an object.
 
**❌ Avoid the following:**
 
| Method | Reason |
|--------|--------|
| `GetChild()` | Breaks if you move any object in the hierarchy |
| `GameObject.Find()` | Extremely heavy operation; breaks if you rename the object |
| `Transform.Find()` | Breaks if you rename the object |
 
**✅ Do it this way:**
 
```csharp
GetComponent<T>()
// or link directly in the inspector as long as it's in the same prefab
```
 
---
 
## 9. When to Get References?
 
Use **`Awake()`** and **`Start()`**:
 
- **`Awake`** is always called before `Start`. It is used to set up your references when needed *(use all your `GetComponents` there)*.
- **`Start`** is used to set up these references to their initial states.
- If you don't want a public variable to be modifiable in the inspector, set it to `private` and use a public getter, or add the `[NonSerialized]` attribute to it.
---
 
## 10. Behind Your UI
 
- On your **Canvas Scaler** component, choose `1080x1920` as Reference Resolution and the option **"Scale with Screen Size"**.
- Always use **Text Mesh Pro** for your text. You can download it from the Unity Package Manager.
- Keep all your image scales at `1,1,1` by using the rect transform tool (`Keypad T`).
- Each part of your UI must be inside a **specific canvas** (Main Menu, Win Screen, Lose Screen, etc.).
- **Convert all your canvases into prefabs.**
  > 1 screen = 1 canvas
- Connect all your UI parts with a **central UI Manager**. Each prefab view should include its own component which listens to events.
---
 
## 11. More About Scenes
 
- If applicable, make sure your game is in **Z forward**.
- **Create a scene only when you really need it.**
- Most of your scene must be divided into prefabs.
- Keep all your **scales at `1,1,1`** and **origins at `0,0,0`**.
---
 
## 12. Sort It Out!
 
- When downloading a third-party plugin/package, be careful to **remove any unused items**. All unnecessary elements of your project (even those not used in your scenes) weigh your project down *(compilation time, updates, etc.)*.
- If you want to keep some items for future use, use **Github or Sourcetree** to pack them onto a special branch *(preferably a secondary branch to avoid cluttering up the root)*.
- You can also use another **empty project** to gather downloaded packs, and export only the elements required.
---
 
## 13. The Requirements of the QA
 
- **Basics:** Game can be installed and uninstalled / launched (online and offline) / put in sleep mode, closed and restarted without incident.
- **Levels:** Player can complete them / next level loads as designed / player doesn't get blocked / camera doesn't get blocked behind a game object.
- **Controls:** Do not hesitate to quickly tap the screen to make sure controls can't be broken / make sure the players only go where you want them to go and can't get out of the level.
- **UI:** No missing buttons / buttons take player to the correct menu / no UI blocking the player's view or access to other buttons.
  > ⚠️ Check on mobile devices **with and without notch**, and also on **iPad or tablet formats**, to account for different resolutions.
---
 
## 14. Save Player Progression
 
- Use **`PlayerPrefs`** to save your progression data.
- Regroup those data in a single **`PlayerProgression` class**.
- **Cache those data in `Awake`**, and save them when needed.
---
 
## Resources
 
For any additional information about these recommendations, please reach your PM and they will put you in touch with the **GameOps Dev team**.
 
---
 
*Published by the Game Ops team*
*Written by Antony Oms, Thibaud Friedrich, Clément Dubois*
 
*(c) Voodoo 2021 - All Rights Reserved*