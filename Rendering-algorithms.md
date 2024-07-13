# Rendering algorithms
 - [[Rendering algorithms: Linearization]]:
   Gamma, backlight correction, scanner exposure and dark point compensation
 - [[Rendering algorithms: Determining luminosity of each color patch]]
 - [[Rendering algorithms: Viewing screen alignment]]
 - [[Rendering algorithms: Viewing screen superposition]]
 - [[Rendering Modes]]:
   Different algorithms used to render the image
 - [[Color models]]:
   Different models of colors of dyes of the original process
   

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
 <TD align=center colspan=3><A HREF="https://github.com/janhubicka/Color-Screen/wiki/Rendering-algorithms:-Viewing-screen-alignmnet">Viewing screen alignment</A><BR><IMG WIDTH="20%" SRC="https://user-images.githubusercontent.com/46065755/194575671-9b00f17e-02ce-4fc6-b249-3fd9f7b7a640.png"><BR><IMG src="https://user-images.githubusercontent.com/46065755/194675070-b3fddb16-9b34-4092-a7cc-083fcd03ef9a.svg" ALT="⇓" WIDTH="4%"></TD>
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

