V0 mvp:

801pm 9/27/2025


Copied and pasted code pieces of CHATGPT notes together to work for me

```

import bpy

def get_or_set_material_to_obj(item, material_name ):

    if material_name in bpy.data.materials:
        mat = bpy.data.materials[material_name] #already exists
        item.data.materials.append(mat)
    else:
        mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
        item.data.materials.append(mat)
 
  
def select_option(code):
    
    for every in bpy.context.selected_objects:
        match(code):
            
            #add more cases
            case 1:
                get_or_set_material_to_obj(every,"Giro_rouge")
           
            case _:
                pass
        

select_option(1)

#meant to add new materials into a mesh. Works. But in object mode.
```

V1  924pm
Make a new case that replaces an existing slot by name only. The code does nothing. I need help.

```
import bpy

def get_or_set_material_to_obj(item, material_name, action):
    
    if item == 'MESH':
    
        match (material_name, action):
            
            case (material_name,"add"):
                
                #look the material slot up in the material collection
                if material_name in bpy.data.materials:
                    mat = bpy.data.materials[material_name] #already exists
                    item.data.materials.append(mat) #add the material
                else:
                    mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                    item.data.materials.append(mat)
                       
            #assume that there is a slot to replace. otherwise, do nothing.        
            case (material_name,"replace"): 
                
                target = bpy.data.materials["Giro_clear"]
                
                #go through all slots
                for i in range(len(item.data.materials)):
                    #if found, retrieve indice of expendable slot
                    if target == item.data.materials[i].name:
                        
                        if material_name in bpy.data.materials:
                            mat = bpy.data.materials[material_name] #already exists
                            item.data.materials[i] = mat #replace targeted material slot
                        else:
                            pass
                  
            case _:
                pass
    
  
def select_option(code):
    
    for every in bpy.context.selected_objects:
        match(code):
            
            #add more cases
            case 1:
                get_or_set_material_to_obj(every,"Giro_rouge","replace")
                
            case _:
                pass
        

select_option(1)


```


I want to make a script that replaces a slot with another by name. I tried using a range loop to retrieve the indice of a matching target material before checking if a material exists in bpy materials or not. But nothing's working.
ChatGPT said:
Got it — you want to replace a material slot on a mesh with another material by name. Let’s build this step by step.
Here’s a working example:

```
import bpy

# Name of the material you want to replace
old_mat_name = "OldMaterial"
# Name of the material you want to assign instead
new_mat_name = "NewMaterial"

# Get the active object
obj = bpy.context.object

if obj and obj.type == 'MESH':
    # Ensure the replacement material exists, create if not
    if new_mat_name in bpy.data.materials:
        new_mat = bpy.data.materials[new_mat_name]
    else:
        new_mat = bpy.data.materials.new(name=new_mat_name)

    # Loop through material slots
    for i, mat in enumerate(obj.data.materials):
        if mat and mat.name == old_mat_name:
            obj.data.materials[i] = new_mat
            print(f"Replaced {old_mat_name} with {new_mat_name} in slot {i}")
else:
    print("No mesh object selected.")
```

Key things to note:
obj.data.materials is the slot list, so you must assign into it by index (obj.data.materials[i] = new_mat).


Just checking with if old_mat_name in bpy.data.materials won’t tell you if the object uses it — it only tells you the material datablock exists in the file. That’s why we loop over the slots and compare each slot’s .name.



⚡ Question for you:
 Do you want the script to replace only the first matching slot (like above), or to replace all occurrences of that material across all slots in the object?
why use enumerate?
ChatGPT said:
Good question 👍
The reason to use enumerate is that you need both:
the material in the slot (mat)


the slot index (i) so you can replace it


Example with enumerate:
for i, mat in enumerate(obj.data.materials):
    if mat and mat.name == old_mat_name:
        obj.data.materials[i] = new_mat

If you just did:
for mat in obj.data.materials:
    if mat and mat.name == old_mat_name:
        mat = new_mat   # ❌ this won’t actually replace the slot

…it wouldn’t work, because you’re only reassigning the loop variable (mat), not the slot in obj.data.materials.
That’s why enumerate is useful: it gives you the index you can write back into.

👉 So: enumerate isn’t required for iterating — it’s required if you want to replace items inside the collection.
Do you want me to show you a version without enumerate that still works, using range(len(obj.data.materials))?
yes. that was my previous attempt
ChatGPT said:
Perfect 👍 If you prefer using a range loop, here’s how you’d do it:
import bpy

old_mat_name = "OldMaterial"
new_mat_name = "NewMaterial"

obj = bpy.context.object

if obj and obj.type == 'MESH':
    # Ensure replacement material exists, create if not
    if new_mat_name in bpy.data.materials:
        new_mat = bpy.data.materials[new_mat_name]
    else:
        new_mat = bpy.data.materials.new(name=new_mat_name)

    # Loop by index instead of enumerate
    for i in range(len(obj.data.materials)):
        mat = obj.data.materials[i]
        if mat and mat.name == old_mat_name:
            obj.data.materials[i] = new_mat
            print(f"Replaced {old_mat_name} with {new_mat_name} in slot {i}")
else:
    print("No mesh object selected.")

Why this works:
range(len(...)) gives you slot indices directly.


You retrieve the slot’s material with obj.data.materials[i].


If it matches, you overwrite the slot with obj.data.materials[i] = new_mat.


This is exactly what enumerate does under the hood, just a bit more manual.

👉 When you said “nothing’s working” in your previous attempt — do you want to paste your attempt here so I can point out the exact mistake? That way I can fine-tune the fix.


for i in range(len(item.data.materials)):
                #if found, retrieve indice of expendable slot
                if target == item.data.materials[i].name:
                        
                    if material_name in bpy.data.materials:
                            mat = bpy.data.materials[material_name] #already exists
                            item.data.materials[i] = mat #replace targeted material slot
                    else:
                            Pass


target = "Giro_clear" #old
                
                #check if material exists first
                if material_name in bpy.data.materials:
                    mat = bpy.data.materials[material_name] #already exists
                else:
                    mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                
                #then search through all materials by name until target is found
                for i in range(len(item.data.materials)):
                    if target == item.data.materials[i].name:
                        item.data.materials[i] = mat  #replace the slot

949pm Okay. So I fucked up when I tried the tuple cases.

The add case isn't working now. The reason the function hasn't thrown an error was because of the default case.

Solution: Get rid of the tuples!!! Make the cases string commands

958pm

So the if item == 'MESH': was causing a problem. I forgot to include a type attribute.


1006pm

Fixed.


target = "Giro_clear" #old
                
                #check if material exists first
                if material_name in bpy.data.materials:
                    new_mat = bpy.data.materials[material_name] #already exists
                else:
                    new_mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                
                for i in range(len(item.data.materials)):
                    mat = item.data.materials[i]
                        
                    if mat and mat.name == target:
                        item.data.materials[i] = new_mat
Chat gpt.



1012pm
Actually, my code was fine:
for i in range(len(item.data.materials)):
if target == item.data.materials[i].name:
item.data.materials[i] = mat  #replace the slot
 

