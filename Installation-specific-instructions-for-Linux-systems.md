# Installation specific instructions for Linux systems


## Important:

Do not use Inkscape from Canonical's `snap` package management! If you have it installed via `snap` uninstall it via `snap remove inkscape` and install it via the classic way: `sudo apt-get install inkscape`. This problem affects ALL Inkscape extensions!

## Step-by-step instructions

To install _TexText_ on a Linux system execute the following steps:

 1. Make sure that a Python 2.7 distribution is installed and found by your system (usually installed by the package `python2.7` .
 2. Download the most recent package `textext-x.y.z-linux.tgz` or `textext-x.y.z-linux.zip` from the [TexText release area](https://github.com/textext/textext/releases) on GitHub where `x.y.z` denotes the version number.
Extract the package.  A directory with the name  `textext-x.y.z`will be created. Change into the directory and run `python setup.py` in your terminal. All it does, is copying the necessary files to your Inkscape extension directory. If you don't trust this script, you'll have to copy all the files within the `extensions` directory of the extracted archive to `~/.config/inkscape/extensions/`.
2. Download the Python bindings for the graphical user interface of TexText. You have two options: `PyGTK2` or `Tkinter`:
	
	3a. **PyGTK2** (recommended). Install the following packages using your favorite package manager:

	- `python-gtk2`
	- `python-gtksourceview2` (enables syntax highlighting)
	- Also ensure that the package `gnome-themes-standard` is installed to avoid annoying GTK-warnings after creating a node (at least in (k)ubuntu).

	3b. **Tkinter** (if you do not want to use PyGTK2). Install the following package using your favorite package manager:

	- python-tk

3. Install a converter for the pdf -> svg conversion. Again you have two options: `pdf2svg` or `pstoedit + ghostscript`:
	
	4a. **pdf2svg** (recommended on the Linux platform): Install the package
	
	- `pdf2svg`
	
	4b. **pstoedit + ghostscript**: Install the packages
	
	- `pstoedit`
	- `ghostscript` (should be already included by your LaTeX distribution)
	
	**Important**: If you use pstoedit 3.70 you **MUST NOT** install ghostscript 9.22. This combination fails to produce svg output on most distributions (See [bitbucket issue 48](https://bitbucket.org/pitgarbe/textext/issues/48/ghostscript-still-bug-under-linux)). Recommended is the combination *pstoedit 3.70 + ghostscript 9.21 or 9.23* or *pstoedit 3.71 and ghotscript 9.2x*. If you are not able to fulfill these requirements (**especially on (k)ubuntu 18.04**) or pdf -> svg conversion fails with the DELAYBIND error **use pdf2svg** instead! Please report any observations or problems in [issue #30](https://github.com/textext/textext/issues/30).

4. Finally, to enable the preview feature of TexText, you need to install the package

	- `imagemagick`

	**Important**: Default policy of `imagemagick` in recent distributions [needs to be adjusted](https://github.com/textext/textext/wiki/Common-issues#preview-is-not-working-but-imagemagick-is-installed) 

Congratulations, you're done! [Show Usage...](https://github.com/textext/textext/wiki/usage)
