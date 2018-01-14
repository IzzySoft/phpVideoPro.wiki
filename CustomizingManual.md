This little manual will show some examples on how you can customize _phpVideoPro._ Though this contains issues about extending the application, it is not explicitly addressed to developers (we won't talk about programming here). Most of the things described here can be done by everybody used to work with a computer. The following topics will be covered:

 * [CreateLabelTemplates](#createlabeltemplates): how to create templates for label printing
 * [CreateTemplateSet](#createtemplateset): how to create an additional template set for the applications web interface
 * [Localizing](#localizing): how to localize phpVideoPro (let it talk to you in your native language)

### CreateLabelTemplates
As you probably already learned in the UserManual, [wiki:phpVideoPro] uses templates also to create labels for your media. We already described there that two different label engines are built into phpVideoPro. Since they differ a lot, they cannot share their templates: Those created for one system cannot be used by the other.

Few templates are already shipped with the application, some more can be downloaded and installed via the application itself (as described in the AdminManual). But still it could be that you either don't find anything you like (there's no accounting for taste), or for other reasons need some other, special templates. So this article describes how to create them.

One more word before we go into details: Once you created a set of templates, we are interested in a copy. Other users maybe interested in using your creation as well! So if you don't mind (and the templates created are not too personal to you), please send them to us, so we can make them available for other users as well. Though nobody did so up to now, I don't give up hope that some day I will have at least one "third party template set" to offer ;)

#### Label Systems used
The GD Label system (as already introduced in the UserManual for [printing](UserManual#printing) is the first label printing system introduced to _phpVideoPro_ many years ago. It uses PHPs GD library API to create labels from image files. Development for this system already stopped some years ago in favor of the PS labels. Not that they are themselves easier to handle - but with Postscript files it is much easier to achieve exact placement of objects on a page, which is necessary if you want to use self-adhesive label sheets, which are available from different vendors.

Still, there are reasons to decide for the one or other: Your system may not be prepared to use Postscript (oh, you are not using Linux?), and you don't want or can't install the free Ghostscript to add this support - this would be a reason to decide for the old GD Label system. Or your PHP installation lacks the support for the GD library - which would be a clear reason against it and for the PS Label system... This is why we decided to let the old label system remain in the application, though we favour the other one.

#### GD Labels
As already explained above, the GD label system uses image files to create labels, utilizing the GD library - that is, we are working with graphics and graphic functions to create the final label, applying the text to the image file. We found it best to use PNG at that time, since there have been issues with JPeg (licensing stuff made PHP removing the JPeg support in some versions), so what you basically have to do is create some `*.png` graphic files and attach configuration files to them. But of course, we will describe that more precisely:

Labels are created/configured within the `labels/` subdirectory of your phpVideoPro installation. There are (at least) two files to consider. One is the configuration file `<name>.config`, and one (optional file) is the "empty" label image (the label as it should look like, just except the data on it - `<name>.png`). Both have to have the same name - if you e.g. call the config file `my_favorite.config`, the graphics file to use with this config has to be called `my_favorite.png`. If there's no `*.png` file available for the `*.config`, that's no problem: an empty template will be created having white background, and the fields specified in the `*.config` will be drawn with lines.

In the `*.config` file, as you may have guessed, you configure how the label should look like. Make sure the values you enter here (i.e. width, height and the coordinates for the fields) match your "empty" label image if you want to use one. Since the config file is included as PHP source, you may use e.g. the PHP `include()` command to base a set of labels on the same dimensions. This eases creation of large sets of labels, using the same size and position of fields but just differ in motives.

##### The configuration file
Here comes an explanation of the configuration variables you have to use:

| **Variable** | **Explanation** |
|------------|---------------|
|width, height|the size of the label|
|maxlines|how many lines of text should be put on the label in maximum. If you have many movies/movie clips on one medium, not all of them may appear on the label then.|
|nr_coord, main_coord, symb_coord|the coordinates of the fields using the "x1,y1,x2,y2" format, where "x1,y1" represents the upper-left and "x2,y2" the lower-right corner of the field. In the first field we'll place the medium's number (without the media type), the second one holds all the data (see "entry" below), and the third one is a symbol's place like I use to have on my labels (that ship with phpVideoPro). This symbol field is not filled by _phpVideoPro_ itself.|
|entry|this is either a string (if you just need one line of text per movie, e.g. for video tapes side labels) or an array. You can place plain text in it (will stay the same on all labels), plus use variables to be replaced by the movies data. Variables are to be marked by {curly braces}. The next block contains a list of available variables. You can mark one line of the array to hold the title, i.e. using a font different from the other lines, by making its first character a "*".||

*Variables that may be used in the "entry" variable:*

| **Variable** | **Explanation** |
|------------|---------------|
|title|the movie's title|
|length|length of the movie (hh:mm format)|
|country, year|as the name suggests, country and year the movie was produced|
|counter1, counter2|Start/Stop counters (only used by old video recorders)|
|aq_date|date the movie was acquired|
|source|where you got the movie from|
|actor1,...,actor5|actors 1..5 (format "firstname lastname")|
|actors12|enumeration of actor1 and actor2 ("actor1, actor2"). This considers undefined actors as well - so if e.g. actor2 is not set, it would be the same as actor1 above. This rule applies to actors35 and actors variables as well.|
|actors35|same as actors12 but for actor3, actor4, actor5|
|actors|same as actor12, but enumerates all (set) actors|
|director|the movies director|
|music|the composer of the soundtrack|
|fsk|the PG (aka FSK, MPAA)|
|cat1,cat2,cat3|the categories|
|comment|the movies comment|
|mtype,mtype_short,cass_id,part|Media type/type abbreviation/number and the movie's relative number on the medium|
|color|color, b/w or 3d|
|pict|4:3 or 16:9?|
|tone|Mono, Stereo, Dolby Digital 5.1, etc.|
|tone_short|same in the format "1.0", "2.0" .. "6.1"|
|lp|whether a longplay mode was used|
|commercials|whether the movie is interrupted by commercials|

#### PS Labels
As the name suggests (and we already mentioned before), this label system uses Postscript. Postscript files are generally plain ASCII, so they can be manipulated easily. To embed images, we use EPS - this way we can even embed JPeg files.

PS Labels are managed using LabelPacks - each LabelPack being a collection of labels. So again, creating templates for this system consists of two steps: Creating the EPS image files, and creating the configuration file for the LabelPack. We will explain both on the example of labels for CD/DVD media.

##### Creating the EPS images
 1. Create a squared image, round the corners (to safe ink). Adjust the brightness so the text applied to the label will be easily readable.
 1. Resize the image to about 470x470 pixels at 72 DPI
 1. Convert the image to EPS format (e.g. using ImageMagicks `mogrify}} command: {{{mogrify -format eps2 -colors 256 +dither <imagefile>`
 1. Give the image a descriptive and unique name (since all these files will reside in the same directory even with files from other LabelPacks, it may be a good idea to prefix it with the LabelPack name)

##### Creating the configuration file
To create the configuration file, you may use one from an existing LabelPack as template. They are usually well commented, and thus should be easy to adapt. The name of the configuration file, which resides in the same directory as your EPS images created, should reflect the name of your LabelPack and have the file extension `.pvlp`.

Though the existing configuration files are well documented, the format will be described here:

All empty lines and those starting with a hash mark ("#") will be considered comments and ignored for the processing. The first "real" line must specify the packs revision: Usually you start with "rev:1", and increase the number on updates.

The next line will hold the packs general information. It starts with the word "pack" followed by a colon and the revision, and then come (separated by semi-colons) a short name for the LabelPack (one word), a more descriptive name, a description, and your (nick) name as creator. An example would look like this:

```
#pack:revision;sname;name;descript;creator
pack:1;pvplsolsys;Solar System Pix CD/DVD Labels;CD/DVD labels with motives from our solar system;Izzy ([url]http://projects.izzysoft.de/?topic=progs;subject=phpvideopro[/url])
```

The next (and final) block lists up the templates you created. Each line starts with the word "file", followed by a colon and the type id. Type IDs are:

| **ID** | **Type** |
|------|--------|
|1|VHS Top Label|
|2|VHS Side Label|
|3|CD/DVD Label|

Again separated by semi-colons follow the name to be displayed, the file name of the EPS file you created, the file name of the PS file the template is based on (just have a look at available `*.ps` files in the `pslabels/` directory: for CDs/DVDs this is usually `common_cddvd.ps`), and the coordinates of the image (lower x+y, upper x+y - in our example "0;0;470;470". Don't wonder that this is upside down - that is how Postscript works).

So an example configuration file could look like this:

```
# First give the revision of the syntax used here
rev:1

# Now comes the label pack general info
#pack:revision;sname;name;descript;creator
pack:1;pvplsolsys;Solar System Pix CD/DVD Labels;CD/DVD labels with motives from our solar system;Izzy ([url]http://projects.izzysoft.de/?topic=progs;subject=
phpvideopro[/url])

# Files belonging to this pack
#file:type;description;eps_filename;ps_filename;llx;lly;urx;ury
file:3;Callisto;callisto_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Dione;dione_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Earth;earth_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Europa;europa_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Ganymede;ganymede_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Iapetus;iapetus_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Io;io_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Jupiter;jupiter_cddvd.eps;common_cddvd.ps;0;0;470;470
file:3;Mars;mars_cddvd.eps;common_cddvd.ps;0;0;470;470
```

Of course: If you wish, you can add much more comments inside. The original file I pasted this from has much more comments - I just stripped them to make the example more clear.


### CreateTemplateSet
To create templates for the application, you need at least some HTML knowledge - all the layout is done by HTML and CSS, as it is with web pages. Besides from that, there is not that much to explain - the tasks are clear:

 1. Guess a good name for the new template set you are going to create. To have an example to explain, let's call it "babylon5" here
 1. Go to the `templates/` subdirectory of your [wiki:phpVideoPro] installation and create a subdirectory by this name. So based in the applications main directory, in our example this would be `templates/babylon5`
 1. To have something to start with, you may copy the contents of the `templates/default` directory to your new directory. This way you make sure you don't forget a file, and also have the required placeholders (the tokens in the {curly braces} which will later be replaced by the applications data) already mentioned in the right files. Also you have the definition of data blocks where they belong (that is what looks like HTML comments - *_don't remove them, they are essential! *_).
 1. Now you can start your favorite HTML editor and modify the HTML code within these files. Again: Make sure to keep the place holders and block marks - or the templates won't work!
 1. If your new template set needs some JavaScript code to be present for all pages, there are two special files that can be used: if there's a file called `top.js` present in the templates directory, it will be linked into the page header. A file named `foot.js` in the same place will be linked to the end of each page.
 1. Once you finished editing these files (i.e. your new template set has been created), you may go to the [UserPreferences](UserManual#userpreferences) page and activate your template set. _phpVideoPro_ will automatically detect the new directory and offer the new template set to you, so there's nothing else to do in the configuration.
 1. If you are satisfied with your work, please consider packing the directory into an archive (`*.zip`, `*.tar.gz`, or whatever you use) and send it to the developers, so it may be distributed and other people can use it as well. Of course, credits would go to you!


### Localizing
For those wonder what the term "Localizing" means: In short, you can translate it by "let the app talk to me in my favorite language". On the [UserPreferences](UserManual#userpreferences) page you already learned that there can be languages selected to be used in the application. While in the "original configuration" everything is in English, when switching the primary language to e.g. German, the _Edit_ menu would be named _Bearbeiten_, and the corresponding help page would be in German, too.

If your favorite/native language is not present (or incomplete), you may be annoyed by either the mix (phrases/help pages not present in the primary language will automatically be substituted by the English "originals") or complete absence of your favorite language. But it is up to you to change this - I (the author of the program) cannot speak all languages and thus not provide all localizations. So this depends on people like you, creating the localizations and sending them to me for inclusion with future versions.

What is most often misinterpreted: You don't need to do all of the work, if your time does not permit. Even if you just did part of it (say, a couple of phrases or help pages), please send them to us - somebody else may continue your work, and thus you may get updated files in turn.
