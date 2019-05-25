Welcome to the Dyn2Calc.Xframe3d wiki!

## **Current Nodes**
* Dyn2Calc.Xframe3DExportXML
* Dyn2Calc.Xframe3DImportXML
* Dyn2Calc.Xframe3DSectionmappingRevitToXframe3D
* Dyn2Calc.Xframe3DSectionmappingXframe3DToRevit

## **Future Nodes**
* Dyn2Calc.Xframe3DMaterialsmapping
* Dyn2Calc.Xframe3DSteelconnections
* Dyn2Calc.Xframe3DRebar
* Dyn2Calc.Xframe3DSettings

## **New functionality**
* Revit to Xframe3d
* Mapping Steelsections
* Structural Columns


### **In Progress/known issues**

### **Revit to Xframe3d**
* Mapping Concrete section
** Rectangle
** L
** T
* Null Handling
* Center Handling
* Load families if not available
* Material
* Levels to Z

### **Xframe3d to Revit**
** Mapping Steelsections
** Mapping Concrete section
** Structural Columns
** Null Handling

Not supported yet:
* Materials
* Concrete section 
Only concrete sections are supported with a width between 100 and 600 and a height of 100 to 800 with an interval of 50 mm.

* Wood section
* Built-up section
* 
# Instructions

## Revit to Xframe3d
### Sectionmapping
In the node 'Xframe3DSectionmappingRevitToXframe' is a list included with all the sections in Revit and X-frame.

## Xframe3d to Revit



## XML Structure
* Nodes
* Supports
* Grids 
* Profiles

Material Type
0: Steel
1: Concrete

* Beams

