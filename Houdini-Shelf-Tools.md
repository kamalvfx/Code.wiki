#### Viewport Capture
```python
import os

cur_desktop = hou.ui.curDesktop()
scene_viewer = hou.paneTabType.SceneViewer
scene = cur_desktop.paneTabOfType(scene_viewer)
scene.flipbookSettings().stash()
flip_book_options = scene.flipbookSettings()

# create output path
flip = hou.expandString('$JOB')+ "/flip/"
hipname = hou.expandString('$HIPNAME')
folder = flip + hipname
path = folder + "/" + hipname + ".$F4.jpeg"

if os.path.exists(folder) < 1:
    os.mkdir(folder)

# startframe and endframe
startframe = int(hou.expandString('$RFSTART'))
endframe = int(hou.expandString('$RFEND'))

# run flipbook with custom settings
flip_book_options.output(path) # Provide flipbook full path with padding.
flip_book_options.frameRange((startframe, endframe)) # Enter Frame Range Here in x & y
flip_book_options.useResolution(0)
# flip_book_options.resolution((1080, 720)) # Based on your camera resolution
scene.flipbook(scene.curViewport(), flip_book_options)
```
#### Increment Version
```python
hou.hipFile.saveAndIncrementFileName()
```
#### Object Merge From Null
```python
try:
    null = hou.selectedNodes()[0]
    if null.type().name() == "null":
        name = null.name()
        null_name_list = name.split("_", 1)
        if len(null_name_list) > 1:
            suffix = null_name_list[1]
            parent = null.parent()
            om = parent.createNode("object_merge")
            full_name = om.name() + "_" + suffix
            om.setName(full_name, 1)
            null_path = null.path()
            om.setParms({"objpath1": null_path, "xformtype": 1})
            om.moveToGoodPosition(move_inputs=False, move_unconnected=False)
        else:
            hou.ui.displayMessage("Please rename the node with OUT prefix")
    else:
        hou.ui.displayMessage("Please select a null node")
except:
    hou.ui.displayMessage("Please select a null node")
```
#### Copy Output Path of ROPs for Nuke
```python
import hou
nodes = hou.selectedNodes()

paths = []
# run through nodes for path.

for node in nodes:
    path_parm = node.parm("ar_picture")
    path = path_parm.evalAsString()
    fixed_path = path.rsplit("/", 1)[0] + "/"
    
    # replace frame num with hashes.
    #split_path = path.rsplit(".", 2)
    #fixed_path = split_path[0] + ".####." + split_path[2]
    
    paths.append(fixed_path)

paths = '\n'.join(paths)

hou.ui.copyTextToClipboard(paths)
```
#### Post Sim Scale RBD objects
```c
float realage = max(0, f@Frame - i@bframe);
matrix3 xform = primintrinsic(0, "transform", i@ptnum);
float maxsize = pow(fit01(rand(@id), 1, 1.2), 2);
xform *= fit(realage, 0, chf("scale_up_frames"), 0, maxsize);
setprimintrinsic(0, "transform", i@ptnum, xform, "set");
vector scale = cracktransform(0, 0, 2, 0, xform);
f@pscale = avg(scale);
```