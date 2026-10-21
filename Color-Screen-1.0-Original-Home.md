# Color-Screen 1.0 — original wiki Home page

Historical content preserved when the 2.0 user manual became the wiki landing page.

---

# Color-Screen

Color-Screen is a collection of tools for working with digitized versions of additive screen processes of early color photography.

<p align="center">
<img src="https://user-images.githubusercontent.com/46065755/193907093-71e3fb54-d496-44f1-84c5-1ac128dfe212.jpg" ALT="Example"><BR>
Flowers, Paget lantern slide 8x8cm, ca 1921 (left) and digital color reconstruction (right)
</p>

## What is an additive color screen process?
<P ALIGN="center"><IMG SRC="https://github.com/user-attachments/assets/09499e55-93da-41c1-9bd2-53f3d040ac3c"></P>

**Additive color screen processes** used panchromatic negatives exposed through a **color screen** filter similar to the Bayer filter color pattern of today's CCD and CMOS camera sensors. The negative was then copied to (black and white) transparency which yielded a color picture when viewed through the viewing screen filter. While any given point in the image would appear as only one of three colors, the dithering of these colors would (with varying levels of success depending on the specific process) seem to mix to the eye giving a smooth appearance of a full color palette. These were some of the earliest ways photographers and cinemaphotographers created color imagery, and so many of the earliest (and in some cases only) color images of a given person, place, or event were captured using additive color screen processes. 
The technical nature of these processes present unique challenges to capture, preservation, restoration and presentation.
Note that while some of these processes were used in both still photography and cinema the focus of this toolset is still images 

## What we aim for?
Our tool offers (by now quite powerful) set of features for digitally restoring and enhancing early color photographs:
 - **Accurate Color Rendering of negatives taken using color screen processes**: Transform digital versions of negatives captured with additive color screen filters (which looks monochromatic and encode colors spartially) into vibrant color photographs with high degree of accuracy. By understanding individual color processes and original dyes used to produce the color filters, we can restore photographs into colors as they looked new.
 - **Accurate color Restoration of transparencies**: Most transparencies made using additive color processes faded or misregistered. These layered structures, containing a black and white slide and a color filter, can be digitally restored to original colors based on high-resolution digital capture ideally made including the infrared channel.
 - **Enhanced Display and Printing**: Ensure your early color photographs are ready for digital screens and physical prints. Traditional scans of these photographs often suffer from accentuated color screen patterns and color shifts. We use specialized demosaicing algorithms that recognize the specific color screen used. This allows us to create smoother digital files that preserve the image's fine details without introducing unwanted artifacts.
 - **Stitching of scans made in multiple tiles**: By understanding the geometry of color screen used to take the image, we can stitch individual tiles of scan with greater precision then it is achievable by general purpose panorama stitching tools. This precision is, in fact, necessary since the fine pattern almost never stitch without specialised care.
 - **Quality checking**: Digitizing early color photographs needs a special care. As a side-effect, the color screen filters can serve as very useful calibration targets which is present in every capture. Our tools can check if the color screen is rendered in a sufficient detail to resolve individual color patches, if there are geometric distortions or vibrations, if the highlights and shadows are preserved and also verify uniformity of the sharpness across of the digital capture the whole image. 
 - **Evaluating aging of additive color photographs**: We can measure geometrical changes in the original (film base shrinking) and estimate degree of color fading. Some of the processes, especially Dufaycolor, can suddenly decompose in a matter of months, see [E. Siegel: Filmbase Deterioration in Dufaycolor Film](https://resources.culturalheritage.org/pmgtopics/2003-volume-ten/10_14_Siegel.pdf).  We hope to eventually understand this and be able to check if a given original is in a good physical condition. 
 - **Automatically identifying additive color photographs in large digitized collections**
 - **Understanding the processes**: We developed a digital laboratory which can simulate additive color processes and can be used, for example, to verify validity of published specifications of color dyes, spectral responses of emulsions and other aspects of historical processes.
 - **Understanding photographers**: We can reliably detect when early color image was manipulated by the photographer (retouched by hand).

## A Call to Collaboration

Early color photography is a fascinating and often under-appreciated field.

[[Collections]] of photographs captured using these early processes are rare and tend to be small. While individual collections might not warrant extensive digitization efforts on their own, together they represent a vast and irreplaceable historical record.

We are eager to connect with other researchers in this area to collaborate on digitizing, restoring, and sharing these collections. We believe our tools, developed over two years of active research, can be instrumental in bringing these forgotten photographs back to light.

If you have a collection of early color photographs, or know of researchers or photographers working in this field, or are interested in anything related to this area we'd love to hear from you. Our goal is to build a comprehensive set of tools that will make these unique pieces of history accessible to everyone.  Please do not hesitate to write to Jan Hubička [honza.hubicka@gmail.com](mailto:honza.hubicka@gmail.com).

We are happy to focus on (sometimes surprising) problems that arise while digitizing collections of early color photographs. In 2023 we implemented color stitching tool to aid digitization of the collection of early color photographs of the [National Geographic Society](https://www.nationalgeographic.org/society/). Actual digitization was done by [Digital Transitions Heritage](https://heritage-digitaltransitions.com/our-team/). To our best knowledge, this is the first large collection of Dufaycolor photographs mass-digitized in sufficient quality which performs analysis of individual color patches. See our [2023 paper](https://arxiv.org/pdf/2309.09631) for details.

## News

 - 2026, December: A demo build of Color-Screen 2.0 pre-alpha is available on [Dropbox](https://www.dropbox.com/scl/fo/h2cr9rm0tez9tdb1pejf8/ABmX2U6sQpFYqBlMC33JlpE?rlkey=86qmysemom5qa6xb77f8h13mc&st=276exuxl&dl=0). Directory includes Windows and MacOS binaries as well as sample data sets.
 - 2026, January: We started an AI coding experiment replacing Java GUI by new implementation in C++
 - 2025, December: State Library of New South Wales digitized Paget colour plates by Frank Hurley using PhaseOne Infrared camera. This prompted work on new version of colorscreen
 - 2025, May 21: New `colorscreen has-regular-screen` command was used to identify [461 Finlay colour photographs in the American colony collection](https://www.ucw.cz/~hubicka/amcolony-2025-search-results/). See [presentation](https://docs.google.com/presentation/d/1ejuBuEWPfx5JSuFPLKdVcoOj_to0r0u0E0tT3BcpfjI/edit?usp=sharing).
 - 2025, January 5: New manuscript "Understanding colors of Dufaycolor: Can we recover them using historical colorimetric and spectral data?" was added to [[Publications]]
 - 2024, September 9: Linda Kimrová's bachelor thesis [Digital processing of early colour photography](https://dspace.cuni.cz/discover?scope=%2F&query=Kimrov%C3%A1&submit=) was defended
 - 2024, July 14: Color-Screen 1.0 released
 - 2024, July 8: Our talk proposal "Understanding colors of Dufaycolor" was accepted for [3rd Colour Photography and Film](https://www.gruppodelcolore.org/the-conference/?lang=en). See you in Amsterdam!

## Software packages

 - [[Color-Screen-GUI|https://gitlab.mff.cuni.cz/kimroval/digital-coloring]]: Java based GUI
   - [[Development snapshot built for Windows|https://github.com/janhubicka/Color-Screen/releases/download/v1.0/Color-Screen-GUI-snapshot-win64.zip]] (requires recent 64bit Java runtime)
   - [[Development snapshot built for MacOS (untested)|https://github.com/janhubicka/Color-Screen/releases/download/v1.0/Color-Screen-1.0-MacOS-aarch64.zip]]
 - [[Color-Screen|https://github.com/janhubicka/Color-Screen]]: Library, command line utility and a legacy GTK2 based GUI
   - [[Color-Screen version 1.0|https://github.com/janhubicka/Color-Screen/releases/download/v1.0/Color-Screen-1.0-sources.tar.gz]] (source code)
   - [[Color-Screen version 1.0|https://github.com/janhubicka/Color-Screen/releases/download/v1.0/Color-Screen-1.0-MacOS-aarch64.zip]] (MacOS binary, untested)
   - [[Color-Screen version 1.0|https://github.com/janhubicka/Color-Screen/releases/download/v1.0/Color-Screen-1.0-win64.zip]] (Windows binary)
## Table of contents
 - [[Rendering Algorithms]]: Description of Color-Screen's rendering pipeline and main parameters
 - [[Supported Processes]]: List of supported processes
 - [[Collections]]: Known collections of additive color screen processes around the world
 - [[Available scans of color screen processes]]: List of scans available online Color-Screen can be applied to.
 - [[Digitization]]: Guidelines for digitizing additive color processes
 - Color-Screen documentation
   - [[colorscreen]]: Using the command line utility
 - [[Publications]]
 - [[Acknowledgements]]: Our project would not be possible without large set of geneours collaborators around the world.
