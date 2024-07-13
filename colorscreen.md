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

### What is in the parameter file?

The resulting file contains all those parameters with the following contents:

       screen_alignment_version: 1

This is a header to so parameter files can be identified

        screen_type: Dufay

This representes the screen geometry

        scanner_type: horisontally-moving-lens

Scanner type specifies how deforms the original. Nikonc Coolscan 9000ED moves the original over stable scanning head which scans a single line at a time.  By specifying that lens move horisontally allows ColorScreen to correct geometry more effectively.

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

If correction mesh should be used. If so mesh data follows ending by `mesh_end`

        scr_detect_red: 1.000000 0.042893 0.051521
        scr_detect_green: 0.101079 1.000000 0.421604
        scr_detect_blue: 0.065220 0.265838 1.000000
        scr_detect_black: 0.000371 -0.002315 -0.002810

Detect dark point of the scan (linear RGB value) and scanner's response to red, green and blue dyes in the screen.

        scr_detect_min_luminosity: 0.000000
        scr_detect_min_ratio: 1.000000
        scr_detect_sharpen_radius: 2.000000
        scr_detect_sharpen_amount: 3.000000

Parameters used to detect screen.

        gamma: 1.000000
        film_gamma: 1.000000
        target_film_gamma: 1.000000
        white_balance: 1.000000 1.000000 1.000000
        sharpen_radius: 0.000000 
        sharpen_amount: 0.000000
        presaturation: 1.000000
        saturation: 1.000000
        brightness: 1.119231
        dufay_red_strip_width: 0.000000
        dufay_green_strip_width: 0.000000
        collection_threshold: 0.200000
        screen_blur_radius: 0.500000
        collection_threshold: 0.200000
        color_model: dufaycolor_reseau_by_color_cinematography_spectra
        backlight_temperature: 5000.000000
        temperature: 5000.000000
        dye_balance: bradford
        scan_exposure: 1.000000
        dark_point: 0.012809
        backlight_correction_black: 0.000000
        invert: no
        precise: yes
        mix_weights: 0.300000 0.100000 1.000000
        mix_dark: 0.000000 0.000000 0.000000
        profiled_dark: 0.000000 0.000000 0.000000
        profiled_red: 1.000000 0.000000 0.000000
        profiled_green: 0.000000 1.000000 0.000000
        profiled_blue: 0.000000 0.000000 1.000000
        scanner_red: 0.000000 0.000000 0.000000
        scanner_green: 0.000000 0.000000 0.000000
        scanner_blue: 0.000000 0.000000 0.000000
        solver_optimize_lens: yes
        solver_optimize_tilt: yes


