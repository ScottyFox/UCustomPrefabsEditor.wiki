# Important
(THIS IS WORK IN PROGRESS , CURRENTLY SETTING UP LINKS AND INFORMATION , THANKS FOR WAITING)
## Requirements
* Install the proper editor version of Unity
  * [You Can Find Editor Versions Here](https://unity.com/releases/editor/archive)

> Windows : You can find this from the Game Executable,

![](https://i.imgur.com/k54BaEQ.png)

> Properties > Details > File Version

![](https://i.imgur.com/Rcng3xh.png)

* !It's important that you try to use the same unity version of the Game *These versions are subject to change
  * **Lethal Company** Uses 2022.3.9f1
  * **Content Warning** Uses 2022.3.10f1
  * **Bomb Rush Cyberfunk** Uses 2021.3.20f1
  * **Valheim** Uses 2022.3.17f1

## New Project
Once your Unity Editor is installed, Create a New Project

* !Make sure you verify the Rendering engine a game uses
  * **Lethal Company** Uses **HDRP** (High Definition 3D)
  * **Content Warning** Uses **URP** (Universal 3D)

Check in with your modding community for any additional information.

# Using UCustomPrefabs

## 1) Import UCustomPrefabs

In Unity Start by Importing your Game's Package : [[Packages Here]](https://github.com/ScottyFox/UCustomPrefabsEditor/releases/tag/v0.0.4a)

![](https://i.imgur.com/Mn4TRxw.png)

Press IMPORT

![](https://i.imgur.com/xrkAJBn.png)

And Verify there is a "UCustomPrefabs" folder

## 2) Creating a Template Prefab

Start by Creating a new Prefab

* Assets > Create > Prefab

![](https://i.imgur.com/zDhiTUV.png)

You may name this prefab what ever you'd like.

![](https://i.imgur.com/smFUCzN.png)

### 2.1) Understanding the Hierarchy
** *** ***(TECHNICAL INFORMATION, YOU CAN SKIP THIS)*** *** **

Once your Prefab is created, 

The Top 'GameObject' Will be exclusively for "Custom Actions"

Any Children will be considered the "Prefab Template" 

![](https://i.imgur.com/cnaT6cn.png)

There can be multiple and will only appear when in determined state at runtime.

This allows individual parts to be loaded independently.

At Runtime, Only children objects with "PrefabTemplate" will be considered.

## 3) CustomActions
"CustomActions" are the name of the extra features you may want to include.

**!!!IMPORTANT!!!**

**If you are here for **Content Warning** You will need the [Content Warning](https://github.com/ScottyFox/UCustomPrefabsEditor/releases/download/v0.0.4a/UCustomPrefabsEditor_ContentWarning_0.0.4a.unitypackage) for this EXAMPLE.**

**Otherwise, for any other Game check in with your modding community or any provided information in the main wiki page**

**The general process will be the same regardless, So feel free to continue reading**

For this example, I will show the **Content Warning** approach.

 1. Select the First GameObject

![](https://i.imgur.com/ZsCvoiD.png)

 2. Add a Component, "CW_RigHelper"

![](https://i.imgur.com/Now9Ace.png)

 3. Add "CW_ShaderFix" As Well.

![](https://i.imgur.com/yqTRi3D.png)

It should look something like this.

## 4) Creating a Model Rig
Now we can add in a model to use. 

Preferably import a FBX and set it up for Humanoid. 

(I will not include a tutorial for this At the moment)

(you could [follow this example from Bunya's ModelReplacement API](https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Using-the-Unity-Workflow#model-setup) where it says "You can now import your 3D model" up to "Once finished click Apply and exit." )

1. Drag and drop your model into the Hierarchy Panel to ensure it's placed at zero/default position. 

I Included a model from [Mixamo](https://www.mixamo.com/#/?page=1&query=Y+Bot&type=Character) in the UCustomPrefabs > Resources > Models Folder

It's important the model is centered otherwise it will be misaligned.

![](https://i.imgur.com/s9FEdPj.png)

2. Select the Model

![](https://i.imgur.com/qHBMyFt.png)

3. Add Component "RigBuilder" (Make sure you **DONT** use "RigBuilderTemplate" , which is different)

![](https://i.imgur.com/8KbjD5q.png)

4. Add Rig Template

I included a template with the Content Warning Example, Which will help setup the required bones.

It should be located in UCustomPrefabs > ContentWarning > Templates

![](https://i.imgur.com/hg4YInk.png)

5. Finally Just "Build Rig"

![](https://i.imgur.com/ExpechU.png)

If everything went correctly, Your Console should look like this > 

![](https://i.imgur.com/VIfI5W6.png)

If 0 or 1 "Bones" are attached, Check if your model is actually Humanoid, And has the Animator component in it already.

## 4.2) Adding A "Template"

In order for UCustomPrefabs to recognize the template, you must then add the "Prefab Template" Component.

![](https://i.imgur.com/kthS0zx.png)

keep the settings as default, 

the "default" state is the initial "template" that gets loaded.


## 5) Building AssetBundle

I included a little tool to help make the process easier.

1. Add a AssetBundleHelper

Assets > Create > UCustomPrefabs > AssetBundleHelper

![](https://i.imgur.com/mE6fnyo.png)

2. Select and Name The AssetBundle Helper created

![](https://i.imgur.com/PhvazRq.png)

3. Fill In Information, Add your Prefab to the Templates List.

![](https://i.imgur.com/PY8urqZ.png)

4. Finally, Build the AssetBundle, This will create a new file in Assets > AssetBundles , the correct file should be the name you put in "File Name"

![](https://i.imgur.com/LxtGL2J.png)

## 6) Using In Game 

Currently for Content Warning,

Any folder inside of the BepInEx plugins folder that contains a txt file called "ucustomprefabs.templates.txt" will search for compatible templates.

![](https://i.imgur.com/kmsA6rq.png)

Place your created assetbundle in this folder and it will automatically import it as a template. 

(It's **IMPORTANT** you use the provided AssetBundle method , as additional information is generated as a JSON txt file)