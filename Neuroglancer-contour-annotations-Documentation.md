## Volume session
- To draw/edit polygons of a volume (structure) user needs to start a session selecting the corresponding volume.
- User will have the option of drawing/editing polygons **ONLY** belonging to the volume that is selected in the session. 
- More details about volume session can be found in this design document [here](https://docs.google.com/document/d/1EOX_WuVZP5M6tXFWuI4yugBwIK_FyXaIspZHmYeRKxo/edit?usp=sharing).
### Start a new volume
- To start a new volume `left click` on the **V** shape icon in the toolbar of annotations tab.
- User has the option to select a `landmark` and `color` for the volume and finally do a `left click` on `Start a new volume`.
- **Insert demo gif to start a new volume**
### Edit an existing volume
- To edit an existing volume, user needs to first select the volume. To select the volume, `left click` on the volume in the list of annotations displayed and make sure its `pinned`.
- Once the volume is selected, `left click` on the **V** shape icon in the toolbar of annotations tab and finally do a `left click` on `Edit selected volume`.
- **Insert demo gif to edit a new volume**
### Close volume session
- Once the user is done with drawing/editing the polygons of the volume currently active in the session, user can close the volume session by doing a `left click` on the **V** shape icon in the toolbar of annotations tab and finally do a `left click` on `Close current active session`.
- **Insert demo gif to close an active session**


**Insert demo gif to start a new volume**
  * Details about starting a new volume, editing an existing volume and closing the current active session.
  * Details about different available volume modes
    * Draw mode
      * Functionalities without selecting polygon: start polygon, undo last drawn line segment, complete polygon, clone polygon
      * Functionalities with selecting polygon: clone polygon
    * Edit mode
      * Functionalities: move polygon vertices[make sure to have good border width], add new vertices, delete vertices, delete polygon, move entire polygon
      * Functionalities with selecting polygon: rotate, scale, clone polygon
    * Noop mode
      * Functionalities: normal neuroglancer functionalities.
