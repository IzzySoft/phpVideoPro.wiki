While the [UserManual](UserManual) describes issues of the usual work with _phpVideoPro,_ the Administrators Manual will help you to manage the application. This involves the following topics:

 * [Installation](#installation), updates and "get the application running"
 * [User and Session Management](#usermanagement)
 * [Data Administration](#dataadministration) (Backups, Cleanup, ...)
 * [Translation Management](#translationmanagement) (localizing the application)
 * [Administration of technical data](managetechData) (media types, sound formats available, categories, etc.)
 * [PSLabel Template Management](#managepslabels) and LabelPacks
 * [Configuration of Application Defaults](adminconfiguration)
 * [Filter Defaults](#filterdefaults)

### Installation
#### Requirements
There are a few dependencies to consider in order to use _phpVideoPro:_

 * a Web server supporting PHP (tested only with Apache)
 * PHP5 (recommended: PHP 5.2+ as loadable module for Apache - which again is the only tested variant) compiled with support for the database to use
 * optional: [IMDBPHP](https://github.com/tboothman/imdbphp) classes installed in the servers PHP `include_path`
 * a database which may be remote or local, supported are MySQL 3.28.32 and higher (recommended: v5+) as well as PostgreSQL 7.1 or higher (starting with v0.9.5, SQLite is an additional option, but not fully tested yet)

Most (if not all) Linux distribution ship this along with their package manager (except for IMDBPHP), so it should be easy to install. On Windows it might be a bit more tricky. To test whether you meet these require
ments, simply create a test PHP file containing a single line: `<?php phpinfo();?>`, put it into your document root, and call it with your browser. The resulting page will list your PHP configuration and tell you about available capabilities.

#### Installation
##### Recommended Installation Path
The best (and most recommended) way to install _phpVideoPro_ is to use your Linux distributions package manager. There are `*.deb` and `*.rpm` packages available in the [IzzySoft APT repository](https://apt.izzysoft.de/), and you can even include this repository in your APT or YUM configuration (this is described on the webpages there). Doing so, all dependencies will be resolved automatically, and installation is done by a single command (`apt-get install phpvideop
ro` or `yum install phpvideopro` will perform all necessary steps).

If you can neither use `*.deb` nor `*.rpm` packages, you should download the TAR archives (IMDBPHP _and_ phpVideoPro). Having these unpacked, change to the directories created and run `make install` *_after*_ making sure that all dependencies are met.

All these mentioned methods have at least two advantages over the manual installation:

 * all files will automatically be put to the right places
 * everything can be easily cleanly uninstalled (`apt-get remove phpvideopro`, `yum remove phpvideopro`, `make uninstall`)

Using `*.deb`/`*.rpm` packages with the repository moreover will allow you easy updates.

##### Manual Installation
If you prefer to do a manual installation, you first need to make sure all [requirements](#requirements) are met. Then:

 1. *Unpack the TAR archive* to the directory of your choice. This must either be inside your web servers document root, or linked there (and the web server configured to allow that - `FollowSymLinks` in the Apache options), or set up in your web servers configuration as an _Alias_
 1. *Rename the `inc/config.sample` file* to `inc/config.inc` and optionally edit it to reflect your structures - which can also be done by the configuration wizard (see below)
 1. *Start the configuration wizard* by pointing your browser to the `setup/install/index.php` file. This will initialize your configuration, and setup the database. At a later time, you may also want to use the wizard to restore a previously saved backup
 1. *Change the Admin Password* immediately after completing the wizard from its initial value (_video_) to something else, so nobody can access the application with admin privileges but without your consent
 1. *Protect your installation* so no unprivileged user will be able to run the wizard. This can be done by either
    * remove the `setup/install` directory
    * setup a protection by your web server (e.g. by using a special `.htaccess` file (there is already an example file placed inside the directory) or specifying corresponding options directly in your web servers configuration
    * change the permissions of this directory using the `chmod` command, e.g. `chmod 0700 install` if the web server is not its owner
 1. If you are concerned about *disk space*, you may want to remove _language files_ for languages which you don't need (`setup/lang_*.sql`). This will free some hundred kilobyte at maximum. And you must _not_ delete the English language file (`setup/lang_en.sql`), since this is the only one really required.
 1. *Permissions for some directories* need to be updated: When retrieving data from the IMDB sites, you probably want to use the images as well. To have this working out-of-the-box, the corresponding directory (`moviepic/imdb`) is made read/writable for all users - which may be a security risk. It must however be read/writable for the web server, so your options are:
    * leaving it as-is since it works (implying the security risk)
    * as root, change the ownership of this folder to the web servers user (e.g. `chown www-data:www-data imdb`) and then revoke the permissions from the group and others (e.g. `chmod 0755 imdb` or, for paranoia, `chmod 0700 imdb`)
    * change the owner group only (lite-version of the previous option) by e.g. `chgrp www-data imdb` and then set the permissions correspondingly (e.g. `chmod 0775 imdb` or `chmod 0770 imdb`)

Finally, you may want to install additional templates for the label printing - which may be done from inside the application and will be explained with the configuration (and not installation).

#### Updating
Depending on how you performed the installation, updating from a previous version of [wiki:phpVideoPro] can be done in different ways:

 * Using your package manager (`apt-get update phpvideopro`, `yum update phpvideopro`
 * using the `Makefile` (`make install`)
 * manually copying the files from the Tar archive

In any case, you afterwards need to run the update manager by pointing your browser to the `setup/update/index.php` page.

#### Configuration
##### Web Server
First, there may be some adjustments needed for the web server. If you run Apache, and its configuration permits you to specify options for the directory _phpVideoPro_ was installed into (i.e. `AllowOverride Options` or `AllowOverride All` is set for this directory), this is done automatically by the shipped `.htaccess` file. Otherwise, you have to take care for this manually using one of the following options:

 a. changing your Apache configuration to permit the use of options by a `.htaccess` file  
 b. changing your Apache configuration by copying the options from the `.htaccess` file to the appropriate section there  
 c. apply the changes mentioned in the `.htaccess` file globally in your `php.ini`

If you decide for b) or c), you should remove the `.htaccess` file afterwards to prevent an *Internal Server Error (500)* when Apache finds it but doesn't allow the options to be applied. To help you with your decision:

 * b) and c) are slightly faster than a)
 * a) gives you more flexibility - a later update can modify the options when required (so you don't need to care about this in the future)
 * using b) or c), you have to remove the `.htaccess` file again when updating
 * c) would apply the changes for *all* your PHP applications, which might be wished or not

So in short, I recommend option a).

##### Application
Configuring the application itself is done via its web frontend. One point already mentioned is the configuration wizard for the initial installation (or a recovery), and the update wizard.

More settings can be adjusted via the Admin menu, in the Preferences section. Note that this will change the defaults which may be (partially) overridden by the users preferences - so if you only want to adjust something for yourself (and not for the guest and new users), you should use the dialog in the Edit menu instead. Details can be found in the applications online help for these pages.


### UserManagement
As with all administrative functions, you get access to the User and Session Management via the _Admin_ menu - of course only when you are logged in with administrative privileges. You can create/modify/delete users as well as their past or active sessions, as we will describe in this article.

[![Manage Users](https://i.imgur.com/DMmI6hRm.png)](https://i.imgur.com/DMmI6hR.png)
[![Manage Sessions](https://i.imgur.com/86eDkapm.png)](https://i.imgur.com/86eDkap.png)  
<sup>User and Session Management</sup>

#### Manage Users
From the _Admin_ menu, select _Manage user accounts_ to access this function. This will bring you to a screen where you can easily modify already existing users: Simply check the permissions the user(s) shall have, uncheck permissions you want to remove (see screenshot). Don't forget to click the _Submit_ button to save your changes. Click on the trashcan icon to remove a user, or on the edit icon to edit user details such as the users comment or password.

To add a new user, simply click on the _Add User_ link in the lower right of the form. This will bring you to a new page where you can enter the details for the new user to be created - which are basically the same as you see in the screenshot, plus the password. Of course, each user can change his/her own password at any time - and possibly should do so after the administrator has created the new account (or reset the password the user has forgotten).

#### Manage Sessions
The item _Manage Sessions_ from the _Admin_ menu brings you to a screen like in above screenshot, where you can manage active and past sessions. you will see session details such as who has logged in from what remote machine at which time, last activity of this session, and whether the user already logged out. By clicking the associated trashcan icon, you easily can terminate a session. Since users tend to forget their logout, or simply to "clean up" historical data, you also can purge older and/or ended sessions.


### DataAdministration
#### Backups
[![Manage Backups](https://i.imgur.com/9DOR1lFm.png)](https://i.imgur.com/9DOR1lF.png)

Backup and Restore Management for your _phpVideoPro_ data you find in the _Admin_ menus item _Database Backup_. The form shown (see screenshot) allows you to select the backup type and whether the resulting backup file should be compressed on one side, and on the other side lets you chose an existing backup to restore from plus whether you want to append these data to those already existing in your database, or to purge the old data first.

To use this functionality, you must define the backup directory in your `inc/config.inc`. This directory needs to be readable and writeable by the web server (the latter is needed if you want to store the backups directly on the server - without that, you can only create and download them). The reason why this is not configurable via the web interface is to prevent people from abusing this functionality - though they needed to have an account with administrative privileges to do so, plus access to the file system to place a file to restore from. But one never knows.

Sure you could simply do a database dump and file system backup. But the integrated backup of _phpVideoPro_ offers you some advantages over that:

 * no need to fiddle around with the database dump options
 * automated compression (on demand)
 * backup selected components or the complete database
 * backup all movie information using an phpVideoPro internal format allows transferring data even between different versions of _phpVideoPro_
 * easy way of appending data from one backup to the existing data allows e.g. merging data from another _phpVideoPro_ installation into yours

#### Orphans
[![Orphaned files](https://i.imgur.com/TdjNUrym.png)](https://i.imgur.com/TdjNUry.png)
[![Orphaned DB entries](https://i.imgur.com/BS6ABTHm.png)](https://i.imgur.com/BS6ABTH.png)  
<sup>Manage orphaned files and database entries</sup>

##### Files
The first question is: What are orphaned files? The screen accessible via the _Admin_ menus item _Removal of orphaned files_ will tell you this in detail. Including a list of orphaned files found in your phpVideoPro installation.

The only stuff saved to the file system (beside some cache which will be purged automatically) are image files retrieved from the IMDB sites. As soon as you used the integrated IMDB search to retrieve movie details, phpVideoPro will also save the image attached to that record, and insert a link to the movie description. If you decide you don't want this image to be displayed there, and removed the link from the description, the image file still resides on your disk - and then can be found (and removed) here. Simply click on the _Delete_ button.

##### Database entries
OK - we got that with the files. But what (and how) can be orphaned in the database? Some entries have certain relations: Staff members are associated with movies, movies belong to their respective owners, and so on. Though the application takes care for these relations, and e.g. deletes staff members when you delete the last movie they are associated to, there may be situations where an orphan is left (in old versions, this happened e.g. when you replaced a staff member in a movies record). So just in case, here you have the possibility to clean them up. Or at least to see if there are any - and report a bug when you are sure it is the applications fault…


### TranslationManagement
[![Language selection](https://i.imgur.com/ois27Iom.png)](https://i.imgur.com/ois27Io.png)
[![Edit translations](https://i.imgur.com/P1EbwQlm.png)](https://i.imgur.com/P1EbwQl.png)  
<sup>Translation management: select the language to manage, edit translations</sup>

_phpVideoPro_ not only supports multiple users, but also can support multiple languages - so you can localize the application if needed. Each user can select the language (s)he likes in his/her preferences. Some languages are already shipped with the application, so you can install them on the [Configuration](#adminconfiguration) screen. Others are not yet available, and we wait for you to provide them for the next version. So whether your language is completely missing, misses some phrases or needs some corrections, you can do so from inside of _phpVideoPro._

The first screen after selecting _Edit Translations_ from the _Admin_ menu lets you chose the target language you want to edit the translations for. Not only installed languages are shown here, since it may be you want to create a complete new language file. If the language you selected was already installed, existing translations will be loaded when you submit this initial form.

So the following screens allow you to edit the translations for the language selected. For each term, the table shows you the (internal) translation code used by the application to identify the term together with the original translation and, if available, a comment describing what is meant (e.g. in which context it is used). And of course there is one editable field per term to allow you defining the (new) translation for your language.

A few more elements of this form may be worth mentioning. One is the "Shortkey Bar" at the top of the table, which lets you jump to the page starting with the clicked letter. Very useful if you e.g. create translations for a language not yet supported by _phpVideoPro:_ Since there are many phrases needed, you probably won't do them all in one run. Just remember where you stopped, and the shortkeys let you jump to the desired page - or at least close to it.

The other elements you will find at the bottom: First this is one _Update_ button to save your changes (which you should always do before switching to another page), and second a link to _Save target translations to a file_. The latter one also is very important: We would really appreciate if you send us the resulting file, so we may include it with future versions of _phpVideoPro._

The other navigation elements are self explaining: Arrows to move one page forward or backward, and the same to move to the first resp. last page.

A last word on the translations: Terms which are exactly the same in your target language as they are in the fallback-language (English) you must not translate - they will be taken from there. By not translating them you keep the database smaller and thus faster - and the application needs to load less data, which again speeds it up.


### ManageTechData
[![Manage Categories](https://i.imgur.com/ztI1Xwpm.png)](https://i.imgur.com/ztI1Xwp.png)
[![Manage technical data for movies](https://i.imgur.com/q0Gv4WPm.png)](https://i.imgur.com/q0Gv4WP.png)
[![Manage media types](https://i.imgur.com/OWjvl07m.png)](https://i.imgur.com/OWjvl07.png)
[![Manage printers](https://i.imgur.com/gMIbJzZm.png)](https://i.imgur.com/gMIbJzZ.png)  
<sup>Manage categories, technical movie data, media types and printer settings</sup>

#### Categories
To manage available categories, select _Administrate Categories_ from the _Admin_ menu. This will present you a list of known categories as shown in the screenshot. For each categorie you can modify the handle (which you normally should not do) as well as its name (which is better done via the [Translation Management](#translationmanagement). If the category is currently not used, you can make it invisible (i.e. it is not shown in the list when editing a movie entry).

It is also possible to delete a category. If there are movies referring to the category you intend to delete, you will get an information telling you how many movies are doing so - and the category will not be deleted. For now, you will first have to check up those movies and unassign the category before you can delete it. To identify the movies in question, you can use the [MovieSearch](UserManual#moviesearch) function.

The last row in this table contains an empty set. This is intended to (optionally) add a new category to the list.

#### Movie Technical Data
Selecting _Edit Movie technical data_ from the _Admin_ menu brings you to this screen. Here you can setup technical details to be associated with your movies, like screen, color and audio formats, as well as languages you want to be presented to chose from for the audio and subtitle tracks and available media types you use to store your movies on.

Nothing can be directly edited on that screen - but using the trashcan icon, you can directly delete single items. To modify existing sets, just click on theedit icon - or click the _Add entry_ link to add a new set. The opening page lets you define a name and a short name to be associated.

Clicking on the link named _Edit availibity of languages for audio and subtitle_ will present you with a table of all languages. Here you can neither delete nor add a language - but you can define whether it should be displayed for audio resp. subtitle when editing a movie entry. You should for sure limit the amount of entries enabled - the larger their number, the harder they are to select for the resp. track (and the shorter the easier).

#### Media types
Here you can define more details to the media types setup in the previous section. You reach this screen via the _Admin_ menus _Edit Disk Types_ item. Consider a disk type to be a "more specific media type": So e.g. a VCD can be rewritable (or not), and even this in different formats (+R,+RW,-R,-RW). Similar things apply to DVDs (writable, rewritable, Dual Layer). Moreover they can have different sizes, and support different features (Long play modi for VHS tapes, Region codes for DVDs) - all this is to be defined here. Later on, when editing your movie entries, you can select from these entries to specify very precisely.

You already know the trashcan icon and what it is for: Clicking on it removes the associated entry - after making sure you really want to do so. The empty line at the end of the table again is for adding a new entry.

#### Printers
Via _Admin › Edit Printers_ you find the page described here. This is not about installing and configuring drivers, since phpVideoPro is not accessing the printers itself - but rather generates PostScript code to be printed. But in order to position the labels correctly on the corresponding sheets, it needs to know the borders the printer uses. This is what you configure on thispage.

Names are hollow words here, so if you find another printer configured here having the values already set correctly, feel free to modify the name to reflect that fact. Otherwise you have to find out the correct values, maybe by trial-and-error: Simply print a logo on normal paper (which is as thin as possible), and put the result on top of a sheet to see whether it overlaps correctly, scale the difference, and adjust the values here correspondingly. Once there is no longer a difference, your printer is configured correctly with phpVideoPro.


### ManagePSLabels
The PSLabel templates are used for the label printing and organized in LabelPacks. To manage them, select _Edit PSLabel Templates_ from the _Admin_ menu. The page this will lead you to (see screenshot) will give you an overview on LabelPacks installed and, after clicking the _Check for Updates_ link at the end of the table, also about updates as well as new/additional LabelPacks available on the projects server.

Moreover it lets you perform some actions on each LabelPack: Display information (including a "contact sheet" image to see how the contained labels look like), edit the contents, and install/deinstall the LabelPack.

[![Edit LabelPacks](https://i.imgur.com/aDljni5m.png)](https://i.imgur.com/aDljni5.png)
[![Edit PSLabel templates](https://i.imgur.com/w65Y20om.png)](https://i.imgur.com/w65Y20o.png)
[![Install/Remove LabelPacks](https://i.imgur.com/rjeKvsbm.png)](https://i.imgur.com/rjeKvsb.png)  
<sup>Edit LabelPacks and PSLabel templates, install or remove LabelPacks</sup>

#### Edit LabelPack contents
Clicking on the edit icon next to a LabelPack on the screen shown with previous paragraph, you can view (and modify) the contents of that pack - i.e. the single templates. Again you can use the trashcan to delete a template you don't like, or click the edit icon to show/modify details as name, size and type. The files used you will only need to edit when creating your own LabelPack - same applies to the sizes.

Adding new entries is not intended here. Creating LabelPacks is described in the integrated help system of the application.

#### (De)Install LabelPacks
Clicking the actions icon on the main screen will open a new window, which will display available actions for the selected LanguagePack. Which options are available depends on your setup and whether the selected LabelPack is already installed. There will be always an option to download the latest available revision. If you already downloaded the pack and unpacked it into the `pslabels/` subdirectory of your _phpVideoPro_ installation, you will also be able to install that revision (i.e. to register its files with the database). If the LabelPack was already installed, you will also find the option to uninstall it (i.e. unregister from the database).

If the `pslabels/` directory is writable for the web server, there will be two more options: You can download the LabelPack directly to your server and have it installed automatically, plus, you can deinstall (unregister) it and have the application also deleting the files belonging to the LabelPack.


### AdminConfiguration
This is where you configure the application defaults for new users, as well as the settings not to be changed by "normal" users: Selecting the item _Configuration_ from the _Admin_ menu brings you here.

[![Configuration screen](https://i.imgur.com/mxL3LK4m.png)](https://i.imgur.com/mxL3LK4.png)  
<sup>Configuration screen in admin mode</sup>

The configuration screen consists of multiple sections - all available options are grouped by the area they belong to. At the right end of each section header you find a small help icon: A click on it will open a new window explaining what is to be configured here (context help). To give you a raw idea about the flexibility of _phpVideoPro_ in terms of configuration, here comes an overview - for the details, please refer to the help pages just mentioned:

 * *Language Settings:* Install/Update/Remove translations, and select the default language for the application
 * *Movies and Media:* Set defaults for the sound and video formats used, as well as details for your media
 * *Cookies:* Cookie details as whether to use them plus their expiry time, and session timeouts
 * *IMDB:* Detailed setup for retrieving movie data from the IMDB sites, as site(s) to use, cache settings, and what data to use by default
 * *User Backups:* If and how "normal users" may maintain backups of their own data
 * *General:* Settings not fitting in any other category, as printer settings, HTML header settings, template settings, etc.

#### Language Settings
_phpVideoPro_ already comes with support for different languages. But the corresponding data (with the exception of English) will not be automatically installed into the database, but are provided as `*.sql` files in the `setup/` directory. So it is the task of the administrator to decide which language(s) should be available in the application, and which should be used by default.

Not all localizations are complete. The developer himself keeps track of the English and German ones, so these should usually be up-to-date. If someone decides for an "incomplete" localization, missing terms will be substituted from the English file.

In this section you find the following settings:

| **Setting** | **Comment** |
|-----------|-----------|
|*Scan for new language files*|Tells phpVideoPro to check the `setup/` directory for new language files available, and to update their availability in the database|
|*Install additional language*|Makes this language/localization available to the users. The drop-down box only shows the languages marked available in the database, so you might need to check the previous entry first.|
|*Refresh language*|Especially interesting after an update (where it is performed automatically for the English language), or when you've got an updated language file from other sources. For the here selected language, first all translations will be purged from the database, and then replaced by the terms from the corresponding file.|
|*Delete language*|Removes all corresponding localizations from the translation table.|
|*Primary language*|This language will be set as _Default_ for "new visitors" - they of course can change this for their sessions then.|

#### Movies and Media
You are right if you now expect settings concerning movies and media. In the following table, the _User_ column specifies whether a setting can be overridden on the users preferences page:

| **Setting** | **Comment** | **User** |
|-----------|-----------|--------|
|*Editable Media*|Being a relict of past times, this was intended to be used for remaining free space on VHS tapes.|No|
|*Remove empty media*|Another relict: When you "deleted" the last movie from a tape, you probably wanted to reuse the tape. Today this usually means you gave away the medium, and thus want to activate this function.|No|
|*Default for Label Info*|When talking about relicts... To also make use of the last few meters of your tapes, you might have decided to record some video clips from MTV. But including them on the tape label would render that unusable. That's why one may decide to not include certain records here. But today, I'd recommend to enable this feature.|Yes|
|*Default Sound format*|Here preferences may differ: recordings from TV are still mostly in Stereo, while bought DVDs are more likely to use Dolby 5.1. Preselecting the right format may ease data collection later on.|Yes|
|*Default Color format*|The same - just that here _Color_ will be the right selection in almost all cases - except for fans collecting only ancient movies…|Yes|
|*Default Screen format*|Today mostly 16:9 - you don't even get notebooks with other screens…|Yes|
|*Default Video norm*|Country specific. Except for the US (_NTSC_), you probably will chose _PAL_ here.|Yes|
|*Default Audio language*|The most expected audio language for new records.|Yes|

#### Cookies
| **Setting** | **Comment** |
|-----------|-----------|
|*Enable Cookies*|Shall phpVideoPro use cookies to safe user preferences? If this is deactivated, they will be stored in the database instead.|
|*Lifetime*|How long cookies shall be valid (they will be removed once they become invalid). _Session_ is a special case where they are removed as soon as the user closes the browser.|
|*Inaktivity Timeout*|A security setting: If some logged-in user is inactive for a longer interval, the session will be invalidated and the user needs to login again.|

#### IMDB
The IMDB settings only have an effect if the IMDB API is installed along. The "User" column again tells whether a setting can be overridden by user preferences:

| **Setting** | **Comment** | **User** |
|-----------|-----------|--------|
|*IMDB Site*|There are a couple of localized IMDB Sites around, offering the advantage to search for the localized movie title. Chose the best matching one here.|Yes|
|*Alternative IMDB Site*|Disadvantage of the localized sites is they only localized the interface (not the content), which makes it hard to parse by the API. The added value of teaching the API all those localizations does not at all correspond to the work needed for that - so the API instead requires an English site for this, which is to be specified here.|Yes|
|*MoviePilot Site to use*|[MoviePilot](http://www.moviepilot.com/) offers an alternative to the [IMDB](https://www.imdb.com/) sites mentioned above, with two big advantages: a well supported API to its data, and content only bound by the [Creative Commons](http://en.wikipedia.de/wiki/Creative_Commons) license. Using it instead of IMDB keeps you free from eventual licensing trouble - but you can also use it in conjunction with it, as will be shown below. Content is served in multiple languages - by chosing a site here, you decide for its language. Access to the Moviepilot API requires the second generation of IMDBPHP to be available in your servers PHP `include_path`. **NOTE:** Support for MoviePilot is gone as access is no longer granted.|Yes|
|*Fallback for content missing at MoviePilot*|As the site and its service is much younger, it cannot (yet) compete with the amount of data served at the IMDB. This not only concerns the amount of movies, but also available fields. The former issue will be discussed below - but for the latter the API allows you to complement those data from the IMDB. However, it's fully up to you if and to what degree you want this done: switch it off completely with the `NO_ACCESS` level, limit it to "uncritical" data (such as parental guide ages) using `BASIC_ACCESS` - or even get as much as possible with `FULL_ACCESS`.|Yes|
|*MoviePilot API-key*|Using the Moviepilot API requires an API key, which can be specified in the IMDBPHP2 config or here. If defined in both places, the latter has precedence. A key can be ordered free at charge from api(at)moviepilot(dot)de - and its purpose is not to collect user data, but to protect the servers from apps going nuts (and in case inform their owners).|No|
|*Which movie site to use*|With IMDB being most complete (but having possible copyright threads), and Moviepilot serving CC content (but not being that complete) - you've got the choice. Either you decide for one of them - or you combine both. In the latter case, _phpVideoPro_ first tries to get movie information from Moviepilot - and then adds up information from IMDB. Other than with above mentioned fallback, if a movie is not listed at Moviepilot you will at get all information from IMDB (if it was found there).|Yes|
|*Data to transfer*|Default for the Checkboxes on the IMDB Search result page|Yes|
|*AutoClose search window*|When the data has been transfered to the main window, the search window is no longer needed but can be closed. Disabling that is only needed for debugging purposes.|Yes|
|*Enable IMDB Cache*|A Cache is only useful if the same data are retrieved more than one time. If the installation targets a single user, this usually is not the case. But if you have multiple users, it can speed up things a lot.|No|
|*Purge IMDB Cache*|How long to keep data cached. Older files then will be automatically removed when the cache is accessed.|No|
|*Cache directory*|If caching is enabled, the files will be stored at this place - and the web server process requires read and write permission to the specified directory.|No|
|*Use Cache for new requests*|Well, that's what the cache is for, right? Everything else is for debugging and test purposes.|No|

#### User Backups
_phpVideoPro_ includes an own backup mechanism (as described for the admins interface in chapter [Backups](#Backups) separately). But since v0.9.5, not only the admin can manage backups - in a restricted way, the users also can do this for their own data, if the configuration permits. The corresponding items then appear in the _Edit_ menu:

| **Setting** | **Comment** |
|-----------|-----------|
|*Download Backups*|Permit "normal users" to download backups of their own records. To do so, they additionally require the _Browse_ permission.|
|*Create on the Server*|Permit "normal users" to store backups of their own records in the servers configured backup directory. Additionally to the _Browse_ permission for the user, the backup directory (configured in the `inc/config.inc` file) must be read- and writable by the web server process.|
|*Restore Backups*|To restore the records of their own backup files (which also can be created by the admin, but must be stored in the configured backup directory) the user additionally requires the permissions to browse, add, and delete records.|
|*Backup Count*|How many backup files per user should be kept on the server. If this amount has been reached, the oldest backup file will be deleted on the next backup attempt made by the user. It will however not be checked when the admin creates that backup via the admin backup page.|

#### General
This section contains everything not fitting in the other places. The "User" column again shows whether a setting can be overridden by user preferences:

| **Setting** | **Comment** | **User** |
|-----------|-----------|--------|
|*Template Set*|To adjust the look-and-feel, phpVideoPro offers different template sets (see also [CustomizingManual](./CustomizingManual/CreateTemplateSet) for the creation of your own template sets). Here you define the default for new visitors/users.|Yes|
|*Editor*|For text areas (especially the comments on movies) a WYSIWYG editor can be used. One man's meat is another man's poison, so you can define whether it shall be used by default, or just on demand.|Yes|
|*Bubble-Help*|Display some hints when the mouse is moved over certain places. Again a two-edged sword, so we leave it to you to enable it or not.|Yes|
|*Printer*|Refers to the PostScript output for labels (see also [Printing](./UserManual/Printing) in the UserManual, or [PSLabel Management](#ManagePSLabels) in the administrators manual). In order to place them accurately, we need to know the printers borders. If your printer is not listed here, first try one of the others. If you find no matching printer, you have to create a new entry (see the corresponding item in the admin menu).|Yes|
|*Browser/Proxy Cache*|Here you can define whether phpVideoPros pages may be cached by browsers/proxies. Dynamic pages (like these) tend to change, so if you are just reworking all your entries, better forbid them to be cached until you're done.|No|
|*HTTP Authentication*|This is only interesting for integration of phpVideoPro into a site already is protected by _HTTP Basic Auth_. phpVideoPro then tries to use that realm, which requires the user information to be the same on both ends: Changing the password on one end thus requires it to be changed on the other end as well. If you don't need this functionality, disable it.|No|
|*Display limit*|Limit displayed lists to this number of entries. If you got many records, you will praise me for this :) Of course you can skip through the pages to see all entries.|Yes|
|*Lines per page*|Other than the previous point, this refers to the page breaks for ASCII lists to be printed, as you find them in the _Print_ menu.|Yes|
|*Date format*|For the date displayed in lists.|Yes|
|*Site Info*|Here the administrator can affect the title of the browser window: `phpVideoPro vx.x.x @ <site info> [pagename]`|No|


### FilterDefaults
The filter settings are described in detail in the [UserManual](UserManual#filter). The screen looks exactly the same - only difference is that what the admin sets up is the default pre-setting for new users/visitors and stored into the database, while the users variant is their personal one and usually stored in their cookies.
