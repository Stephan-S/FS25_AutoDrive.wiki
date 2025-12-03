Universal AutoLoad (UAL) works slightly differently in AutoDrive (AD) in FS25 than it did with AutoLoad in FS22.  
Loading only works when the vehicle is stationary. The destination points must therefore be set so that the loading area of the vehicle matches the location of the objects to be loaded. Everyone must try this out for themselves and, if several different vehicles are used, possibly also create several destination points.  
UAL offers the option of loading bales while driving, which is not currently supported by AD.  

## Requirements
- AutoDrive 3.0.0.8 or higher
- Universal AutoLoad 1.0.0.0 or higher

## Cargo (FillTypes)
UAL automatically recognizes loadable objects and their fill types (cargo such as bales or pallets). The F1 menu can be used to set which cargo is to be loaded. The default setting is “All,” so that when activated, all possible available goods are loaded.  
In AD, all possible cargo types are read in, including loose cargo, bales, big packs, pallets, etc. Unfortunately, it can happen that several fill types with the same name appear in the HUD, such as GRASS, GRASS_WINDROW, and DRYGRASS as “Grass”. Currently, some are not supported, such as cut trees or animals.  

## AutoDrive-HUD
The list of fill types is compiled for UAL with a few special features. The entry “_All” always appears in first position, which corresponds to the entry “All” in UAL. Logically, this cannot be selected in the multiselect.  
This is followed by all goods that can be loaded by UAL in alphabetical order. As usual, these can also be selected using multiselect, although it is not possible to select individual goods based on their fill level. The UAL setting, e.g. that only full pallets should be loaded, is therefore ignored.  

## Multiselect
If multiple entries are selected, each selected load is transferred individually to UAL during loading in order to selectively load the objects with this FillType. This is done sequentially, and after each loading process, there is a 3-second wait so that the objects can be placed/synchronized and UAL can respond to the change in FillType. Only when a loading process for one FillType is complete, the next one will be started.  
There are already more than 100 loadable FillTypes on standard maps. Therefore, you should limit your selection of loads to only those that are actually available at your destination. For example, if you have selected 20 fill types, then this means at least 20 x 3 seconds waiting time = 60 seconds of downtime, which is added to the duration of the loading processes.  
Before selecting too many or the wrong cargo items, you should therefore set the selection to “_All.” This will load all cargo items available at the destination in one single operation.  

## Fill levels
The setting “Unload fill level” refers to the minimum number of objects to be loaded. The process will only continue once the following number of objects has been loaded:
- 0% - 0 objects
- 10 bis 50% - 1 object
- 60% - 2 objects
- 70% - 3 objects
- 80% - 4 objects
- 85% - 6 objects
- 90% - 9 objects
- 95% - 19 objects
- 99% - 99 objects
- 100% - as many objects as will fit on the loading area  

This is calculated from the fill levels in UAL: total load capacity = loaded quantity + 1. If there is no more space on the loading area, the free capacity is set to 0, which is always considered full and ends the loading process.  
AutoDrive will stop loading when:
- there are no more objects in the UAL loading area
- all selected fill types (cargo) have been attempted to be loaded
- UAL reports that no more objects fit on the loading area  
- AND the minimum number of loaded objects set in the “Unload fill level” setting has been reached. In any case, at least 1 loading process will be started.  

## Settings
The settings “Autoload: Unload Position” and “Autoload: wait time un-/load” can be set globally or specifically for each vehicle. Since UAL defines the triggers for loading itself, no setting is necessary for this in AD.  
The setting for the waiting time is taken into account during loading and unloading. If objects are still being loaded 3 seconds after the start of the loading process, the system will attempt to load further objects with the same "FillType" for the set waiting time. In production, for example, it can sometimes take a while for pallets to spawn.  
When unloading, once the unloading process has started, the set time is simply waited for before proceeding with the next action.  