1020pm 9/27/2025

V1


import bpy

def set_material_to_obj(item, material_name, action):
  
    match action:
            
        case "add":
                
            #look the material slot up in the material collection
            if material_name in bpy.data.materials:
                mat = bpy.data.materials[material_name] #already exists
                item.data.materials.append(mat) #add the material
            else:
                mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                item.data.materials.append(mat)
                       
                  #added feature
        case "replace": 
                
            target = "Giro_blue" #old
  
            #check if material exists first
            if material_name in bpy.data.materials:
                mat = bpy.data.materials[material_name] #already exists
            else:
                mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                
            #find name of item to replace
            for i in range(len(item.data.materials)):
                if item.data.materials[i].name == target:
                    item.data.materials[i] = mat

        case _:
            pass
    
  
def select_option():
    
    for every in bpy.context.selected_objects:
        
        if item.type == 'MESH':
        
            set_material_to_obj(every,"Giro_clear","replace")
        
        
select_option()

