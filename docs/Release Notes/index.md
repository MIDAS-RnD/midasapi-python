# Release Notes


## Version 1.7.9

Released on - 17 Nov 2026

#### What's New

- Result.atNode() function to quickly get result at single node for a load case.

#### Fixes

- Section CG calculation in Line to Plate utility.



## Version 1.7.8

Released on - 10 Nov 2026

#### What's New

- Added Composite Section support in the CS Beam Force and Stress result tables.



## Version 1.7.7

Released on - 29 Oct 2026

#### What's New

- Faster list processing for Structure Groups.
- Added error messages for LLM models.
- Improved `Model.getBounds()` and Story auto generate (now uses bounds).
- Improved Thickness sync.
- Added Settlement Group for sync.
- Added clear function for Settlement.
- Added Moving Load clear.
- Added `M_Table` input for Table options.
- Improved Auto Generate of Taper Group.
- Improvements in `MIDAS_Model`.

#### Fixes

- Fixed `BeamEndRelease` ID calculation.
- Fixed Heat Source clear.
- Fixed ID issue for Loft Groups.
- Fixed Load Combination sync.



## Version 1.7.6

Released on - 23 Oct 2026

#### What's New

- Added `BeamEndRelease` clear to `Boundary.clear`.
- Added local configuration file.
- Added `NX.SHOW_OUTPUT_IN_TERMINAL` to suppress warnings and outputs.
- Added `NX.SAVE_DEBUG_LOG`.
- Added `LaunchNX` and `MIDAS_Model`.
- Improved box select.
- Added `__quickTimeOut__` option for analyse.



## Version 1.7.5

Released on - 12 Oct 2026

#### What's New

- Plate: added check for quad vertices in wrong order, which are now fixed automatically.
- Multiple Structure Groups can now be assigned to nodes.
- Added `Alignment.mesh` function.
- Added `utils.CrossBeams()` helper.
- Added `utils.AlignLocalAxis`.



## Version 1.7.4

Released on - 06 Oct 2026

#### What's New

- Added Support Group name sync.
- Added function to delete elements from Element IDs.
- Beam Load sync now includes `bProj` and Load Group.
- Material sync now includes TD Matlink sync.
- Updated default unit logic.
- Added `Model.sync`.
- Added overall Time History (TH) functions.
- Updated Temperature load for PSC beam.

#### Fixes

- Fixed Tapered Section auto generate.
- Fixed Beam Stress diagram (`OPT_MAX_ALL` key).




## Version 1.7.3

Released on - 25 Sep 2026

#### What's New

- Request session added for faster sequential requests.

#### Fixes

- Improved chunking logic (uses `math.ceil`).



## Version 1.7.2

Released on - 22 Sep 2026

#### What's New

- Elastic Link: added `rigid` flag for linear springs.
- Added Wall stiffness scale factor (`Element.Wall_StiffnessScaleFactor`).
- Added option to send data in chunks (`NX.SEND_IN_CHUNKS = True`).
- Added option to send MCT(`Model.sendMCT('')`).
- Added Result Table Backend option to obtain data in desired format (`TableOptions.BACKEND = 'JSON' or 'Pandas' or 'Polars'`).
- Added `create` and sync delete function.
- Added sync for:
    * Plane Load (`Load.PlaneLoad`)
    * Local Axis
    * Response Spectrum function (`RS.Function`)
    * Time History function (`TH.Function`)
    * Construction Stage (CS)
    * Heat of Hydration (HOH)
    * Prestress
- Added delete (and clear) for:
    * Construction Stage (CS)
    * Heat of Hydration (HOH)
    * Prestress
- Improved Line to Plate to support complex offsets and tapered sections.
- Added `Node` set for fast creation of nodes.
- Added `Element` set for fast creation of elements.


## Version 1.7.1
Released on - 24 Aug 2026

#### What's New
*  Added HOH creation in model creation.
*  Added nodal mass creation and clearing in Load.
*  Added ChangeProperty support in `Material.create()`, `Material.delete()`, and `Material.clear()`.
*  Added Plate edge display in model visualisation, `Model.visualise()`.
*  Added thermal properties input for Materials (Heat Conduction and Specific Heat).
*  Improved selection logic for better performance, especially with larger sparse models. `Model.Select`

#### Fixes  
*  Fixed issues affecting the displacement result table.
*  Fixed `Load.SW` clearing during sync.
*  Multiple support definition at a single node.




## Version 1.7.0

Released on - 17 Aug 2026

#### What's New

- Added `Model.snap()`, `Model.visualise()`, and `Model.goFigure()`.
- Added `Model.Select.Polygon`.
- Added Cutting Line (`ResultGraphic.CuttingLine`) and Cutting Plane(`ResultGraphic.CuttingLine`).
- Added Plate Stress result graphic (`ResultGraphic.PlateStress`).
- Added Cutting Diagram option for Plate diagrams(`ResultGraphic.CuttingDiagram`).
- Added Heat of Hydration:
    - Analysis control (`AnalysisControl.HeatOfHydration`)
    - Ambient Temperature function (`HoH.Ambient_Temperature_Function`)
    - Convection Coefficient function (`HoH.Convection.Coefficient_Function`)
    - Convection Boundary (`HoH.Convection.Coefficient_Function`)
    - Prescribed Temperature (`HoH.PrescribedTemperature`)
    - Heat Source Function(`HoH.HeatSource.AssignHeatSource`)
    - Assign Heat Source (`HoH.HeatSource.Function`)
    - Pipe Cooling (`HoH.PipeCooling`)
    - Construction stages (`HoH.CS`)
- Added Angle and T-shape in Shape (`Shape.angle_shape` and `Shape.t_shape`).
- Added Result Table for:
    - **HOH:** Stress, Temp, Disp, Tensile Stress, Pipe Temp
    - **TH:** Disp, Vel, Acc, Beam Force, Truss Force, Plate Force, Solid, Wall, Stress
    - **Vibration:** Mode Shape
    - **Buckling:** Mode Shapes
- Added Time History loading:
    - TH Case (`TH.Case`)
    - TH Function  (`TH.Function`)
    - Dynamic Nodal Load (`TH.DynamicNodalLoad`)
    - Time Varying Static Loads (`TH.TimeVaryingStaticLoad`)
    - Ground Acceleration (`TH.GroundAccel`)
    - Multiple Support Excitation (`TH.MultipleSupportExcitation`)

#### Fixes

- Fixed `Model.save()` not working with default parameters.
- Fixed `Element.sync()` not working with Solid elements.
- Added `create` and `clear` commands for Specified Displacement to `Load.create` and `Load.clear`.
- Undefined load cases and load groups are now created automatically; previously, an error was raised.
- Improved Moving Lane application; no Moving Code request is sent each time.


## Version 1.6.9
Released on - 21 July 2026

#### What's New
*  Added `Material.ChangeProperty`
*  `Model.getUnits()` to get current unit system of model.    
*  `Model.syncUnits()` to sync python model units with model (used for gravity value).    
*  Added `Section.fromShape`
*  Added `Shape` function to generate parametric shapes.


#### Fixes   
*  Fixed `Load_case` id and number reset when sync is used.



## Version 1.6.8
Released on - 9 July 2026

#### What's New
*  Added Story feature (GEN NX) and `Story.autoGenerate()` to replicate GEN NX functionality.   
*  Added `Plate.extrudeLine` to create plates from existing 1D elements.    
*  Value type section inputs :  (Area, Ixx, Iyy, Izz).    


#### Fixes   
*  Failed `Model.IMAGE` and `Result.IMAGE` returns an image with details.    


## Version 1.6.7
Released on - 17 June 2026

#### What's New
*  Added `yEcc` option in `utils.Alignment`.    
*  Added `RS.Function.Peru` to create RS as per E030:2026 Peru code.   
*  Added Plane Load function - `Load.PlaneLoad_Define` and `Load.PlaneLoad_Assign`.    
*  Added Hydrostatic Pressure function - `Load.HydrostaticPressure`.  
*  Added Solid modelling options - `Solid.extudeFromPlates` , `Solid.fromPoints` and `Solid.fromMSHfile`


## Version 1.6.6
Released on - 2 June 2026

#### What's New
*  Simplified Eigen Value Analysis control function.   
*  Added Response Spectrum function and Case.   
    - `RS.Function.User`   
    - `RS.Function.India`   
    - `RS.ModalCombination`      
    - `RS.Damping.Modal`   
    - `RS.Damping.MassStiffness`   
    - `RS.Damping.StrainEnergy`   
    - `RS.Case`    
*  Added Tapered Composite PSC-I section.    
*  Added J end tapering option for `Offset` function.   
*  Improved Temperature load defintion.   
*  Added `R` - Round , Radius option to tendon profile input.   


#### Fixes   
*  Disabled warnings when syncing Load Combinations.   


## Version 1.6.5
Released on - 13 May 2026

#### Fixes   
*  Fixes Moving load Case function.


## Version 1.6.4
Released on - 11 May 2026

#### What's New
*  Updates to `Analysis Control` functions.   
*  Added `CS.clear()` to clear all CS data (Stage, Timeload, CreepCoeff, Camber and Composite Section for CS).   
*  Added helper / type hints to functions.   
*  Added `utils.SoftSelection()` function. Returns node IDs with a weight corresponding to distance from a point.   


## Version 1.6.3
Released on - 5 May 2026

#### What's New
* `order` option in `elemsInGroup` and `nodesInGroup` to sort the output.   
```py
elemsInGroup('StrGroupName',order='XYZ')
```
* Moving Load Cases option for KSCELSD15, Korea, AASHTO Standard, AASHTO LRFD, PENNDOT, Taiwan, Canada, Australia, Russia are added.   
* Added `bDistOutput` in nodesInRadius function to obtain tuple (node IDs , distance) from the given point location.   
* Added `Offset.LC()`, `Offset.LT()`, `Offset.LB()`, `Offset.RC()`, `Offset.RB()`, `Offset.RT()` functions in Offset.   
* Added `reverse` parameter in LineToPlate function.      


#### Fixes   
* Loads with all zero inputs (ie. Nodal force with FX,FY,FZ,MX,MY,MZ =0) are discarded.   


## Version 1.6.2
Released on - 20 April 2026

#### What's New
* View.Display() option to view loads in the viewport. 
* Added CS.STAGE.clear() command.   
* STEP_INDEX parameter in CS.STAGE for easier step selection in result image/table.   
* CS_StepIndex parameter in RESULT.IMAGE command.      
```py
for stage in CS.STAGE.stages:
    stg_file_BMD = f"SFD_{stage.NAME}.jpg"
    Result.IMAGE(resG_bmd, stg_file_BMD, CS_StageName=stg_name,
        CS_StepIndex=stage.STEP_INDEX[-1]  									# Use last step index
    )
```

#### Fixes   
* Model.create() will now create floor loads.   



## Version 1.6.1
Released on - 15 April 2026

#### Fixes   
* Fixed error with node assignment.    
* Restores original parameter name for lane width and allowable width for backwards compatibility.   


## Version 1.6.0
Released on - 13 April 2026

#### What's New
* Added `Model.getSelected` for retrieving selected nodes/elements ID.    
* Added `Load.Misc.PreCompositeSection`.    
* Added `maxID` in Node for faster automatic Node ID assignment.       
* Added error messages ouput if request fails (eg. beam load applied to truss now returns clear error instead of silently failing).       

#### Fixes   
* Speed improvement in `utils.Line2Plate`.     
* Clear Parameter names for Line Lanes.     


## Version 1.5.9
Released on - 09 April 2026

#### What's New
* Added `Node.fromList` for quick creation of nodes.    
* Added `Load.FloorLoadDefine` and `Load.FloorLoadAssign` to create Floor loads.    

#### Fixes   
* Defining new structure group with existing name will display warning and updates the group.    
* HTTP method request checks added in `MidasAPI` function.    
* Structure groups now support tuple, set, list and numpy array as input.   



## Version 1.5.8
Released on - 26 March 2026

#### What's New
* Added Radius input in Tendon Profiles. New input parameters :   
    - `prof_xyzR`   
    - `prof_xyR`   
    - `prof_xzR`    

* Added `Tendon_Loss` table in Result Table. **`Result.TABLE.Tendon_Loss()`**    
* Added warning when `midas_civil` is used with GEN NX   

#### Bug Fixes   
* Fixed Tendon Profile Insertion Point - End location . Earlier always set to `'END-I'`.


## Version 1.5.7
Released on - 20 March 2026

#### What's New
- Implemented `Model.getBounds()` method   
- Added `Model.bound` property  to return the model dimensions   
- Added `Model.close()` function   
- Added `Model.saveStageAs()` function   

- Model Selection Option
    - Line  
    - Line Along X,Y,Z 
    - Box  
    - Plane XY,YZ,XZ  
    - Type, Material, Section     

- Added `utils.RC Grillage()` function  
- Added `Model.IMAGE()` function  

- Added `View` class to customise viewport display.
    - Image Size  
    - Hidden View 
    - Active  
    - Angle  

- Added `Result.IMAGE()` function  
- Added `ResultGraphic` to customised Result images


## Version 1.5.6 - 1.5.5 
Released on - 13 March 2026

#### What's New
* Added `Boundary.BeamEndRelease`
* Structure Groups with name starting with `#` are skipped in Group creation (can be used as temporary groups for selection)   
* Optimised Model.Select.Line() and Model.Select.Box()
* Output of Model.Select.Line() is ordered on basis of distance from the start point.

#### Bug Fixes   
* Fixed missing `CENTER` property for Tension only, Compression only and Solid elements.

## Version 1.5.4
Released on - 10 March 2026

#### What's New
* Design Parameters for Tapered PSC Value Section   
* Auto Generation of Tapered Group   
    `NX.autoTaperGroup = True`  or   
    `Section.TaperedGroup.autoGenerate()` before Model.create()   
* `NX.print_box()` function for easy command line printing

#### Bug Fixes   
* Fixed `from __future__ import annotations` error

## Version 1.5.3
Released on - 8 March 2026

#### Bug Fixes   
* Automatic Transfer length in Tendons      

## Version 1.5.2
Released on - 1 Mar 2026

#### What's New
* 3D Alignment transformation  
* Design Parameters for PSC Value Section
* Multiple holes support for `Element.Plate.fromPoints()`   


## Version 1.5.1
Released on - 27 Feb 2026


#### What's New
* 3D Alignment - Separate interpolation for Z axis  
* Data type conversion for Result Tables
* Added Tutorial 1 example


## Version 1.5.0
Released on - 17 Feb 2026

#### What's New
* Tapered PSC Value Section   
* Tapered Section byShape   
* Material.sync() has new inputs : `bMaterialParam`   
    - `bMaterialParam` - adds property in Material object    
        Added properties 

        | Property	 |	Name	|
        |--------|-------|
        | Elastic Modulus	|	`mat.E` |
        | Poisson's Ratio	|	`mat.V`    |
        | Coeff. Thermal Exp	|	`mat.ALPHA`    |
        | Weight Density	|	`mat.W` 	|
        | Damping	|	`mat.D`  |   

* Helper Classes for Support, Elastic Link , Rigid Link , MLFC  

#### Bug Fixes   
* Fix Model.maxID updates    


## Version 1.4.9
Released on - 12 Feb 2026

#### What's New
* Section.sync() has two new inputs : `bSectionProperty`  , `bDBSectParams`   
    - `bSectionProperty` - adds Section property in section object   
        Added properties 

        | Property	 |	Name	|
        |--------|-------|
        | Area	|	`sec.AREA` |
        | Eff. Shear Area Y	|	`sec.ASY`    |
        | Eff. Shear Area Z	|	`sec.ASZ`    |
        | Torsional Resistance	|	`sec.IXX` 	|
        | Moment of Inertia Y	|	`sec.IYY`  |
        | Moment of Inertia Z	|	`sec.IZZ`	|  

    - `bDBSectParams` - adds `PARAMS` to DB section parameters  
        DB sections are codal sections and hence contains only Code Name and Section Name. Incase section dimensions are need, this option can be used.
        Parameters are stored in `sec.PARAMS`

* Element.sync() will call Node.sync() if no Node data is present to prevent errors during length/area calculation   
* Wall Elements added (GEN NX)  


#### Bug Fixes
* Load Case creation and sync creates untupled cases
    eg. earlier to access name of a load case , we used `lc.NAME[0]`.
    Now, `lc.NAME`



## Version 1.4.8
Released on - 5 Feb 2026

#### Bug Fixes
* Sync issues fixed for Material, Load Case and Load Combination


