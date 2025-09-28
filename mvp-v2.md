1126pm 9/27/2025 saturday



import bpy


def set_material_to_obj(item, material_name, action):
  
    match action:
            
        case "add":  
           
            #look the material slot up in the material collection
            if material_name in bpy.data.materials:
                mat = bpy.data.materials[material_name] #already exists
                item.data.materials.append(mat) #add the material to obj
            else:
                mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                item.data.materials.append(mat)
                        
        case "replace": 
                
            target = "Giro_blue" #old
                
            #check if material exists first
            if material_name in bpy.data.materials:
                mat = bpy.data.materials[material_name] #already exists
            else:
                mat = bpy.data.materials.new(name=material_name) #doesn't exist yet.
                
            #find name of item in obj to replace
            for i in range(len(item.data.materials)):
                if item.data.materials[i].name == target:
                    item.data.materials[i] = mat

#added those two last
        case "delete":    #delete specific material in the index
            
            #find name of item to replace
            for i in range(len(item.data.materials)):
                if item.data.materials[i].name == material_name:
                    item.data.materials.pop(index=i)
                    break  #after deletion to avoid index error for property collection 
            
        case "flush":   
            item.data.materials.clear() #all materials from the material index of an object
             
        case _:
            pass
    
  
def select_option():
    
    for every in bpy.context.selected_objects:
        
        if every.type == 'MESH':
        
            set_material_to_obj(every,"Giro_clear","delete")
        
        
select_option()


1130pm
Now this code is ready for automating the task of handling materials for objects. It successfully deleted the Giro_clear material from all 3 vector lightbar lights and left Giro_rouge alone to take over

V2.1


def select_option():
    
    for every in bpy.context.selected_objects:
        
        if every.type == 'MESH':
            
            new_mats = ["Giro_rouge", "Giro_blue"] #new array
        
            for m in new_mats:
                set_material_to_obj(every, m, "delete")
        
        
select_option()


