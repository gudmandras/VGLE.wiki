# Plugin description
QGIS plugin main purpose to create more homogeneous spatial distribution from a fragmented parcel system, through redistribution. Plugin for spatial grouping polygons which have the same value in certain field. The spatial grouping balanced by "balanced by field" and "threshold" parameter. Besides, the range of the grouping can be decrease with the "distance threshold" parameter.

## Installation
To install the latest development version of the plugin, follow these steps:   
1. Download the ZIP archive from the [main](https://github.com/gudmandras/VGLE/tree/main) branch
2. Unzip and copy the folder ORStools into your system's QGIS plugin directory:   
    Linux: ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins   
    Windows: C:\Users\USER\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins   
    Mac OS: Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins   
3. Restart QGIS and if necessary, activate the ORS Tools plugin over the Plugin Manager.

The plugin will be available over the official [QGIS plugin repository](https://plugins.qgis.org/plugins/fresh/) and is best installed from the QGIS built-in Plugin Manager.

## GUI 

## Input parameters
### Input layer
Vector layer with polygon geometries
### Give preference for the selected features
The selected features in the input layer will be used as origo polygons, and the grouping will be around these features. Without these, the origo polygons are the largest polygons per the assigned by field unique values.
### Only use the selected features
Only works, if the "Give preference for the selected features" parameter is True. If checked, only the selected polygons will used, else the selected and the largest polygons together.
### Use single holding's holders polygons
Use holder's polygons, which have only one polygons.
### Assigned by field
The field which contains holder of different number of features inside the input layer.
### Balanced by field
The value which applied for the assigned by field's unique values polygons. Recommended an area field.
### Distance threshold
The distance range within the grouping for a certain polygon happens. Distance in meter.
### Tolerance
The percent for the balance field.
### Swap to get
The method, with the grouping will be happen.  
Neighbours: Change he origo polygons neighbours.
Closer: Change to get closer the other polygons to the origo polygon.
### Output directory
The directory where the outputs will saved.


## Implemented algorithms ("Swap to get" parameters options)
### Neighbours
This function try to swap the neighbours of the holder central polygon(s) with his other parcels. 
### Closer
This function try to swap the parcels of the holder to get closer to the central polygon of the holder.
### Neighbours, than closer
### Closer, than neighbours  


