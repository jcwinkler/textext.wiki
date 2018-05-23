# Installation specific instructions for Windows systems

To install _TexText_ on a Windows system execute the following steps (**Note:** The 32-bit version of Inkscape is able to use the 64-bit versions of the programs mentioned in the following and vice versa.):

 1. Make sure that you have installed Inkscape with the Python 2.7 option enabled in the installer. This is the default.
 2. Download the most recent package `TexText-Windows-x.y.z.exe` from the [TexText release area](https://github.com/textext/textext/releases) on GitHub where `x.y.z` denotes the version number. Use the installer and follow the instructions (basically, click _Next_, _Install_ and _Done_, since you usually won't even have to change the installation directory). It will copy the required files into the user's Inkscape configuration directory (usually this is `%USERPROFILE%\AppData\Roaming\Inkscape`) and put a key into the Windows registry which is used to store configuration data of the extension.
 3. If you want to use the pretty GTK graphical user interface with Syntax highlighting you need to download one of the following installers from the [TexText release area](https://github.com/textext/textext/releases) (you can skip this step if you want to use the Tk GUI because Tkinter is already included in the Python installation shipped with Inkscape. **Note** Tk support is broken in Inkscape 0.92.2, fixed in 0.92.3):
	
	- Inkscape 0.92.2 + 0.92.3 - 64-bit: [Install-PyGTK-2.24-Inkscape-0.92.2-64bit.exe](https://github.com/textext/textext/releases/download/0.7/Install-PyGTK-2.24-Inkscape-0.92.2-64bit.exe)
	- Inkscape 0.92.2 + 0.92.3 - 32-bit: [Install-PyGTK-2.24-Inkscape-0.92.2-32bit.exe](https://github.com/textext/textext/releases/download/0.7/Install-PyGTK-2.24-Inkscape-0.92.2-32bit.exe)
	- Inkscape 0.92.0 and 0.92.1 (64- and 32-bit): [Install-PyGTK-2.24-Inkscape-0.92.exe](https://github.com/textext/textext/releases/download/0.7/Install-PyGTK-2.24-Inkscape-0.92.exe)
	- Inkscape 0.91 and 0.48 (64- and 32-bit): [Install-PyGTK-2.24-Inkscape-0.48+0.91.exe](https://github.com/textext/textext/releases/download/0.7/Install-PyGTK-2.24-Inkscape-0.48+0.91.exe)

	The installer will search for your Inkscape installation and puts the required files into the directory of Inkscape. An uninstaller is installed by the installer, too.

	If you do not trust the installer you can download the corresponding zip archive and copy its content into the directory in which inkscape.exe resides (Inkscape version 0.92.2+3) or directly into the `python` directory of your Inkscape installation (Inkscape versions 0.48, 0.91, 0.92.0, 0.92.1)
	
	- Inkscape 0.92.2 + 0.92.3 - 64-bit: [PyGTK-2.24.2-Python-2.7-Inkscape-0.92.2-64bit.zip](https://github.com/textext/textext/releases/download/0.7/PyGTK-2.24.2-Python-2.7-Inkscape-0.92.2-64bit.zip)
	- Inkscape 0.92.2 + 0.92.3 - 32-bit: [PyGTK-2.24.2-Python-2.7-Inkscape-0.92.2-32bit.zip](https://github.com/textext/textext/releases/download/0.7/PyGTK-2.24.2-Python-2.7-Inkscape-0.92.2-32bit.zip)
	- Inkscape 0.92.0 and 0.92.1 (64- and 32-bit): [PyGTK-2.24.2-Python-2.7-Inkscape-0.92.zip](https://github.com/textext/textext/releases/download/0.7/PyGTK-2.24.2-Python-2.7-Inkscape-0.92.zip)
	- Inkscape 0.91 and 0.48 (64- and 32-bit): [PyGTK-2.24.2-Python-2.6-Inkscape-0.48+0.91.zip](https://github.com/textext/textext/releases/download/0.7/PyGTK-2.24.2-Python-2.6-Inkscape-0.48+0.91.zip)

4. Install a converter for the pdf -> svg conversion. You have two options: `pstoedit + ghostscript` or `pdf2svg`:
	
       
    4a. **pstoedit + ghostscript** (recommended on Windows systems): Install 
	
	- `pstoedit`Version 3.**71**. The installers for _pstoedit_ are `pstoeditsetup-win32.exe` (32-bit) or `pstoeditsetup-x64.exe` (64-bit) which can be found under [https://sourceforge.net/projects/pstoedit/files/pstoedit/3.70](https://sourceforge.net/projects/pstoedit/files/pstoedit/3.71). **DO NOT install pstoedit 3.70!!**
	- `ghostscript` Version 9.**23**. The installers for *Ghostscript* `gs923w32.exe` (32-bit) or `gs923w64.exe` (64-bit) can be downloaded from the [Artifex GitHub Repo](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases): [32-bit](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs923/gs923w32.exe) and [64-bit](https://github.com/ArtifexSoftware/ghostpdl-downloads/releases/download/gs923/gs923w64.exe
) **DO NOT install ghostscript 9.21 or 9.22!!**

	4b. **pdf2svg** Unzip [https://github.com/jalios/pdf2svg-windows/archive/master.zip](https://github.com/jalios/pdf2svg-windows/archive/master.zip) into  a directory of your choice and add one of the subdirectories `dist-64bits`or `dist-32bits` to your system path according to your architecture.
		
5. Finally, to enable the preview feature of TexText, you need to install ImageMagick. The installers are`ImageMagick-7.0.7-33-Q16-x86-static.exe` (32-bit) or `ImageMagick-7.0.7-33-Q16-x64-static.exe`(64-bit)  which can be downloaded from [ftp://ftp.imagemagick.org/pub/ImageMagick/binaries](ftp://ftp.imagemagick.org/pub/ImageMagick/binaries). More recent versions may work, too.

Congratulations, you're done! [Show Usage...](https://github.com/textext/textext/wiki/usage)