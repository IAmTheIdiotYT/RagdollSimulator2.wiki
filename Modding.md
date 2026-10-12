# Modding Idea

To get started with Modding, you will need the following for which:

All Modding:
- Unreal Editor 5.5.4
- Basic Understanding on how Unreal Editor works

Gameplay Modding:
- Understanding of Blueprint
- Understand of what is an Actor, Character, and other Unreal Engine elements

Character Modding:
- Blender 5.0 or later
- Understanding of Mesh changing and Ragdoll adjustments

Map Modding:
- Understanding of Unreal's Terrain System
- How to change the Game's UI to allow your map to replace another or be another.

# What is Modding?
Modding is the process of modifying a application into doing something the main application, wouldn't. Mod is also a short term for "Modification". Communities and People mod games to change gameplay elements, such as their speed, character, or others that wouldn't normally be possible.

# Gameplay Modding
Gameplay Blueprint Files are found in the Gameplay Folder. We can make some example changes to showcase what you can do.

Adding a new Actor:
You first get started by creating a Actor in the Actors Folder. You right click on a empty area, then click "Blueprint Class".

<img width="275" height="820" alt="image" src="https://github.com/user-attachments/assets/c4b0fb3f-e0eb-4c7b-810c-98f3cd62fdf8" />

It will then ask you what kind of class you would like to make. In our case, let's try to make a Ragdoll. Click on "Actor" in Common.

<img width="612" height="708" alt="image" src="https://github.com/user-attachments/assets/66a4b867-11af-480d-9e23-1687c0416450" />

In this example, we will name the file "ExampleRagdoll".

<img width="77" height="130" alt="image" src="https://github.com/user-attachments/assets/f3952d4e-a437-468c-9954-30e0e54abc90" />

Double click into it. Looks scary, I know, But trust me, it really isn't.

<img width="1513" height="795" alt="image" src="https://github.com/user-attachments/assets/8eeb207e-0d61-4987-882c-806bdbf73066" />

Once you are in here, click on "Add" on the left, then click "SkeletalMesh".

<img width="252" height="318" alt="image" src="https://github.com/user-attachments/assets/1cffa6fc-1c22-43a2-99c3-955f5ec62566" />

Once the Skeletal Mesh is added, go to the right where Skeletal Mesh Asset is, and click on the None area. Pick between "CrashDummyM" or "CrashDummyF". Your choice!

<img width="380" height="478" alt="image" src="https://github.com/user-attachments/assets/55fa6d34-1459-439e-be26-c4941ba35b0f" />

Now to make sure the Mesh Ragdolls and doesn't no-clip itself into the Backrooms, scroll down and find "Collision". Set Collision Presets to Ragdoll.

<img width="363" height="187" alt="image" src="https://github.com/user-attachments/assets/824b3d77-1b41-4135-bd41-90f0a2af30fb" />

Now to make this Ragdoll first thing, scroll up to "Physics" then check "Simulate Physics". This utilizes your computer's processor to process the Ragdoll's physics.

<img width="366" height="404" alt="image" src="https://github.com/user-attachments/assets/48f60370-1191-4c77-b4c6-a134c830a775" />

Now we are ready to add the Actor into our world! Go back into the "ThirdPersonMap" tab, click on your content drawer, and then drag the actor into the space. Put it wherever you want!

<img width="552" height="427" alt="image" src="https://github.com/user-attachments/assets/75699817-f57d-460b-999b-ed15f7a43a34" />

Then just click the green triangle at the top and test! You will now see it Ragdoll! You have created an example Ragdoll.

<img width="658" height="620" alt="image" src="https://github.com/user-attachments/assets/35ea44e4-0f4c-4955-847e-37b75b5cccc2" />



Speed Changes:
You go to Blueprints in the Gameplay Folder, then click on "BP_ThirdPersonCharacter"

<img width="435" height="143" alt="image" src="https://github.com/user-attachments/assets/7b977b2a-e2ee-4fb6-b961-2532de9acdfc" />

Once you're in, it probably looks like a massive spaghetti (I am very messy), or alot of wires everywhere. Do not worry, it is actually quite easy. Let's you say want to adjust sprint speed, go to the "Sprinting" Block and change the 500 Max Walk Speed value to whatever you wish.

<img width="243" height="146" alt="image" src="https://github.com/user-attachments/assets/866ed0fa-7d69-43e9-8562-4fcdc2e8609b" />

You have to do the same in the "Multiplayer" block if you want it displayed to others in multiplayer.

<img width="366" height="140" alt="image" src="https://github.com/user-attachments/assets/1f2d7e3a-258c-4f5d-8b2c-b55c50e152d9" />

Now you can be a slow snail or Sonic the freaking Hedgehog depending on what value you set!