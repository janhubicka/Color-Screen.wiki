
# Basic rendering pipeline for regular screens

<table align=center>
<tr>
 <Td valign=bottom align=center width="30%">Scan of original negative<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571834-13012c54-eed7-4044-8a85-6b735aeb7343.jpg"><BR>⇓</td>
 <td valign=bottom align=center width="30%">Scan of original transparency in infrared spectra<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571595-921513dd-4497-417b-930c-67d6c3df2955.jpg"><BR>⇓</td>
 <td valign=bottom align=center width="30%">RGB scan of original transparency<BR>
    <IMG SRC="https://user-images.githubusercontent.com/46065755/194571187-c51c632c-2705-4f76-a47f-ecb7eb451cd7.jpg"><BR>⇓</td>
</tr>
<tr>
 <Td align=center width="30%"><A HREF="#Linearization">Linearization</A> and <A HREF="#Inverting-negative-to-positive">inverting negative to positive</A><BR>⇘</td>
 <td align=center width="30%"><A HREF="#Linearization">Linearization</A><BR>⇓</td>
 <td align=center width="30%"><A HREF="#Linearization">Linearization</A> and <A HREF="#channel-mixing">channel mixing</A><BR>⇙</td>
</tr>

<TR>
 <TD align=center colspan=3>Linear grayscale transparency<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194571595-921513dd-4497-417b-930c-67d6c3df2955.jpg"><BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Viewing screen registration<BR><IMG WIDTH="20%" SRC="https://user-images.githubusercontent.com/46065755/194575671-9b00f17e-02ce-4fc6-b249-3fd9f7b7a640.png"><BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>RGB image with viewing screen<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194576567-97210db7-4f5b-4a22-b10b-3fa3e233b364.jpg"><BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Determining luminosity of each color patch<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Blocky RGB image (similar to RAW from digital camera)<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194647247-320cdb69-59fa-476e-85e4-f9247f318def.jpg"><BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Demosaicing using bicubic interpolation<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Smooth low-resolution RGB image<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194587043-ac839a81-8986-483e-97ff-8449fe76b1bc.png"><BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Combining predicted and original data<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>RGB image image<BR><IMG WIDTH="30%" SRC="https://user-images.githubusercontent.com/46065755/194589003-13fbedb4-a62e-46de-bd84-680edfae986e.jpg"><BR>⇓</TD>
<TR>
 <TD align=center colspan=3>Simulating spectras of original colors<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Digital color rendering<BR><IMG WIDTH="60%" SRC="https://user-images.githubusercontent.com/46065755/194589003-13fbedb4-a62e-46de-bd84-680edfae986e.jpg"></TD>
<TR>

</table>

## Linearization
This step takes the input file and produces linear image. In linear image the RGB or grayscale values are directly (mathematically) connected to the light intensity. Making scan values to correspond precisely to the densities of the original allows us to simulate the effect of light passing through emulsion and viewing filter.
Ideally the input images should be already linear. Linear data are typically stored in RAW files and some programs makes possible to export it to 16bit TIFF file that is best suitable input for future processing.

However if linear data are not available, gamma correction can be applied. This is controlled by `gamma` in rendering parameters since most
commonly digital images are stored with gamma 2.2. Additionally `gray_range` parameter can be used to compress or extend specified range of input values. This makes it possible to compensate for some "damage" common scanning or RAW image processing programs do while attempting to improve the scan.

## Inverting negative to positive
If the original image is a negative, then we first need to simulate process of contact-copying negative to a transparency. This involves simulating sensitivity curve of the black and white emulsion used. At the moment this step is not implemented in a satisfactory way and we rely on other tools (such as vuescan) to do this job for us.  We yet need to understand how typical sensitivy curves were and what kind of user-interface we want to implement here.
Ideally we should do this based on scans of existing negative-transparency pairs.

Basic invertion to negative may be done by setting `gray_range` in a way minimal value is greater than maximal.

## Channel mixing
When only RGB scan of a color transparency is available, it is possible to estimate the original black and white transparency by mixing RGB channels to grayscale with a certain weights.  These weights are given by `mix_weights` and needs to be deterined for each color screen and each scanner separately. This is not as precise as having a scan of original negative or infrared scan of the transparency but still can yield good results especially if the original is very faded. Many originals was projected and original dyes may be almost transparent in blue color.