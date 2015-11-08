
##Interface Tour
The main window primarily consists of three views:  the preview, the palette, and the pipeline views.

![GRIP views](https://cloud.githubusercontent.com/assets/3857381/11023110/ad713db2-863d-11e5-8f47-a277ff9276e3.jpg=100x20)

##Pipeline View
The most important of the three views is the pipeline view.  The pipeline view shows you a diagram of all of the steps, sockets, and connections in your pipeline.

* Connections:

Connections are created between sockets by clicking on one socket and dragging to a different one. Connections can be deleted by clicking on one of the sockets the connection is attached to. 

* Preview button:

The preview button toggles a view of the image at that step in the pipeline.  For example, a simple image filter like a Gaussian blur would have a preview that displays the result after the image is passed through the Gaussian blur filter.  This preview is not actually passed along the pipeline, it’s just there to help you figure out what is going on at that point in the pipeline. 

* Other inputs:

For sockets not associated with a connection, you can enter input manually.


##Preview Pane

The preview view is where you can see the previews of a step that you gave toggled from pressing its view button. 



##Palette Pane

The palette pane is where you can find steps to add to your pipeline. You can add a step to your pipeline by simply dragging the step from the palette pane and dropping it in the pipeline pane, or by double-clicking the step in the palette pane (this adds the selected step to the end of the current pipeline).
