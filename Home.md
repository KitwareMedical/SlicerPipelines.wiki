# SlicerPipelines
SlicerPipelines is an extension for 3DSlicer that offers the ability to create simple modules (aka pipelines) via a GUI interface with no coding knowledge needed.

In general, the SlicerPipelines extension is meant to help improve efficiency when dealing with simple workflows. Two main modules currently exist:

1. Pipeline Creator - allows for the creation of pipelines
2. Pipeline Case Iterator - allows for automated running of a pipeline over all files in a directory

To add steps to your pipeline, press the “Insert Module” button in the Pipeline Creator. This will show a window where you can select the item you want to add. Pick the item you want, fill in its parameters, and then select the next item in the pipeline. You need to repeat this process until the pipeline has all the steps in your workflow.

Once all the steps have been appropriately captured in your pipeline interface, you can fill in the remaining fields like name and output directory, press Finalize and the pipeline will be created. You should be able to find your new pipeline in the modules dropdown under a “Pipeline Modules” folder, as well as in the “Insert Module” pop up of the Pipeline Creator, so you can use the new module as a piece in a future pipeline.

![PipelineCreator module](https://github.com/KitwareMedical/SlicerPipelines/blob/5e13e9dc927209fedc0bd08d626cf7fb9c2b1588/Screenshots/1.png?raw=true)
![Select Module pop up](https://github.com/KitwareMedical/SlicerPipelines/blob/5e13e9dc927209fedc0bd08d626cf7fb9c2b1588/Screenshots/2.png?raw=true)

---

SlicerPipelines is a Slicer extension made for SlicerSALT. To learn more about Slicer, SlicerSALT, and Slicer extensions, check out the following resources.

 - https://slicer.readthedocs.io/en/latest/
 - http://salt.slicer.org/
 - https://slicer.readthedocs.io/en/latest/user_guide/extensions_manager.html
