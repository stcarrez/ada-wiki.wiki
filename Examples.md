# Building the examples

You can use the samples.gpr GNAT project and the **gnatmake** tool to build the examples:

```
gnatmake -Psamples
```

# Rendering example

The **render** example uses the [[Wiki renderer|Wiki_Render]] to generate an HTML or text content
from a Wiki source file.  The example reads the file in one of the supported Wiki syntax and produces
the HTML or text.

    Render a wiki text file into HTML (default) or text
    Usage: render [-t] [-m] [-M] [-d] [-c] [-s style] {wiki-file}
      -t        Render to text only
      -m        Render a Markdown wiki content
      -M        Render a Mediawiki wiki content
      -d        Render a Dotclear wiki content
      -g        Render a Google wiki content
      -c        Render a Creole wiki content
      -s style  Use the CSS style file
