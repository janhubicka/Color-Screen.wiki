Epson scanners can are supported by Epson Scan, Silverfast and Vuescan.
In order to digitize infrared channel it is necessary to save to RAW files. These are not supported by Epson scan. Moreover Silverfast does not seem to allow to confiugre in-scanner exposure, which plays important role for additive color screen processes due to their natural darkness. 

We thus strongly recommend Vuescan.

First switch to the more option modes.  Then the following options should appear in the Input tab:

![obrazek](https://github.com/janhubicka/Color-Screen/assets/46065755/0e590937-f1b8-4c2e-baf2-737ee68576bc)

## Input tab
Configure them as follows
 - **Mode**: **Transparency** configures scanner to scan in the narrower area with focus slightly above the glass bed.  This is the only possible setting for digitizing including infrared channel. **Transparency 8x10** configures scanner to scan wider area (almost whole scanning bed) but has no support for infrared channel. In this setting the scanner is focused approximately to the glass bed and is good for scanning glass plate negatives with emulsion facing down.
 - **Media**: Either **slide film** for transparencies or **B/W Negative** for negatives. This affects the way Vuescan choses exposure time so it is not good idea to scan negatives as slides or vice versa. **Color negative** also adjusts the analog gain for orange mask of modern negatives which is not a good idea.
 - **Preview Resolution**: Probably best set to default. Setting it too low will make preview faster, but also reduce autoexposure quality.
 - **Skew**: Please keep it to 0. Rotating image breaks the geometry and makes it harder to fix it later.
 - **Auto Save**: I find it useful to set it to **Scan**.
 - **Lock exposure**: Keep it disabled unless you need to adjust exposure manually as discussed below.
 - **Analog Gain**: Set all gains to 1.

### Locking exposure
Lock exposure feature is on the end of the Input tab
![obrazek](https://github.com/janhubicka/Color-Screen/assets/46065755/74cc99dc-2ed4-4402-b5d7-ffb14da5644d)

## Crop
![obrazek](https://github.com/janhubicka/Color-Screen/assets/46065755/32ed6c41-e892-46ee-a592-e5f193afd1e0)
Important settings here are **Buffer** and **Border**. It is good idea to scan originals including the corners and tape, but it is important to calculate exposure only using the healthy part of image.  Border increase size of scanner area over one visible in crop box by given percentage. Buffer reduces the size of selected area used to analyze exposure.  I usually select the image area and set Border to be large enough to get the matting tape scanner. I also set small buffer to reduce errors.

## Infrared clean
![obrazek](https://github.com/janhubicka/Color-Screen/assets/46065755/804deffd-2908-4c69-872d-ccf4800f96d1)
