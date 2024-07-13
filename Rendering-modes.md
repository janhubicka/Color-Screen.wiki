# Rendering modes
The image can be rendered in multiple ways. For producing final image, the best results are achieved by `interpolated` or `predictive` for processes with regular color screen. The first produces smoother image while the second is better for enlargements by preserving more detail.
For processes with stochastic screen `screen detection with relaxation` is most useful.

Sometimes it is useful to render image in colors as seen in the scan. Then either `original` or `interpolated original` is good choice.

When working with gui, `original`, `interpolated` (for regular screen processes) and `screen detection nearest` (for stochastic screen processes) are most useful.

## original
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/0fb8cb07-359e-4712-9ac6-85bfc73f688d" WIDTH="50%"></P>

This mode passes data from the original scan to the output. It may correct geometrical errors and it can also turn original scan into HD data with scanner profile which can then be viewed in general image manipulation programs with HDR support. The output is either monochrome or color.  For color scans the monochrome output is eitehr the infrared channel (if available and enabled) or simulated infrared channel based on channel mixing.  Sharpenning is applied to monochrome data only.

`scanner_red`, `scanner_green`, `scanner_blur` parameters can be used to specify matrix profile representing scanner reaction to a given process.


## interpolated original (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/cdaf7338-eebb-427a-ba50-10b0185445d0" width="50%" ALT="Example of rendered image"></P>

This mode renders image in original color but performs demosaicing based on the knowledge of the color screen. This is useful when it is desired to reproduce the photograph as it appears physically but the output device is not capable of reproducing faithfully the color pattern.

Scanner profile can be applied.

## profiled original
## interpolated profiled original  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/8ee407f5-3b1c-4995-b8a0-5496a4267798" width="50%">
<IMG SRC="https://github.com/user-attachments/assets/9800c510-746c-4f18-ab6e-abd1e535014a" width="50%"></P>


This output mode works same way as `original` and `interpolated original` however it makes use of the matrix profile specified by `profiled_red`, `profiled_green` and `profiled_blue` which can be used to translate scanner's RGB data to estimated separations of the original process. Solver is available to determine this profile based on known spots of the scan.

## interpolated diff  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/83db2d90-f284-4f5b-8f97-33367c72a748" WIDTH="50%"></P>

Compares output of `interpolated profiled original` with the `interpolated` rendering.  One makes use of the color profile while other takes into account the spartial information about the color screen.  for quality scans, if the color screen is faded uniformly and if profiling is done correctly, the outputs should match.

## preview grid  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/ac9e6433-5375-41d7-9a5c-0f9d22615b76" WIDTH="50%"></P>
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/e7287353-0537-4926-a275-dad39fcda6ea" WIDTH="50%"></P>
Shows a grid representing placement of the screen. Useful for manual fine-tuning of the screen alignment.

## realistic  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/98b78ed5-3786-455b-bbed-f85b8ae221e8" WIDTH="50%"></P>

Simulate digital screen on the top of the scan. This is faithful to the actual physical object, however not very practical in its
digital form. Because scans are not sharp, realistic renderings are always somewhat desaturated and the regular pattern of the screen tends to interfere with digital processing

## interpolated  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/250c776a-6bef-48a9-907c-042fe6c6eb85" WIDTH="50%"></P>

Use demosaicing algoirthm to eliminate the color noise.

## interpolated predictive  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/0be9468a-0233-4d24-872c-02c272e26533" WIDTH="50%"></P>
Demosaic the image but try to preserve details smaller than one patch.

## combined  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/ca95f827-80f8-4074-845d-1f79d831b5e9" WIDTH="50%"></P>
Demosaic the image to obtain color channel and then combine it with the black and white channel keeping the regular grid.  This mode is not particularly useful and may be removed in future releases

## fast  (requires registered regular screen)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/1b0036af-54e1-4f69-882c-aebfb2599119" WIDTH="50%"></P>
Render one pixel per color screen cycle.  This is useful for fast previews, but it is blocky and not very acurate.

## extra
Optional off-tree rendering algorithm

## adjusted color (requires color scan)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/2b20893e-4404-466a-aa41-ae925d5ba6b9" WIDTH="50%"></P>
For automatic screen discovery typical scanner response to red, green and blue patch is determined.  This mode turns those color to sRGB red, green and blue making it easy to see if the colors are set correctly

## normalized color (requires color scan)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/55ebe019-6063-4e85-97fd-bed41230f0d8" WIDTH="50%"></P>
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/b8b7f46f-4ea0-40e7-a5b3-d78dfa83146c" WIDTH="50%"></P>

Normalize all colors to the same desnity. If scan is correctly analysed, this should make the photograph disappear and keep only the color screen

## screen color (requires color scan)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/9ceea3cc-c308-4b8a-afe2-7f931d3bd1b7" WIDTH="50%"></P>
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/d137e1ef-fd95-4c6f-8075-95eed164efe4" WIDTH="50%"></P>

Shows result of analysis which is trying to classify every pixel to one of 4 categories (red, green, blue and unknown)

## realistic with screen detection (requires color scan)
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/6f4ff8c2-6d66-4042-9183-75c73bf478b8" WIDTH="50%"></P>
Equivalent of the realistic rendering described above but making use of the pixel color analysis.

## screen detection nearest
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/23d59ec8-9c71-4533-b5bf-0f6ce59729dd" WIDTH="50%"></P>
Use pixel color analysis and very rough demosaic (which always use the density of the closest patch of given color).

## screen detection nearest scaled
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/5e6d4802-3f45-487d-8a79-58d7162dc663" WIDTH="50%"></P>
Same as above but scale by relative patch sizes

## screen detection with relaxation
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/581cba92-9021-4de3-ba97-00dea424cff5" WIDTH="50%"></P>

Try to perform demosaicing which works without knowledge of the screen (and can be applied to Autochrome, for example).