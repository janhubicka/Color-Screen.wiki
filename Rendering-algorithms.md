
# Basic rendering pipeline for regular screens


<table align=center>
<tr>
 <Td align=center width="30%">Scan of original negative<BR>⇓</td>
 <td align=center width="30%">Infrared scan of original transparency<BR>⇓</td>
 <td align=center width="30%">RGB scan of original transparency<BR>⇓</td>
</tr>
<tr>
 <Td align=center width="30%">Linearization + invertion to positive<BR>⇘</td>
 <td align=center width="30%">Linearization<BR>⇓</td>
 <td align=center width="30%">Linearization and channel mixing<BR>⇙</td>
</tr>

<TR>
 <TD align=center colspan=3>Linear grayscale transparency<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Viewing screen registration<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>RGB image with viewing screen<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Data collection and bicubic interpolation<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Smooth RGB image<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Combining predicted and original data<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>RGB image image<BR>⇓</TD>
<TR>
 <TD align=center colspan=3>Simulating spectras of original colors<BR>⇓</TD>
</TR>
<TR>
 <TD align=center colspan=3>Digital color rendering<BR>⇓</TD>
<TR>

</table>