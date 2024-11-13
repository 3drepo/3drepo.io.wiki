Drawings are displayed using the viewer2D React component. 

## Supported Image Formats

The viewer component supports raster and vector images. Examples of raster images include JPGs and PNGs. Examples of vector images include SVGs and PDFs, as well as formats such as DWGs and DXFs. The viewer2D component in turn uses the drawingViewerImage or svgImage components, depending on whether the image to be displayed is a raster or vector image. It is expected that users will almost always be using vector drawings.

## Pre-processing

All vector drawings uploaded by the user are delivered to the frontend as SVGs. Currently DWGs and PDFs are supported. These are processed into SVGs once on upload, by bouncer or InkScape, and the SVG equivalent stored in the databse.

## Transforms

Panning and zooming of an image is supported through the HTML transform API. Within the viewer2D component, a transform is applied to the image tag inside the container, which offsets and scales the tag to emulate panning and zooming.

For the drawingViewerImage, this is applied directly to the img tag holding the raster. For the svgImage, this prompts an re-render (see SVG rendering).


## Interaction

Santiago to say how input is processed and turned into transforms.


## SVG Rendering

All vector drawings are delivered as SVGs (see Pre-Processing). SVGs are loaded into the window DOM via an img tag (HTMLImageElement) maintained by the svgImage component outside of the main tree. SVG content is provided as a data (base64) URL (see Post-Processing below).

As vector-based images, SVGs should re-draw when zoomed (scaled) so that they are always rasterised at the native resolution of their container. Naively scaling an entire SVG could result in a very large raster for high zoom levels, however. Further, rasterising an SVG can take a non-trivial amount of time for very large drawings, which could block the UX.

For these reasons, svgImage rasterises the SVG to a canvas maintained internally. This canvas responds immediately through the transform attribute, showing an approximation of the new view, while the full rasterisation of that view is carried out on a background thread. When the rasterisation is ready, it is swapped into the canvas, and the canvas transform reset. This process is detailed further in Transforms and Update Loops.

### Rasterisation

The rasterisation to the canvas is invoked using the createImageBitmap API, which rasterises the SVG HTMLImageElement to an ImageBitmap on a separate thread. Once the rasterisation is complete (an undefined amount of time), the ImageBitmap is provided in a callback, and blitted to the canvas. This blit is invoked on the main thread, so in theory also takes an undefined amount of time. In practice, it completes practically instantly, likely because due to the GPU acceleration in modern browsers, it is itself an asynchronous call internally.

To support this, the canvas rendering context must be an ImageBitmapRenderingContext.

### Transforms & Animation Loops

There are three transforms involved in the display of the canvas: `View`, `Projection` and `dt`.

* `View` is the desired transform of the image (inside the container). Assuming that the image begins with the identity transform, updating `View` will move & scale it in the 2D viewer in order to show a specific part of the image within the container.
* `Projection` is the transform supplied to `createImageBitmap` and describes the transform of the image currently held in an `ImageBitmap` object.
* `dt` is the difference between View and Projection - this is what is applied to the canvas in the DOM in order to make the viewer respond immediately to a change in View.

When `createImageBitmap` completes and its contents are copied to the `canvas`, `Projection` and `dt` are updated to account for the transform of the new raster. As `View` changes, `svgImage` continuously re-draws the canvas in an attempt to keep `dt` as small as possible.

The following steps complete such an update:

1. User sets a new `View` transform by calling `setTransform`.
2. The rasterisation animation loop submits a request to draw the image with the View transform onto the canvas (drawing only the part of the the image that fits onto the canvas)
3. At the same time, `dt` is updated to be the difference between View and the Projection of the existing canvas content. `dt` is applied to the canvas as a `transform` attribute.
4. When the raster is complete, the bitmap content is swapped and `Projection` updated with the ImageBitmaps projection, after which `dt` and the canvas transform are updated.

If everything works as expected, the canvas content and transform are updated all within one frame, so its repositioning is invisible to the user.


### Overdraw

To allow instant response to panning, the canvas internally is a percentage larger than the container window. Therefore there is always some more of the image that can be translated into view, while the rasterisation takes place in the background. The rasterisation is always performed over the entirety of the canvas, so this border is restored as soon as it completes.


### Post-Processing

The svgImage component makes some assumptions about the SVG, which are necessary to maintain desired behaviour. Some of these, such as there being a white background, are design driven. Others, such as requiring width and height tags, are due to the behaviour of the browser APIs. When an SVG asset is received it's tree is updated by svgImage before being loaded into the DOM, to ensure that all the tags and attributes are in place.

This is achieved by receiving the SVG response from the backend as text and loading it into a div tag, that is not attached to the main document. The SVG is updated using the DOM API, after which the updated text (extracted via innerHTML), is encoded into a data URL and provided to the svgImage tag used for rendering.


