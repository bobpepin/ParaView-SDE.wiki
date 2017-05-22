Welcome to the ParaView-SDE wiki!

Paraview Python docs: 
http://www.paraview.org/ParaView/Doc/Nightly/www/py-doc/

Traps:

Before a REQUEST_DATA, all the DATA_OBJECTS are reset through data->PrepareForNewData(). This means that REQ_DATA_OBJECT and REQ_INFORMATION shouldn't do any initialisation of the DATA_OBJECTS, but only of the vtkDataSets (see vtkDemandDrivenPipeline::ExecuteDataStart).

If FillOutputPortInformation does not return 1, the output port is silently reset after REQ_DATA_OBJECT (see vtkDemandDrivenPipeline::ExecuteDataObject and CheckDataObject).

vtkPythonUtil::GetObjectFromPointer(obj) silently returns None if no VTK Python modules have been loaded.


