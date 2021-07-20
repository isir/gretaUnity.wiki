
# Steps to create new virtual characters 

To create new virtual characters more realistic than the ones used in [Greta](https://github.com/isir/greta/wiki/) platform that uses Ogre3D player as a rendering engine, we will be using The High Definition Render Pipeline (HDRP) with Unity , that creates high fidelity visuals.
Skin setups for the characters are recreated to be able to adapt to all the characters of Autodesk Character Generator. Some textures are retouched and new ones are generated to give a more realistic look.

## Content

- [1. Create the character](#heading-2)
- [2. Add new material IDs using Blender](#heading-2)
- [3. Add the new character in Unity](#heading-2)

## [1. Create the character](#heading-2)

Follow the first step of creating a new character using Autodesk Character Generator, [Create a new virtual character](https://github.com/isir/greta/wiki/Create-a-new-virtual-character).

You can customize your character’s body, face, clothes and hair. 

**Note : **  It is recommended to choose clothes that are not tight on the body, to be able to assign new materials to them later on.
When you export the model, make sure to export all the following textures (clothes, normal).
As a result, a customized rigged 3D character will be generated.

## [2. Add new material IDs using Blender](#heading-2)

The textures applied to the Autodesk character generator 3D model, use fake reflections and lack some realism. The clothes for example that are tight on the body, need to have a small thickness in order to be more believable. The same material is applied on the skin and the clothes, however they have different material properties, so it is better if we created new materials for each element that we can later customize in Unity.
We will be using [Blender] as an open source software to create the new material IDs. 

### 2.1. Import into Blender

Import the .fbx into Blender and delete the box that shows up in the startup scene.
**Note : **  The bones are imported in the wrong direction. Don't change anything related to the bones as they will get back to the right position once you export it back to unity. Also for some models, the bones of the right hand are twisted, but we created a script in unity to fix the bone rotations, so it is okay if the bone orientations are wrong. 
You have the option to hide the armature on the top right of the screen in order to see the 3d model more clearly.

### 2.2. Add the materials 

We will add two new materials , "_shirt" and "_Pants".

![AddNewMaterial01](https://user-images.githubusercontent.com/80004856/126324537-b4d798c1-7bc7-4699-9a10-2ee1e32e072c.png)

- object mode --> select the model’s mesh 
- Material properties on the right :  
  - click on the plus button to add a new material
  - click on "+ new" to create the new material and rename it "_shirt" 
- Follow the same steps for the second material and name it "_pants"

### 2.3. Assign the new materials to the appropriate polygons

![BlenderShirtMaterial](https://user-images.githubusercontent.com/80004856/126318741-37f3dc58-bcc4-4b30-874c-7a05949d4500.png)

- If you’re in the object mode , select the character's 3D mesh then select edit mode to be able to select the polygons of the mesh
- Edit mode → select faces →  start selecting the faces that correspond to the character’s shirt. The color of the face will turn orange when you select it.
- In Materials Properties , select the shirt material and click assign to assign the polygons selected to the shirt material newly created 
**Note : ** To visualize more clearly the effects: change the base color of the material in the materials property and select the viewport shading as a material preview. If some of the polygons were not selected right, select the missed ones and reassign the material. 
- Follow the same steps for the pants

## [3. Add the new character in Unity](#heading-2)

If you are not in the HDRP (High Definition Render Pipeline) mode, you will need to switch to it. Open the Graphics Settings window (menu: Edit > Project Settings > Graphics)

### 3.1. Create your new character's folder

- Create a new folder in the characters folder after your character's name in the Assets/Models/Characters. 
- Import the new mesh's .fbx to the folder
- Create a new "Textures" folder inside the new folder
- Create a new "Materials" folder inside the new folder and make sure of using the right syntax.
- Select the .fbx --> inspector --> materials --> extract textures and choose the textures folder newly created 

Your new character’s folder must now contain the .fbx , and two folders : Textures, Materials 

### 3.2. Generate the new materials 

- Drag the .fbx into the unity scene. Select it --> Inspector --> Add Component --> Add the AutodeskCharacterManager script 
In the inspector , edit the following to the script:
- add the character's name 
- drag the .fbx to the character's folder 
- drag the _color map from the textures folder to the color map 
- drag the _normal map from the textures folder to the normal map 
- choose the pants's color
- choose the shirt's color
- choose the color of the eyes 
- choose the model gender 
- click on generate the new character .

New materials ( body , left and right eyes, pants and shirt ) will be added in the materials folder and the transparent materials will be automatically assigned to the eyes. You can change some properties values of the materials if you want to make some changes, like changing the clothes wrinkles rotation , changing the clothes texture .. etc. 

- click on rescale hands if you find that the hands are not proportional
- click on fix the right hand's bones if you see that the right hand's bones are rotated 
 
Once you're happy with the results , click on create the prefab and your new character will be in the prefabs folder so that it can be used in any Unity project.
