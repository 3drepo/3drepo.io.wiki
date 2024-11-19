# Drawing

Drawings are displayed using the `viewer2D` React component.


## Supported Image Formats

The component supports raster and vector images. Examples of raster images include JPGs and PNGs. Examples of vector images include SVGs and PDFs, as well as formats such as DWGs and DXFs. The `viewer2D` component in turn uses the `drawingViewerImage` or `svgImage` components, depending on whether the image to be displayed is a raster or vector image, respectively. It is expected that users will almost always be using vector drawings.

![image](https://github.com/user-attachments/assets/bb3d9b76-f79d-4376-8329-783d0b18af74)

(Above) The 2D viewer side-by-side with the 3D viewer. Though the 2D viewer does not need the 3D viewer to operate, it is only ever used in the context of the 3D view.

## Pre-processing

All vector drawings uploaded by the user are delivered to the frontend as SVGs. Currently DWGs and PDFs are supported. These are processed into SVGs once, on upload, by bouncer or Inkscape, and the SVG export stored in the database.

## Transforms

Panning and zooming of an image is supported through the HTML transform API. Within the `viewer2D` component, a transform is applied to the image tag inside the container, which offsets & scales the tag to implement panning and zooming.

For the `drawingViewerImage`, this is applied directly to the image tag holding the raster. For svgImage`, this prompts an re-rasterisation (see *SVG Rendering*).


## Interaction
### Pan/Zoom
The main react component that contains all the elements to render/pan/zoom the image is `Viewer2D` (_src\v5\ui\components\viewer\drawingViewer\viewer2D.component.tsx_ in the source code)

![Simplified react integration diagram](https://github.com/user-attachments/assets/11230b3d-b994-46d0-af6b-73ca82a73cb7)

You can see in the diagram that there `Viewer2D` uses `CentredPanZoom` which in turn is an extension of `PanZoomHandler` (provides extra functionality to center the image easily and zoomin/zoomout as if the user zoomed by using the mousewheel in the center of the viewport).
`PanZoomHandler` provides an abstract layer to manage the pan and zoom of either `DrawingViewerImage` or `SVGImage` so it's not necessary for these to manage pan/zoom by themselves. `PanZoomHandler` uses in turn an abstraction of these Image renderers in the form of the `ZoomableImage` interface. Via that interface `PanZoomHandler` suscribes to the browser events (_'wheel', 'mousemove', 'mousedown','mouseup_' and _'mouseleave'_), calculates the transform and set that transform value to `ZoomableImage`. It also uses an internal inertia/animation engine to pan/zoom.

### Reusability 
`PanZoomHandler`, `CentredPanZoom`,`PannableSVG` and `ZoomableImage` are written in vanilla JS so they could potentially be extracted to use in a different context than react.

## SVG Rendering

All vector drawings are delivered as SVGs (see *Pre-Processing*). SVGs are loaded into the the DOM via an `img` tag (`HTMLImageElement`) maintained by the `svgImage` component outside of the main tree. SVG content is provided as a data (base64) URL (see *Post-Processing* below).

As vector-based images, SVGs should re-drawn whenever they are zoomed (scaled) so that they are always rasterised at the native resolution of the display. Naively scaling an entire SVG could result in a very large raster for high zoom levels, however. Further, rasterising an SVG can take a non-trivial amount of time for large drawings, which could block the UX.

For these reasons, `svgImage` rasterises the SVG to a `canvas` tag maintained internally. The canvas responds immediately to user input through its `transform` attribute, showing an approximation of the new view, while the full rasterisation of that view is carried out on a background thread. When the rasterisation is ready, it is swapped into the canvas, and the canvas transform reset. This process is detailed further in *Transforms and Update Loops*.

### Rasterisation

Rasterisation to the canvas is performed by the browsers implementation. Is is invoked using the `createImageBitmap` API, which rasterises the SVG `HTMLImageElement` to an `ImageBitmap` on a separate thread. Once the rasterisation is complete (an undefined amount of time), the `ImageBitmap` is provided in a callback, and blitted to the canvas. This blit is invoked on the main thread, so in theory also takes an undefined amount of time. In practice, it completes instantly, likely because due to the GPU acceleration in modern browsers, it is itself an asynchronous call internally.

To support this, the canvas rendering context must be an `ImageBitmapRenderingContext`.

### Transforms & Animation Loops

There are three transforms involved in the display of the canvas: `View`, `Projection` and `dt`.

* `View` is the desired transform of the image (local to the container). Assuming that the image begins with the identity transform, updating `View` will move & scale it in the 2D viewer in order to show a specific part of the image to the user.
* `Projection` is the transform supplied to `createImageBitmap` and describes the transform of the image held in an associated `ImageBitmap` object.
* `dt` is the difference between `View` and `Projection`; this is what is applied to the canvas in the DOM so that what appears in the container is the original image with the desired `View`.

When a call to `createImageBitmap` completes & its contents are copied to the `canvas`, `Projection` and `dt` are updated to account for the transform of the new raster. If everything works as expected, the canvas content and transform are updated all within one frame, so the repositioning is invisible to the user. As `View` changes, `svgImage` continuously re-draws the canvas in an attempt to keep `dt` as small as possible.

This process is illustrated in the figure below.

![drawings viewer diagram](https://github.com/user-attachments/assets/f15e4a8d-1b5d-4201-9375-bf339297e5b0)

HTML transforms can be defined with rational numbers, whereas `createImageBitmap` can only be parameterised with integers. When zoomed in, it is common therefore for a unit in SVG space (and so, the quantisation of `Projection`) to be considerably larger than the device pixel unit. For this reason, `dt` is rarely ever actually identity.

As rasterisation time is undefined, multiple calls to `createImageBitmap` may be in progress at once and complete in an undefined order. Calls to `createImageBitmap` are associated with an incrementing token, so only the latest update is applied to the canvas, and any others are ignored.

Performing a rasterisation for every frame that `View` changes will be expensive, and most of those rasters will not be used, so updating of the canvas and transforms is managed by a re-entrant animation frame callback. Every time `View` changes, a timer is reset. Once the user stops updating `View` for a long enough period, a full rasterisation for the new `View` is performed.

A similar method manages rebuilding the canvas if the container is resized.


### Overdraw

To allow instant response to panning, the canvas is a percentage larger than the container window. Therefore, there is always some more of the image that can be translated into view, while the full rasterisation takes place in the background. The rasterisation is always performed over the entirety of the canvas, so this border is restored as soon as it completes.


### Post-Processing

The `svgImage` component makes some assumptions about the SVG, which are necessary to maintain desired behaviour. Some of these, such as there being a white background, are design driven. Others, such as requiring width and height tags, are due to the behaviour of the browser APIs. When an SVG asset is received, it's tree is updated by `svgImage` before being loaded into the DOM, to ensure that all the tags and attributes are in place.

This is achieved by receiving the SVG response from the backend as text and loading it into a div tag, that is not attached to the main document. The SVG is updated using the DOM API, after which the updated text (extracted via `innerHTML`), is encoded into a data URL and provided to the `svgImage` tag used for rendering.

# Snapping

To aid calibration, the `viewer2D` component supports snapping. Snapping functionality is provided by the `svgSnapHelper` class. Once instance of this class should exist for a given SVG. When the SVG is reloaded, a new instance should be created for the new SVG.

The svgSnapHelper allows the caller to find three types of point of interest, within a given radius from a search position:

1. Nodes - control points at the start or end of lines or curves
2. Edges - the closest point on the closest line or curve to the search point
3. Intersections - the closest point to the search point where two lines, curves or a mixture of the two, intersect (or self-intersect).

Searching takes place in the SVGs native coordinate system - defined by the `viewBox` attribute.

## svgSnapHelper

svgSnapHelper loads the SVG as source. That is, it does not use the same tag as the render and must be provided a URL to load the SVG source into the DOM. When the SVG is loaded, svgSnapHelper performs an initialisation routine during which it will parse the SVG and build a number of acceleration structures.

Parsing the SVG involves walking the tree of SVGGraphicsElement nodes in the DOM, and for each SVGGeometryElement, extracting it as a set of SVGPathSegments, transformed by the parent hierarchy into the viewBox of the SVG. These SVGPathSegments consist of lines or cubic Beziers, which are added to the PathCollector object.

Lines and Curves are the two basic primitives that the svgSnapHelper works with. Once all graphical elements have been extracted as Lines or Curves, svgSnapHelper builds an RTree on the combined set of primitives.

### RTree

The RTree structure allows the search to take place in real-time by quickly filtering primitives that cannot be candidates for points of interest. The RTree is constructed by RTreeBuilder. This class uses the STR (Sort Tile Recursive) method. The STR method is based on subdividing one axis at a time, an approach not dissimilar to a kd-tree, except each axis is divided into multiple bins in each iteration. Trees are constructed with effective spatialisation in 2D, without needing an explicit representation of 2D shapes or location [1,2].

![image](https://github.com/user-attachments/assets/eba9e5ad-8408-42d8-99a8-9807982b6686)

(Above) RTree constructed using STR. Even though the RTRee is a BVH structure, the construction methods results in highly efficient spatialisation. In the svgSnapHandler the primitives are themselves 2d bounds, not points, but the quality is identical. (c) Wikimedia Commons.

### Broadphase

To perform a snap, a TraversalContext is created with a search point and radius. The tree is traversed, depth first. The search point is tested against each a bounds formed by the Minkowski sum of the node and the search radius, which is a very quick operation. Once the traversal is complete, the context object is left with a set of Line and Curve primitives that hold potential points of interest.

### Narrowphase

In the next stage, each type of closet point is considered individually. 

#### Nodes

The search location is tested against each control point that sits on the Primitive (i.e. the starts and ends of a line or curve) and the one with the minimum Euclidean distance to the search point is returned.

#### Closest Edge

The closest point on each Line or Curve nearest to the search point is calculated, and the one with the minimum Euclidean distance is returned.

#### Intersections

For intersections, each tree node in the context object is tested against each other node, and if the bounds intersect, then an intersection test is performed between the two primitives. Additionally, self intersection tests are performed for any Curves in the context.

### Geometric Tests

To support the above queries we implement closest point and intersection tests for Lines and Curves. Both primitives can be represented in implicit form, that is, as a function of a 2D point where the result is zero on the Line or Curve, and parametric form, where the x & y coordinates are given as a function of the distance along the line.

For closest point tests, an equation is defined that describes the Euclidean distance from the query point to the primitive using the parametric form. For intersection tests, the x & y parametric equations are substituted into the linear equations. Finding the roots of these equations reveals the parameters (distances along the primitives) where the equations are as close to zero as possible (i.e. close to the query point, or intersecting).

For lines, which are simpler primitives, we can solve for the closest point or intersections analytically. The equations involving the Cubic Beziers are typically polynomials of high order (ninth-order, for the most complex test, which is the Curve-Curve intersection), which do not have analytical solutions. Therefore they are solved using a root finding algorithm based on [3,4,5].

## Coordinates

svgSnapHelper returns three possible points, the closest of the three types of point of interest. If multiple points are found within the search radius, the user snaps to them in order of priority (which is, Node > Intersection > Edge).

Coordinates are searched, and returned, relative to the `viewBox`, defined in the header of the SVG. When snapping, the users cursor position is transformed from the position in the container into the native coordinate system of the SVG by the inverse of the 'View' transform. Similarly, to draw the snapping icon in the viewer container, snapping results must have the inverse transform applied.

## Snapping integration with react & cursor
In `Viewer2D` there's a 2d layer (`ViewerLayer2D`) that sits on top of the SVG Renderer component to show widgets like the camera and pins. This is to separate this functionality from the whatever component is in charge of just rendering the image. It takes in consideration the pan and zoom. It's also being used to show the snapping cursor. 
![Snapping Integration React](https://github.com/user-attachments/assets/cd5d85c8-b4e3-4e44-82a5-e1b8a1362b22)

In case of the snapping, `ViewerLayer2D` subscribes the mouse events from the browser and if snapping is activated (the internal state snapping) it uses `SVGSnapHelper` to determined if some snapping has ocurred, sets the value (snapped or not) to `DrawingViewerService`. There's a hook for consuming that value called `useMousePosition`.
To represent what type of snapping had happened and in which position, `SnapCursor` changes the icon to the appropiate one and using `useMousePosition` gets positioned in the right place. 



[1] https://ieeexplore.ieee.org/document/582015

[2] https://ia800900.us.archive.org/27/items/nasa_techdoc_19970016975/19970016975.pdf

[3] https://www.sciencedirect.com/science/article/pii/S0377042703007271

[4] https://hal.science/inria-00518379/

[5] https://link.springer.com/article/10.1007/BF01201903
