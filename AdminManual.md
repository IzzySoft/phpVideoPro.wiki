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

### ManagePSLabels

### AdminConfiguration

### FilterDefaults
