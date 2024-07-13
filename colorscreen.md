# Command line utility colorscreen

`colorscreen` is a command line tool which can access most of Color-Screen functionality. `colorscreen --help` displays summary of supported commands.

## Examples

### Auto-detecting geometry

For scans of originals with their original viewing filter attached it is possible to use Color-Screen auto-detection to obtain screen registration.  This can be tested by downloading sample crop form [[
Available scans of color screen processes]]. To obtain a registraion use

    colorscreen autodetect sample-sm.tif sample-sm.par --gamma 1.0 --verbose --scanner-type horisontally-moving-lens

This will read the scan `colorscreen-sm.tif` and
 - guess color of individual patches of the color screen
 - guess color process used to take the photograph (Dufaycolor)
 - identify individual color patches in the scan
 - optimize lens correction and homography so the mapping between scan and screen is as linear as possible
 - produce mesh mapping scan coordinates to screen coordinates adding extra corrections that can not be represented by homography and lens correction (motor errors, vibrations, film deformations)
 - auto-optimize levels (brightness and dark point)
 - set color model to one fitting for the process (`dufaycolor_reseau_by_color_cinematography_spectra`)

The resulting file contains all those parameters with the following contents:

       screen_alignment_version: 1

This is a header to so parameter files can be identified

        screen_type: Dufay

This representes the screen geometry

        scanner_type: horisontally-moving-lens

Scanner type specifies how deforms the original. Nikonc Coolscan 9000ED has 
        screen_shift: 608.187567 460.373842
        coordinate_x: 3.029668 7.206553
        coordinate_y: -7.043332 3.129752

Affine transformation of scan coordinates to screen coordinates

        projection_distance: 1.000000
        tilt: -1.96563e-05 -1.28303e-05

Perspective transformation of the original

        final_rotation: 0.000000

This parameter specifies rotation of the final scan

        lens_warp_rectilinear: 1 0.999598 0.000344201 -0.00301265 0.00307031 0 0 0.99995 0.587097

Lens warp specification accoring to DNG standard

        mesh: yes

If correction mesh should be used. If so mesh data folows

