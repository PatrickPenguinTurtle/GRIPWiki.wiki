
##Interface Tour
The main window primarily consists of three views:  the preview, the palette, and the pipeline views.

![GRIP views](https://cloud.githubusercontent.com/assets/3857381/11023110/ad713db2-863d-11e5-8f47-a277ff9276e3.jpg)

***

##Pipeline View
The most important of the three views is the pipeline view.  The pipeline view shows you a diagram of all of the steps, sockets, and connections in your pipeline.

* Connections:

  Connections are created between sockets by clicking on one socket and dragging to a different one. Connections can be deleted by clicking on one of the sockets the connection is attached to. 

  ![Connections](https://cloud.githubusercontent.com/assets/3857381/11023295/d91e1caa-8642-11e5-9316-2a9339331994.jpg)

* Preview button:

  Preview buttons look like this:
![Preview button](https://cloud.githubusercontent.com/assets/3857381/11023298/e5243a5c-8642-11e5-9307-167f0bc40878.jpg)

  The preview button toggles a view of the image at that step in the pipeline.  For example, a simple image filter like a Gaussian blur would have a preview that displays the result after the image is passed through the Gaussian blur filter.  This preview is not actually passed along the pipeline, it’s just there to help you figure out what is going on at that point in the pipeline. 

* Other inputs:

  For sockets not associated with a connection, you can enter input manually.


***

##Preview View

![previewview](https://cloud.githubusercontent.com/assets/3857381/11023105/96344086-863d-11e5-8d1d-ee3e1e5a15bd.jpg)

The preview view is where you can see the previews of a step that you gave toggled from pressing its view button. 



***

##Palette View

![paletteview](https://cloud.githubusercontent.com/assets/3857381/11023099/793f5362-863d-11e5-9dd7-91ede8a6e828.jpg)

The palette view is where you can find steps to add to your pipeline. You can add a step to your pipeline by simply dragging the step from the palette pane and dropping it in the pipeline pane, or by double-clicking the step in the palette pane (this adds the selected step to the end of the current pipeline).