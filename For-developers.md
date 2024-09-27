# Basics
The plugin created as a QgsProcessingAlgorithm for QGIS 3.16. The plugin don't use any external python libaries, only QGIS functions/algorithms and python basics functions. The plugin is a QgsProcessingAlgorithm, thus the developing must be happen as usual for QGIS processing algorithms.

# Changes
Every changes should have an own branch. If it's come from from an issue, please use the issue number as the branch name.   
Stick to the basics GUI of the QgsProcessingAlgorithm, and don't change it externally.  
Don't use external libaries, when modify the plugin.  
For debuging recommended to use ptvsd library and [debugvs QGIS plugin](https://plugins.qgis.org/plugins/debug_vs/). The debugging tools commented out in the code, to make things easier.  
More infromation to debug QGIS plugin [here](https://gist.github.com/thbaumann/73c873d4c49d8c1add8dc97359cebabe).
