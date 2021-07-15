# Nextr Rig UI Debugger
This script allows you to easily create [Nextr Rig UI's](https://github.com/nextr3d/Character-UI/wiki/Nextr-Rig-UI)

![UI showcase](https://imgur.com/VelESHP.png)

The workflow for no is to open and run this script manually from the text editor. 

# Collections

This script should be able to handle adding all of the necessary collections for the main script. It's as easy as selecting the armature to which you want to add the UI. Click the **Enable Nextr Rig** button which will generate some needed custom properties. Than all you have to do click the buttons to create all of the collections(If your character doesn't have hair you don't need the collection).

# Attributes

Attributes allow you to add almost any element from the Blender's UI to the Character UI. It's very useful for adding for example color selectors from some material (Iris color, you don't need to select the Eye object, go to it's material and change it there).

These attributes can also be synced which basically means that attributes with the same data type can read the value from the UI. Useful when you have the same type of modifier on multiple objects and you want them to be either enable or disabled at the same time.

All of the things above are done by right clicking the desired control and either clicking **Add Attribute** or **Sync to Attribute**. You can later change this in the Debugger UI.


## Visibility of attributes

Attributes can change their visibility in the UI either driven by a data path which is than compared to the expression you can specify or by a bone and checking if the bone is selected or not (useful for IK/FK toggles visible only when arm is selected).

### Data Path

![UI Data Paths](https://imgur.com/CDaBeIB.png)

This UI is very similar to the UI used to setup drivers. You must select the type ID-Block, than select the actuall ID-Block and in the Data Path input insert the Data Path which you get by right clikcing the property of which you want to get the property and click the *Copy Data Path*.

The expression can be any valid python expression. In the picutre you can see `==2` this expression is going to result in the attribute being visible only when ``bpy.data.worlds["World"].node_tree.nodes["Background"].inputs[1].default_value`` equals to **2**. 

Here are some possible expressions:
 - `==True` - visible only when the value is *1* or *True*
 - `>=0` - visible only when the value is greater or equal to 0
 

 ### Bone

 ![UI Bones](https://imgur.com/EyY5EDP.png) 

 Alternative to Data Paths is visibility driven by bones. It's very usefull if you want some attributes hiden byt the users selection context for example show only IK/FK switch when you select hand. 
 
 You just have to select the armature and than the bone and decide if the attribute should be visible when the bone is or is not selected.

**Current limitation is that you can't move attributes between panels!**


