# Volume Modeler
An add-on for Blender that lets you build complex volumetric forms using SDF (Signed Distance Field) boolean operations, with a live point cloud preview and non-destructive layer stack.

Current verified compatibility is with Blender 5.1

----------------------
-----INSTALLATION-----
----------------------
  1. Download the volume_modeler.zip file.
  2. Open Blender.
  3. Go to Edit > Preferences and click on the Add-ons tab.
  4. Toward the top right of the preferences window is a dropdown arrow. Click on it and choose Install From Disk...
  5. Navigate to the downloaded .zip file and click Install From Disk.
  6. Verify that it is enabled by searching for 'Volume Modeler' in the add-on list and ensuring the checkbox is ticked.

The add-on lives as an N-Panel tab in the viewport called "Volume".


-----------------------
-----BASIC WORKFLOW----
-----------------------

  1. Select any mesh object in your scene and press the + button in the Source Objects list. The object will switch to wireframe display and be added to the volume stack.
  2. Add more objects the same way. Each new object defaults to a Union operation, combining it with everything above it in the list.
  3. Adjust the boolean operation per object using the icon to the right of its name: Union, Subtract, or Intersect.
  4. Use the Operation Layers section to apply smoothing or dilate/erode effects on top of the boolean result.
  5. When satisfied, click Commit to bake the result to a mesh. This removes all source objects and Volume Modeler data from the scene, leaving only the final mesh.


---------------------------
-----SOURCE OBJECT LIST----
---------------------------

This is the main working area of the add-on. Objects are processed from top to bottom, with each operation applied to the accumulated result of everything above it.

  The grip handle on the left side of each row is a visual indicator for the active selection. Clicking a row selects it and also selects the corresponding object in the viewport.

  The checkbox enables or disables an object's participation in the boolean stack without removing it from the list.

  The operation icon cycles through three modes:
  - Union: combines the object's volume with the current result
  - Subtract: cuts the object's shape out of the current result
  - Intersect: keeps only the region where the object and the current result overlap

  The up and down arrows on the right side of the list reorder entries. Since operations are applied top-to-bottom, order matters significantly.

  **Curves:** If you add a curve object, the add-on automatically converts it to a mesh using a circular cross-section profile before SDF conversion. A radius control (R) appears to the right of the operation icon, letting you adjust the profile thickness without entering the node editor.

  **Solo Mode:** The Solo button in the Source Objects header hides all source objects except the one currently selected in the list. This is useful for isolating a single piece to reposition it. Clicking a different row in the list swaps which object is visible. Turning Solo off restores visibility for all objects.


---------------------------
-----OPERATION LAYERS------
---------------------------

Layers are applied in order after all boolean operations are resolved, letting you post-process the combined SDF result.

  **Smooth:** Applies a mean filter to the SDF surface. Wid controls the neighbourhood radius (1-5) and Iter controls how many times the filter is applied. Lower width with more iterations tends to produce a more even result than high width alone.

  **Dilate/Erode:** Expands or contracts the surface. Positive values dilate (grow), negative values erode (shrink). The slider range covers the most useful range but values can be typed manually if you need more extreme results.

  Layers can be reordered, enabled/disabled individually, and stacked in any combination.


--------------------------
-----PREVIEW AND MESH------
--------------------------

The add-on operates in two modes, switchable at any time using the button at the bottom of the panel.

  **Build mode** shows a point cloud preview of the SDF surface. Each point is represented by a pair of crossed diamond shapes, visible from all angles, sized to approximate the voxel density. This preview updates live as you move source objects, change operations, or adjust layers. It is designed to be fast enough for interactive use without the overhead of full mesh generation.

  **Mesh mode** resolves the SDF to a polygon mesh in real time. This is heavier than the preview but gives you an accurate read of the final surface before committing.

  The **Voxel Size** setting in Global Settings controls the resolution of the SDF grid. Smaller values produce higher resolution results but are slower to evaluate. It is recommended to work at a larger voxel size during the creative phase and reduce it before committing.


---------------------
-----COMMIT----------
---------------------

Commit converts the current SDF result to a final polygon mesh and cleans up all Volume Modeler data from the scene.

  Before committing, the add-on will ask you to confirm. Once confirmed:

  1. The SDF is resolved to a mesh at the current voxel size.
  2. The result is verified to contain geometry. If the mesh is empty the commit is aborted and nothing is deleted.
  3. All source objects are removed from the scene.
  4. The node system, Volume Modeler collection, and all associated data are purged from the scene.
  5. The final mesh is moved to the scene root collection.

  The entire operation is undoable.


-----------------------
-----KNOWN LIMITATIONS--
-----------------------

  SDF operations are CPU-only in Blender 5.x. Complex stacks with many objects or high resolution settings can be slow to evaluate. The preview mode exists specifically to keep the working experience responsive.

  The point cloud preview is an approximation. The diamonds represent voxel positions projected onto the SDF zero-crossing surface, so there will be a slight positional offset from the true mesh surface, particularly at coarser voxel sizes.

  Curve-to-mesh conversion uses a 12-segment circular profile. Very small profile radii relative to the voxel size may not resolve correctly in the SDF.

  The add-on requires Blender 5.1 or later. The SDF grid nodes used internally were introduced in Blender 5.0 and are not available in earlier versions.


That should cover the basics. If you have questions or run into issues please feel free to open an issue on the repository.
