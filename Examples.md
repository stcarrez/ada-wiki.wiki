## Building the examples

You can use the samples.gpr GNAT project and the **gnatmake** tool to build the examples:

```
gnatmake -Psamples
```

## Rendering example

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

### Parsing a Wiki Text

To render a Wiki text you will first need to parse the Wiki text and produce a Wiki document instance.
For this you will need to declare a number of variables for the Wiki input representation, define a set
of Wiki filters, declare the Wiki document instance and the Wiki engine instance:

    with Wiki.Streams.Text_IO;
    with Wiki.Filters.Html;
    with Wiki.Filters.Autolink;
    with Wiki.Filters.TOC;
    with Wiki.Documents;
    with Wiki.Parsers;
    ...
         Input    : aliased Wiki.Streams.Text_IO.File_Input_Stream;
         Filter   : aliased Wiki.Filters.Html.Html_Filter_Type;
         Autolink : aliased Wiki.Filters.Autolink.Autolink_Filter;
         TOC      : aliased Wiki.Filters.TOC.TOC_Filter;
         Doc      : Wiki.Documents.Document;
         Engine   : Wiki.Parsers.Parser;

You will then configure the Wiki engine to build the filter chain and then define the Wiki syntax that the parser must use:

         Engine.Add_Filter (TOC'Unchecked_Access);
         Engine.Add_Filter (Autolink'Unchecked_Access);
         Engine.Add_Filter (Filter'Unchecked_Access);
         Engine.Set_Syntax (Syntax);

You will then open the input file.  If the file contains UTF-8 characters, you may open it as follows:

         Input.Open (File_Path, "WCEM=8");

where **File_Path** is a string that represents the file's path.

Once the Wiki engine is setup and the input file opened, you can parse the Wiki text and build the Wiki document:

         Engine.Parse (Input'Unchecked_Access, Doc);

### Rendering a Wiki Document

After parsing a Wiki text you get a **Wiki.Documents.Document** instance that you can use as many times
as you want.  To render the Wiki document, you will first choose a renderer according to the target format
that you need.  The Ada Wiki Engine provides two renderers:

* A Text renderer that produces text outputs,
* A HTML renderer that generates an HTML presentation for the document.

The renderer needs an output stream instance.

    with Wiki.Stream.Html.Text_IO;
    with Wiki.Render.Html;
    ...
      Output   : aliased Wiki.Streams.Html.Text_IO.Html_File_Output_Stream;
      Renderer : aliased Wiki.Render.Html.Html_Renderer;

You will then configure the renderer to tell it the output stream to use. You may enable or not
the rendering of Table Of Content and you just use the **Render** procedure to render the document.

      Renderer.Set_Output_Stream (Output'Unchecked_Access);
      Renderer.Set_Render_TOC (True);
      Renderer.Render (Doc);

By default the output stream is configured to write on the standard output.  This means that when
**Render** is called, the output will be written to the standard output.  You can choose another
output stream or open the output stream to a file according to your needs.

