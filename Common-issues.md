# Linux
 - [Preview is not working, but imagemagick is installed](#preview-is-not-working-but-imagemagick-is-installed)

## Preview is not working, but imagemagick is installed

<details>

<summary> 
<b>Error message (TexText 0.8.1)</b>
</summary>

> Could not convert PDF to PNG. Please make sure that ImageMagick is installed.
Detailed error message:
Command convert -density 200 -background transparent /tmp/tmpGT7nLF/tmp.pdf -trim /tmp/tmpGT7nLF/tmp.png failed (code 1): convert-im6.q16: not authorized `/tmp/tmpGT7nLF/tmp.pdf' @ error/constitute.c/ReadImage/412.
convert-im6.q16: no images defined `/tmp/tmpGT7nLF/tmp.png' @ error/convert.c/ConvertImageCommand/3258.

</details>


Recent distributions of `imagemagick` have restrictive default policy. To enable TexText preview you need to edit 
system `policy.xml`, specifically change line 

```xml
<policy domain="coder" rights="none" pattern="PDF" />
```

to 

```xml
<policy domain="coder" rights="read" pattern="PDF" />
```

Location of `policy.xml` differs across distributions, to find it you can run `convert -list policy`

Location of `policy.xml` in ubuntu:
 - [trusty]  `/etc/ImageMagick/policy.xml`
 - [xenial] [artful] [bionic] [cosmic]  `/etc/ImageMagick-6/policy.xml`
