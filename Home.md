Welcome to the ParaView-SDE wiki!

Paraview Python docs: 
http://www.paraview.org/ParaView/Doc/Nightly/www/py-doc/

# Debugging aids:

     print(output.GetInformationObject(0))
     vtkdata = output.GetInformationObject(0).Get(vtkDataObject.DATA_OBJECT())
     print(vtkdata.GetPointData().GetAbstractArray(0))

# ParaView Notes:

Paraview hangs if ProcessRequest() returns 0

Paraview crashes unless the pipeline object defines at least 1 input and 1 output port, with the output port properly initialised (set DataType)

# VTK Notes:

Need to allocate cells when using vtkPolyData

When using datasetadapter's DataSet.append() method on an empty DataSet, make sure to first set the size of the DataSet otherwise the appended array will have size 0.

If FillOutputPortInformation does not return 1, the output port is silently reset after REQ_DATA_OBJECT (see vtkDemandDrivenPipeline::ExecuteDataObject and CheckDataObject).

Before a REQUEST_DATA, all the DATA_OBJECTS are reset through data->PrepareForNewData(). This means that REQ_DATA_OBJECT and REQ_INFORMATION shouldn't do any initialisation of the DATA_OBJECTS, but only of the vtkDataSets (see vtkDemandDrivenPipeline::ExecuteDataStart).

vtkPythonUtil::GetObjectFromPointer(obj) silently returns None if no VTK Python modules have been loaded.