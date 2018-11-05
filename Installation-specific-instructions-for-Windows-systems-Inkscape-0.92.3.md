# Installation specific instructions for Windows systems + Inkscape 0.92.3

1. Make sure that you have installed Inkscape with the Python 2.7 option enabled in the installer. This is the default.
2. Download the most recent package `TexText-Windows-x.y.z.exe` from the [TexText release area](https://github.com/textext/textext/releases) on GitHub where `x.y.z` denotes the version number.

	Use the installer and follow the instructions. It will copy the required files into the user's Inkscape configuration directory (usually this is `%USERPROFILE%\AppData\Roaming\Inkscape`) and put a key into the Windows registry which is used to store configuration data of the extension.

	In the following you have to decide wether you want to use the **GTK graphical user interface** or the **TK graphical user interface**. The GTK interface offers syntax highlighting and integrates better into the Inkscape look and feel. If you want to use the more basic TK interface you can skip step 3  because Tkinter is already included in the Python installation shipped with Inkscape.

 3. Download and install the GTK interface files from [https://github.com/textext/pygtk-for-inkscape-windows/releases](https://github.com/textext/pygtk-for-inkscape-windows/releases):

	- **Inkscape 0.92.3 - 64-bit**: [Install-PyGTK-2.24-Inkscape-0.92.3-64bit.exe](https://github.com/textext/pygtk-for-inkscape-windows/releases/download/0.92.3/Install-PyGTK-2.24-Inkscape-0.92.3-64bit.exe)
	- **Inkscape 0.92.3 - 32-bit**: [Install-PyGTK-2.24-Inkscape-0.92.3-32bit.exe](https://github.com/textext/pygtk-for-inkscape-windows/releases/download/0.92.3/Install-PyGTK-2.24-Inkscape-0.92.3-32bit.exe)

	The installer will search for your Inkscape installation and puts the required files into the directory of Inkscape. An uninstaller is installed by the installer, too.

4. Install a converter for the pdf -> svg conversion. You have two options: `pstoedit + ghostscript` or `pdf2svg`:

	4a. **pstoedit + ghostscript** (recommended on Windows systems): Install 

	- **pstoedit Version 3.73** or later from [https://sourceforge.net/projects/pstoedit/files/pstoedit/3.73/](https://sourceforge.net/projects/pstoedit/files/pstoedit/3.73/) (`pstoeditsetup_x64.exe` or `pstoeditsetup_win32.exe`). 
	- **ghostscript Version 9.25** from the [Artifex GitHub Repo](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases): 
		- [gs925w64.exe 64-bit](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs925/gs925w64.exe)
		- [gs925w32.exe 32-bit](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs925/gs925w32.exe)

		**DO NOT install ghostscript 9.22!!**

	4b. **pdf2svg** (as an alternative to pstoedit+ghostscript): The installers for `pdf2svg` can be found here: [https://github.com/textext/pdf2svg/releases](https://github.com/textext/pdf2svg/releases).

5. Finally, to enable the preview feature of TexText, you need to install ImageMagick from [ftp://ftp.imagemagick.org/pub/ImageMagick/binaries](ftp://ftp.imagemagick.org/pub/ImageMagick/binaries). The installers are

	- `ImageMagick-7.0.8-14-Q16-x64-static.exe`(64-bit) or
	- `ImageMagick-7.0.8-14-Q16-x86-static.exe` (32-bit)

	More recent versions will most likely work, too.

**Remark:** The 32-bit version of Inkscape is able to use the 64-bit versions ofpstoedit, ghostscript, pdf2svg, and ImageMagick and vice versa.


Congratulations, you're done! [Show Usage...](Usage)
