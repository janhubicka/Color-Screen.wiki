# Color models
Result of some rendering modes (such as interpolated) is an RGB image in the color space of the color process used to take the photogrpah. In order to display it correctly, it is necessary to convert it to modern color space (such as sRGB, ProphotoRGB or XYZ). Color models define how colors are converted. We intensively seek for any published data on colors and spectra measurements of original or aged dyes used by individual color processes supported.

Color models are either bases on XYZ (or xy or xyY) values of the primaries or they use spectra measurement. If spectra is available, then it is possible to accurately simulate different types of backlight. Early color photographs were usually viewed with daylight or projected using Tungsten light.

Color models specify different intensities of red, green and blue filters. For additive color screen process to work well, the color screen needed to be reasonably close to neutral gray. Because the published data does not always match the proportions of color patches in the filter, it is possible to correct the white balance using `dye_balance` parameter. It can be one of:
 - `none`: No color balancing is performed.  This is useful especially when displaying aged dyes where color cast is expected.
 - `brigness`: Only adjust overall brigness to compensate for light captured by the screen.
 - `bradford`: Use Bradford adapatation which is a model simulating human's eye capacity to adapt to different colors of light.  This assumes that the color screen white balance is realistic and observer is seeing it in a projection or diascope.
 - `neutral`: Adjust intensity of individual filters to obtain neutral color. This assumes that there is mismatch between patch sizes and intensities of dyes, which is a common case.
 - `whitepoint`: Scale XYZ values to correct whitepoint. This is imprecise equivalent of Bradford correction.


For Dufaycolor there is also mode which attempts to restore original colors of the screen based on simulated reaction of the film using given set of dyes in the color screen filter.
Spectra can be exported using `colorscreen` utility. For example 

        colorscreen lab save-dyes wratten-red.dat wratten-blue.dat wratten-green.dat wratten_25_58_47_kodak_1945

will save wratten filters into `wratten-red.dat`, `wratten-blue.dat`, and `wratten-green.dat` files.
### none
Perform no color transformations.  Useful for debugging

### red, green, blue
Shown red, green or blue separation

### Wall max separation
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/c499902c-3381-4e29-b238-94bad7a54e75" WIDTH="50%"></P>
Use colors that are best separating human vision according to book: Wall EJ. Practical color photography. American Photographic Publishing Company; 1922.

"We may, therefore, say that there are three fundamental or primary colors in the spectrum, by the admixture of which we
 can form all intermediate colors and white. The positions of these fundamental colors are shown by the
heavy vertical lines R. G. B,, in Fig. 3, and the curves show how the intermediate colors are formed. It will
be seen from the diagram that the fundamental red is at about 6700, and this excites but the one sensation;
but the green at 5180 not only excites the green-sensitive nerve fibril but also the red and the while the blue
blue,at 4600 excites the green and red also, though but slightly."

This is interpreted as xy values

 - red: 0.7319933,0.2680067 (670nm)
 - green: 0.059325533,0.829425776 (518nm)
 - blue: 0.143960396, 0.02970297 (460nm)

### paget
RGB values which looked good for early set of scans of paget plates available.  This setting will be replaced by better one once paged color dyes are understood

This is interpreted as xy values

 - red: 0.674, 0.325
 - green:  0.059325533,0.829425776
 - blue: 0.143960396, 0.02970297

### Miethe_Goerz_reconstructed_by_Wagner
Colors used in Goertz projector (designed by Miethe) as reconstructed in Wagner, J. (2006) Die additive Dreifarbenfotografie nach Adolf Miethe. Master thesis. Technische Universität München.

This is interpreted as xy values

 - red: 0.674, 0.325
 - green:  0.182, 0.747
 - blue: 0.151, 0.041

### Miethe_Goerz_mesured_by_Wagner
Colors of aged filters used in Goertz projector (designed by Miethe) as measured in Wagner, J. (2006) Die additive Dreifarbenfotografie nach Adolf Miethe. Master thesis. Technische Universität München.

This is interpreted as xy values

 - red: 0.620, 0.315
 - green:  0.620, 0.315
 - blue: 0.182, 0.135

### Wratten_25_58_47_xyz
Those are colors of Wratten filters 25, 58 and 47 which were used as standard filters for three-color photography.  Based on MacAdam, D. L. Colorimetric specifications of Wratten light filters. Journal of the Optical Society of America 35, 10 (1945), 670–675.

These are XYZ values

 - red: 0.3038, 0.1425, 0.0001
 - green: 0.0891, 0.2451, 0.0219
 - blue: 0.0862, 0.0240, 0.4730

### Wratten_25_58_47_spectra
Colors based on spectrum of Wratten filters as published by Kodak "Wratten light color filters, 1945 edition.". Those are tables XYZ values above are based on. Advantage of having full spectrum is that colors can be viewed with different backlights.

<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/d5f1e327-2aa3-40c1-92ab-2b756514313d" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/cf3918ec-f13a-4ded-9536-1085556c4c18" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/22ff2e1e-b323-440a-9aa1-34228e452df7" WIDTH="30%">
<BR>
Digitized data based on published table
</P>

### dufaycolor_reseau_by_dufaycolor_manual
Spectra based on charts in the Dufaycolor manual. Those are clearly not realistic, but represents the intended sensitivity of the film.

<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/fd192018-8436-47ad-992f-e72674d3efe1" WIDTH="50%">
<BR>
Published chart
<BR>
<IMG SRC="https://github.com/user-attachments/assets/5797d709-1cc6-43e6-9c55-4d4b96279017" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/a4bb44cc-bbbb-4b62-97ed-34480b53ae5b" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/f99020e9-378b-408b-906d-716fb4df8626" WIDTH="30%">
<BR>Digitized data
</P>

### dufaycolor_reseau_by_color_cinematography_xyY
xyY specification of Dufaycolor reseau filter in Cornwell-Clyne, Adrian (1951) Colour Cinematography. Third. Champman & Hall. Available at:https://archive.org/details/dli.ministry.11295.

Table is (in xyY):
 - red: 0.633, 0.365, 0.177, Dominating wavelength 601.7
 - green: 0.233, 0.647, 0.43, Dominating wavelength 549.6
 - blue: 0.140, 0.089, 0.037, Dominating wavelength 466.0

We believe the table is faulty since the dominating values does not correspond to the xyY values specified. Also it makes the overall reseau filter to look green.

### dufaycolor_reseau_by_color_cinematography_xyY
Our attempt to correct the table (in xyY):
 - red: 0.633, 0.365, 0.177
 - green: 0.233, 0.647, 0.43
 - blue: 0.164, 0.089, 0.087

### dufaycolor_reseau_by_color_cinematography_wavelength
Colors based on dominating wavelength data in the table discussed above

### dufaycolor_reseau_by_color_cinematography_spectra

<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/d44fe0be-3e0a-4a78-bc86-b94c304b8cfb" WIDTH="60%">
<BR>
Published chart
<BR>
<IMG SRC="https://github.com/user-attachments/assets/929e1a88-a546-4cf8-baa6-639989905d37" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/08570f41-7b48-41f0-8da3-e7f90d31a8e1" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/12d5556b-f216-4239-8dac-e4877bede7e2" WIDTH="30%">
<BR>
Digitized data
</P>
Spectrum published in Cornwell-Clyne, Adrian (1951) Colour Cinematography. Third. Champman & Hall. Available at:https://archive.org/details/dli.ministry.11295.

### dufaycolor_reseau_by_color_cinematography_spectra_correction
"Camera profile" based on the previous spectral measurement and estimate of the spectral resonse of Dufaycolor emulsion. This compensates for some weak points of the process (such as desatured yellows) and can make correction of color cast based by different spectra of the light when photograph was taken.

### dufaycolor_reseau_by_harrison_horner_spectra
<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/bf061229-5662-48e5-8995-32e57fef8ae6" WIDTH="60%">
<BR>
Published chart (better scan would be greatly appreciated)
<BR>
<IMG SRC="https://github.com/user-attachments/assets/1ef80bcc-ed4b-4e6c-ac40-8a9554c384a9" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/da0ab6f5-55e3-40ad-8f47-405c8e022ece" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/d37d27f0-5bc7-4220-9555-c9fe3377b24e" WIDTH="30%">
<BR>
Digitized data
</P>

Spectrum published in Harrison, Horner: Principles of Dufaycolor printing, The photographic journal, 1939
### dufaycolor_reseau_by_harrison_horner_spectra_correction
"Camera profile" based on spectrum above.
### dufaycolor_reseau_by_collins_giles_spectra
<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/39bcbd28-2c25-48d8-943b-fb6c3f903246" WIDTH="60%">
<BR>
Published chart (better scan would be greatly appreciated)
<BR>
<IMG SRC="https://github.com/user-attachments/assets/759c74e0-854f-4426-9113-3a367d2d15b8" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/ac9431d7-a83f-4e77-bb74-50f916b94cd1" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/eb41032a-6027-4408-8c85-85f8757e9eff" WIDTH="30%">
<BR>
Digitized data
</P>
Spectrum published in Collin, Giles: Color photography, Journal of society of dyers and colorist, 1952
### dufaycolor_reseau_by_collins_giles_spectra_correction
"Camera profile" based on spectrum above.

### dufaycolor_photography_its_materials_and_processes
<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/da6f2b27-3164-4367-90a1-69fbf9a1f2a3" WIDTH="40%">
<BR>
Published chart (better scan would be greatly appreciated)
<BR>
<IMG SRC="https://github.com/user-attachments/assets/4a6b01a5-a2b9-4fc8-bc0c-414576c2e4e8" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/f3f837e4-fbd4-4548-9820-11bcfca58139" WIDTH="30%">
<IMG SRC="https://github.com/user-attachments/assets/71bd8893-1e16-4690-99c0-e487ab3a6cad" WIDTH="30%">
<BR>
Digitized data
</P>
Spectrum published in C. B. Neblette:  texts Photography, its materials and processes 1952

## dufaycolor_NSMM_Bradford_11948
## dufaycolor_NSMM_Bradford_11951
## dufaycolor_NSMM_Bradford_11960
## dufaycolor_NSMM_Bradford_11967
## spicer_dufay_NSMM_Bradford_12075
## cinecolor_koshofer

<P ALIGN="center">
<IMG SRC="https://github.com/user-attachments/assets/b4259a1e-29fc-4ea0-9c45-9ba4a4be5d59"><BR>
<IMG SRC="https://github.com/user-attachments/assets/10f5a929-5cba-444e-aec5-9809ff20f0e8"><BR>
<IMG SRC="https://github.com/user-attachments/assets/c3b63718-320b-4cc9-83f8-ce9741413f5a"><BR>
</P>

Measurements of spectra aged Dufaycolor, Spicer-Dufay and Cinecolor dyes by Giorgio Trumpy, funded by [ERC Advanced Grant FilmColors](https://www.film.uzh.ch/en/research/projects/verbund/ERC-Advanced-Grant-FilmColors.html) . See https://filmcolors.org/timeline-entry/1257/

## autochrome_Casella_Tsukada
Colors based on measurements in Casella L, Tsukada M. Effects of low-oxygen environments in the light fading of six dyes present in the autochrome color screen. Journal of the American Institute for Conservation. 2012 Sep 1;51(2):159-74.
