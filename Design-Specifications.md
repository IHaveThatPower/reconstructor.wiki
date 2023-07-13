This document lays out the broad strokes design and user flow intended for this plug-in. It will no doubt evolve as the project develops.

1. The user collects as much reference imagery of the subject as possible.
    * This isn't strictly necessary for the plug-in itself (which depends only on sufficient commonality between images).
    * These images must meet certain criteria. 
        * They should all share a majority of their intrinsic properties (i.e. come from the same camera) or, in the event multiple sets of images from different cameras are used, that there is a large enough body of images from each distinct set to methemtically resolve unknown intrinsic properties.
        * They should have _some_ EXIF data, ideally identifying the camera itself (and its sensor size thereby) as well as the focal length of the image. These properties _can_ be estimated, but the problem is vastly simplified if they are simply treated as known constants.
2. The user loads the images into Blender as Movie Clips, for use in the Movie Clip Editor in Tracking mode.
    * These _must_ be image sequences, not video files, as the actual image sequence images will accessed directly later in the process for camera generation.
        * If the Movie Clips were used directly, the camera to which the clip was assigned as a background would only work when the user scrubbed through the timeline, which is undesirable.
3. The user identifies common track points between the images.
    * This can be done manually, image-by-image, or use Blender's built-in motion tracking.
        * In many of the expected datasets, algorithmic motion tracking won't be sufficient, as the images vary too much in their frame-to-frame poses, so manual tracking will be required.
4. The user _may_ optionally attempt to obtain a camera solve based on their tracked markers.
    * As in the previous point, this is unlikely to be useful data if the focal length varies from image to image. At the time of this writing, Blender's motion tracker depends on invariant focal length for the duration of an image sequence.
    * This camera solve can potentially be used to refine camera intrinsic properties within Blender.
    * **Note:** Use of a solved motion track is _not_ a feature requirement for initial release.
5. In a 3D Viewport, the user navigates to the **Reconstructor** panel.
6. The user selects one of the listed Movie Clips to work with.
7. The user supplies known intrinsic properties (i.g. sensor size, focal length) if able.
    * If focal length exists in the EXIF data of the entire sequence, this field will be disabled.
    * If sensor size is not provided, computation may become unacceptably expensive. **TBD**
8. The user clicks "Reconstruct" for this Movie Clip...and waits.
9. Reconstructor will then iteratively estimate 3D projections for all of the supplied 2D tracking points, based on their relationships to one another, commonalities across image pairs, etc. 
    * The user will be given a progress bar to keep them apprised of the process, as best as can be estimated.
10. When Reconstructor has identified its best estimate for the reconstruction of the images in the sequence, it will create 3D cameras for *each* image in the sequence, with appropriate focal length and sensor size set, as well as the estimated pose position. 
    * All of these cameras will be parented to a single Empty, so that they can be repositioned and scaled *en masse*, preserving their pose relationship.
        * Of note, this will not adjust their focal lengths, and the scaling of their position may result in a perspective distortion in the 3D viewport that does not match the source image. **TBD**
11. The user then repeats the process for any other movie clips, until satisfied.