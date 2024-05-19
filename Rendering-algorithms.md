# Rendering pipeline for processes with regular screens

<table align=center>
<tr>
 <Td valign=bottom align=center width="30%">Scan of original negative<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571834-13012c54-eed7-4044-8a85-6b735aeb7343.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="10%"></td>
 <td valign=bottom align=center width="30%">Infrared scan of original transparency<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571595-921513dd-4497-417b-930c-67d6c3df2955.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="10%"></td>
 <td valign=bottom align=center width="30%">RGB scan of original transparency<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571187-c51c632c-2705-4f76-a47f-ecb7eb451cd7.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="10%"></td>
</tr>
<tr>
 <Td align=center width="30%"><A HREF="#Linearization">Linearization</A> and <A HREF="#Inverting-negative-to-positive">inverting negative to positive</A><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675074-abed2a47-65c4-43ce-bf9d-1fd5b749b9b0.svg" ALT="⇘" WIDTH="12%"></td>
 <td align=center width="30%"><A HREF="#Linearization">Linearization</A><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="10%"></td>
 <td align=center width="30%"><A HREF="#Linearization">Linearization</A> and <A HREF="#channel-mixing">channel mixing</A><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675073-ac66e5a6-f37b-4438-8fad-7fc876cd15dc.svg" ALT="⇙" WIDTH="12%"></td>
</tr>

<TR>
 <TD align=center colspan=3>Linear grayscale transparency<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194571595-921513dd-4497-417b-930c-67d6c3df2955.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3><A HREF="#viewing-screen-registration">Viewing screen registration</A><BR><IMG WIDTH="20%" SRC="https://user-images.githubusercontent.com/46065755/194575671-9b00f17e-02ce-4fc6-b249-3fd9f7b7a640.png"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>linear RGB image with viewing screen<BR>(see <A HREF="#viewing-screen-supereposition">viewing screen superposition</A>)<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194576567-97210db7-4f5b-4a22-b10b-3fa3e233b364.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Determining luminosity of each color patch (optional)<BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Blocky linear RGB image (similar to RAW from digital camera)<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194647247-320cdb69-59fa-476e-85e4-f9247f318def.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Demosaicing using bicubic interpolation (optional)<BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Smooth but unsharp linear RGB image<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194587043-ac839a81-8986-483e-97ff-8449fe76b1bc.png"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Combining predicted and original data (optional)<BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>linear RGB image<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194589003-13fbedb4-a62e-46de-bd84-680edfae986e.jpg"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
<TR>
 <TD align=center colspan=3>Simulation dyes of viewing screen and conversion to output color profile<BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
</TR>
<TR>
 <TD align=center colspan=3>Digital color rendering<BR><IMG WIDTH="60%" SRC="https://user-images.githubusercontent.com/46065755/194589003-13fbedb4-a62e-46de-bd84-680edfae986e.jpg"></TD>
<TR>

</table>

## Linearization
This step involves processing the input file to produce a linear image. In a linear image, the RGB or grayscale values are directly (mathematically) related to the light intensity. This correspondence ensures that scan values accurately reflect the densities of the original, allowing us to simulate the effect of light passing through an emulsion and viewing filter. Ideally, the input images should already be linear. Linear data are typically stored in RAW files, and some programs allow exporting this data to a 16-bit TIFF file, which is best suited for further processing.

The following parameters controls the linearization process and they are applied in the order as described here:
- `gamma`: gamma correction applied to the input data. Gamma 1 represents linear imput images. AdobeRGB uses gamma of 2.2, ProPhotoRGB gamma of 1.8 and sRGB has special gamma function similar but not quite same as gamma 2.2. This can be specified by magic value -1. 

  Meaningful values are greater than 0 or equal to -1. Common image profiles has gamma between 1 and 2.4.
- `backlight_correction` and `backlight_correction_black`: when originals are captured with a backlight that is not perfectly even or when the lens has a vignetation, it is recommended to also capture a backlight itself just before digitizing the originals. This needs to be done with exactly the same settings (except possibly for exposure time) as is used for actual digitization and then use `colorscreen analyze-backlight` command to produce backlight correction data. These basically apply additive and multiplicative corrections (filed leveling) to different areas of the scan. 

   `backlight_correction` can be either set to `yes` or `no`. If it is set `yes` the output of `analyze-backlight` needs to follows and specify `backlight_correction_dimensions`, `backlight_correction_channels` and `backlight_correction_lums`.

   When backlight correction is enabled `backlight_correction_black` can be used to fine-adjust black point in case it drifts between the captures. This is value added prior backlight correction and subtracted later. 

   Meaningful values are in range of -1 and 1 (usually very close to 0). For stitched scans it is possible to adjust this value for each tile individually using `tile_adjustments`
- `dark_point`: in the linearized data it is important for value 0 to represent actual black.  In some scans black is shifted. To compensate for this dark_point is subtracted from the input data after gamma correction. 

   Meaningful values are in range of 0 and 1 (usually very close to 0). For stitched scans it is possible to adjust this value for each tile individually using `tile_adjustments`
- `scan_exposure`: input data are multiplied by this value after `dark_point` is subtracted. This has de-facto same effect as `brightness` parameter described later, but it is applied early and is useful primarily to compensate different exposures in stitched panoramas.

   Meaninful values are greater than 0. For stitched scans it is possible to adjust this value for each tile individually using `tile_adjustments`

Overall formula is:

_linear_ = apply_backlight_correction ((apply_gamma (_input_, `gamma`) - `dark_point`) `scan_exposure`)

Where:
 - apply_gamma (_input_, `gamma`) = pow (_input_, `gamma`) if `gamma`>0 or it computes sRGB gamma function as specified in sRGB colorspace.
 - apply_backlight_correction (_intput_) = (_input_ - `backlight_correction_black` - _black_correction_) * _exposure_correction_ + `backlight_correction_black`. Here _black_correction_ and _exposure_correction_ are taken from the precomputed backlight correction table and depends on the position of the pixel processed.
### Future plans
The fact that most museums does not preserve raw data and master tiff files has been already digitally altered (converted to sRGB or sGray color space, sharpened and level adjusted) presents important problem. We may add more controls making linearization more precise, but once such transformations has been done reverting them includes a lot of guesswork.

Even common raw data are not perfectly linear, since CMOS and CCD sensors have response curve that is linear only in certain area. Some raw processing software offers more precise linearization that takes in to account the fact that response is non-linear in the saturation area. Since additive color processes can get contrasty, we should implement this logic, too. Further research is necessary and this will likely lead to a need to calibrate common sensors used in scanners and cameras.

## Inverting negative to positive
If the original image is a negative, then we first need to simulate process of contact-copying negative to a transparency. Basic invertion to negative may be done by setting `gray_range` in a way minimal value is greater than maximal.

### Future plans
Realistic simulation of what happens when negative is copied to a transparency in laboratory involves simulating sensitivity curve of the black and white emulsion used. At the moment this step is not implemented in a satisfactory way and we rely on other tools (such as vuescan) to do this job for us.  We yet need to understand how typical sensitivity curves were and what kind of user-interface we want to implement here. Ideally we should do this based on scans of existing negative-transparency pairs.



## Channel mixing
When only RGB scan of a color transparency is available, it is possible to estimate the original black and white transparency by mixing RGB channels to grayscale with a certain weights.

In theory it is possible to recover the infrared channel of the scan using the RGB data.  
During digitization light passes from the light source through the filters and the emulsion (which is assumed to be close to neutral density filter) and color filters used on the top of the scanner CCD. Knowing RGB values of the scanner's response to the red, green and blue filters of the color screen it is possible possible to produce 3 equations which makes it possible to compute from scanned RGB value the density of the emulsion. `mix_weights`.red, `mix_weights`.green and `mix_weights`.blue are solution to the equations. Value is further compensated by `mix_dark`, which should ideally be (0,0,0) but it is practical to offset it in some situation (such as when the value is computed using the actual infrared channel). 

The simulated infrared channel is computed as: 

_ir_=(_r_-`mix_dark`.red)`mix_weights`.red+(_g_-`mix_dark`.green)`mix_weights`.green+(_b_-`mix_dark`.blue)`mix_weights`.blue. 

Here _r_, _g_ and _b_ are linearized RGB values of the pixel inspected. 

Meaningful of `mix_dark` are values are in range (-1,1). `mix_red`, `mix_green` and `mix_blue` can be both positive and negative.

## Viewing screen registration
<P ALIGN="center">
<IMG SRC="https://user-images.githubusercontent.com/46065755/194653305-a7e2ae76-4177-4325-bdb6-067716b113c1.svg" width="30%"><BR>
Screen-coordinates of Paget or Finlay screen.
</P>

In this step the screen-coordinates is mapped to the scan-coordinates.  This is done by several parameters:
- Affine transformation
   - `screen_shift x y` specifies that screen-coordinate (0,0) is (x,y) scan-coordinate.
   - `coordinate_x xx xy` is the x coordinate vector of the basis of linear transformation. Screen-coordinate (1,0) maps to (x+xx,y+xy) scan-coordinate.
   - `coordinate_y yx yy` is the y coordinate vector of the basis of linear transformation. Screen-coordinate (0,1) maps to the coordinate (x+yx,y+yy) scan-coordinate.
- Perspective correction
   - `tilt_x txx txy` specifies tilt of the scanned image in the horizontal scan-axis. The rotation is in degrees if the image was scanned screen-distance 1 of the surface of image (thus not very meaningul)
   - `tilt_y tyx tyy` specifies tild of the scanned image in the vertical scan-axis. For scanners with fixed lens this should always be same as `tilt_x`. However for scanners with moving lens only one of `tilt_x` and `tilt_y` should be non-zero and it should correspond to the axis in which the sensor is fixed.
- Lens distortion correction
   - `k1 p` specifies the lens correction parameter for the Brown-Conrady lens distortion model. Other parameters are not implemented (yet?) since it seems that quality macro lenses suitable for digitization of additive color screen processes typically have relatively mild (but sometimes still important) geometric distortions.

### Future plans
Parameters are specified by hand using the GUI application. This gets laborious since they needs to be specified very precisely. For this reasons we plan to implement image analysis which will detect the dot pattern in the scanned image and help to (partly) automate this process.

Legacy scanners with moving sensor suffers from additional errors caused by inprecisions of the stepping motors. This is visible in final rendering and thus we need to implement compensation for this problem. Main question is how to set an user-interface which makes it possible to specify such corrections. We hope that after implementing image analysis we will be able to make this more automatic, too.

## Viewing screen superposition

Once mapping of viewing screen and scan coordinates is made, it is possible to simulate the superposition of viewing screen and transparency.
This means that for every pixel of the input image the color of viewing screen is determined in RGB values that represents intensities of each color dye and these RGB values are multiplied by the luminosity of the pixel.

Since scans nor viewing screens are perfectly sharp, parameter `screen_blur_radius` determine how much the simulated ideal screen should be blurred for this process.

### Future plans
For later algorithms it is very desirable to make screen blurring to match the blur caused by the combination of photographic emulsion and scanner, so it precisely match the blur of original viewing screen. Instead of simple `screen_blur_radius` we may implement bluring based on fourier transformation that takes an MTF curve of the system as parameter.

## Determining luminosity of each color patch

### Precise data collection
This step is done by considering every pixel of the given color patch and computing weighted average where weights are given by screen blurring. Only pixels where given channel exceeds `collection_threshold` parameter are considered to be part of the patch.

### Fast data collection
Center of every color patch is identified and the luminosity is given using the bicubic interpolation. This is useful especially for very low resolution scans where there are too few pixels corresponding to a given patch.