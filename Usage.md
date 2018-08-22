# Usage

After installation of TexText the extension menu in Inkscape will contain a new entry named *Tex Text*.

![Extension entry](https://github.com/textext/textext/blob/master/docs/wiki-resources/inkscape-extension-winxp.png)

When you select it, a dialog will appear that lets you enter any LaTeX code you want (presumably your formula). 

## Dialog overview

![Annotated TexText dialog](https://github.com/textext/textext/blob/master/docs/wiki-resources/textext-dialog-annotated.png)

You enter your LaTeX code into the edit box (5). In the case you installed PyGTK it will show you line and column numbers. If you additionally insalled PyGTKSourceView it will also highlight the syntax with colors. You can add any valid and also multiline LaTeX code. Be aware of including the required packages in the *preamble file* if you use special commands in your code that rely on such packages. The preamble file can be choosen by the selector (1). The default preamble file shipped with TexText includes the following packages:
```latex
\usepackage{amsmath,amsthm,amssymb,amsfonts}
\usepackage{color}
```

Basically, your LaTeX code will be inserted into this environment:

```latex
\documentclass[preview]{standalone}
***preamble file content***
\pagestyle{empty}
\begin{document}
***Your code***
\end{document}
```
This will be typeset, converted to SVG and inserted into your Inkscape document.

There are additional settings which can be  adjusted to your needs:

 - The TeX command to be used for compiling your code (group box (2)). Possible options are: `pdflatex`, `xelatex`, `lualatex`. See section [Available TeX compilers](#available-tex-compilers) for more details.
 - The scale factor (group box (3)). See section [The scaling of the output](#the-scaling-of-the-output).
 - The alignment relative to the previous version of your code (group box (4), only available when re-editing your code). See section [The alignment of the output](#the-alignment-of-the-output).
 - The coloring of the output using TeX commands or Inkscape settings. See section [The colorization of the output](#the-colorization-of-the-output).

Your LaTeX code and the accompanying settings will be stored within the new SVG node in the document. This allows you to edit the LaTeX node later by selecting it and running the *Tex Text* extension (which will then show the dialog containing the saved values).

There is a preview button (6) as well, which shortens the feedback cycle from entry to result considerably, so use it! (It requires ImageMagick to be installed.)

## Available TeX compilers
Your LaTeX code can be compiled using three different compilers: `pdflatex`, `xelatex`, `lualatex` (as long as the corresponding commands are found by your system). You can select the command in the combobox (2). The last two ones are especially useful for using UTF-8 input or if you require Lua commands. Of course you can use UTF-8 input with the `pdflatex` command as well as long as you provide
```latex
\usepackage[utf8]{inputenc}
```
in your preamble file. Some things to be kept in mind:
- Place the required lua packages in your preamble file if you want to compile your code with `lualatex`.
- If you use `lualatex`/ `xelatex` for the very first time on your system it may take some time until the fonts are setup properly. During that time TexText might be unresponsive.
- Windows: `xelatex`tends to be very slow on Windows machines, see this post on [Stackexchange](https://tex.stackexchange.com/questions/357098/compiling-tex-files-with-xelatex-is-insanely-slow-on-my-windows-machine/357100).

## The scaling of the output
In most of the cases you will need to adjust the size of the produced SVG output to match the conditions of your drawing. This can be done by two methods:

 1. After compilation adjust the size of the SVG output using the mouse in Inkscape. You should lock the width and height to keep the proportion. Be careful to not break the group!
 2. Before compilation you specifiy a scale factor in the spinbox of the groupbox (3).

Both methods are fully compatible. If you scale your SVG output in Inkscape the numerical value of the spinbox will be adjusted appropriately when you open TexText on that node later. In both cases the scale factor is preserved when you re-edit your code. 

A scale factor of 1 means that the output is sized as it would appear in a regular LaTeX document, i.e., a font size  of `x pt` in LaTex matches that of `x pt` in Inkscape:

![Font size example](https://github.com/textext/textext/blob/master/docs/wiki-resources/texttext-fontsize-example.png)

There are two additional buttons in the groupbox (3):

 - *Reset*: This button is only available when re-editing existing TexText nodes. It resets the scale factor to the value the code has been compiled with the last time. This is useful when playing around with the scale factor and decide to not change the scale factor.
 - *As previous*: This button sets the scale factor of the currently edited node to the value of the node which has been edited previously. This is useful when you found a scale factor to be suitable and want to apply this scale factor also to any new or existing nodes you open for editing.

If you have re-sized the SVG output in Inkscape *without* keeping the proportions the re-compiled output will be placed with correct proportions according to the [alignment](#the-alignment-of-the-output).

## The alignment of the output
When you edit existing nodes it is likely that the size of the produced output will change, for example if you modify the input `$\sin(x)$` to `$\int\sin(x)\text{d}x$`. The entries of the spinbox (4) determine how the new node is aligned relatively to the old node. The default behaviour is `middle center`. Available options are: `top left`, `middle left`, `bottom left`, `top center`, `middle center`, `bottom center`, `top right`, `middle right`, `bottom right`.

![Alignment example](https://github.com/textext/textext/blob/master/docs/wiki-resources/textext-alignment-example.png)

Of course, the content of the groupbox (4) is only available when editing existing nodes.

## The colorization of the output

There are two ways for colorization of the output:
1. The most natural way is to select the produced SVG output in Inkscape and set the fill ***and*** the contour color to the same value according to your needs. When you re-compile your node this color will be presevered as long as you do not use any color specifications in your LaTeX code. You can also colorize characters individually be selecting them with the mouse after having pressed F2. Be careful not to break the group. However, this character individual colorization *will not* be kept after re-compilation.
2. Alternatively, you can use LaTeX commands like `\textcolor` in your code to colorize the node according to your needs. If you use such commands any colorization done by Inkscape will be lost after re-compilation. This method is the recommended one if you would like a character wise colorization of your output.


## Using specific font sizes or special fonts

### Explicit setting of font size
If you want the font size of your compiled LaTeX code to be of a specific size then you have to do two things:

1. Set the scale factor of the node to 1.0

2. Enter your code as following if you want to have a 14pt sized font for the text `This is my Text`:

   ```latex
   \fontsize{14pt}{1em}{\selectfont This is my Text.}
   ```

	The resulting text should be of equal height as if has been typeset directly in Inkscape.
   
### Selection of special fonts
Usually your code is typeset in the LaTeX standard fonts. As usual, you can use commands like `\textbf{}`, `\textsf{}` etc. in your code. If you want to select a special font, e.g. the beloved *Times New Roman* from MS Word, then proceed as follows:

1. Open the file `default_packages.tex` which resides in the extension subdirectory (`%USERPROFILE%\AppData\Roaming\Inkscape` on Windows, `~/.config/inkscape/extensions/` on Linux) and enter the following two lines:

   ```latex
   \usepackage{fontspec}
   
   \setmainfont{Times New Roman}
   ```

2. Save the file and recompile your node. You can also define different preamble files and load them dependent on your node, see [Dialog overview](#dialog-overview).
