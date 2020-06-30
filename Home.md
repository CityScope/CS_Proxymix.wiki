# DXF Input Production:

To be compatible with the ABM framework, the **DXF file import** needs to respect some specifications.

Each element of the dxf file describes physical space that have a different function in a separated layer. 

A compatible dxf should specify at least
- "Walls";"Entrance";"Offices";"Supermarket";"Meeting rooms";"Coffee";"Storage";"Furniture";"Toilets";"Elevators";"Stairs";"Doors";"Chair";

Ones the dxf is ready please place it in
````includes/MY_NEW_SITE/building.dxf```` 

# DXF Validation 
1. Open ```` models/ToolKit/DXF_Validator.gaml````
2. Add your dataset in the useCase at the end of the ````ValidatedDXF```` experiment (both in the among list and in the Current one)
`````
experiment ValidatedDXF type: gui
{   
parameter 'fileName:' var: useCase category: 'file' <- "MY_NEW_SITE" among: ["MY_NEW_SITE","MediaLab",...];
  output
  {	
  ....
  }
}
`````
3. Run the ValidatedDXF 
4. An error pop up wil show up if some elements are missing of if there are useless ones 
5. Press ````Ok````
6. The dxf file is finally displayed in a ```map```window 
