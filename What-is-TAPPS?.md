### What is TAPPS? ###
TAPPS is a platform for data manipulation and analysis. You can think about it as a simplified version of R (if you are an R user), or an extensible version of Microsoft Excel. It started off with technical and statistical analyses in mind but does not end with it. 

### Uses of TAPPS ###
In essence (short answer), TAPPS is a platform for Load-Dice-Analyze cycle: (1) Load: read in one or more data files into TAPPS, (2) Dice: extract part of the loaded data or merge data segments together, (3) Analyze: perform technical and/or statistical analyses on the original/extracted/merged data.

The long answer will go something like this...

Loading or reading one or more TAPPS-supported data files, as data source, into TAPPS is pretty standard. However, there is nothing to stop a plugin (more specficially, an importer plugin) to read data from a website; such as Yahoo Finance; or use any other data sources; such as social media data, network data, genome sequencing; or decipher some arcane data files.

Once the data source is loaded, you are not limited to the available data extraction/slicing/merging operations of TAPPS. Nothing stops anyone from developing a plugin to segment a series of images or video clips previously loaded into TAPPS (via importer plugin, of course) into more image frames.

Then, a plugin can collate the segmented image frames into a collage based on adjacent colours and brightness intensities, before applying a border-blurring scheme to smooth out the entire collaged image.

I am sure you can think of more crazy ideas...

The short of the long... Universe is the limit with plugins.

### I kept hearing about "plugins". What are they and why are they important? ###
Plugins are independent units of operations. The base system of TAPPS does not do anything really useful - it will be like Microsoft Excel without formulae; and for the heck of it, the base system of TAPPS does not even have a visual entity or spreadsheet for you to see your loaded data.

Everything, and I mean every function/feature/operation, is the work of different plugins. The base system of TAPPS provides the 3 primary colours; the plugins generate the millions of hues.