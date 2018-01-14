This manual introduces you into the usage of _phpVideoPro._ You will learn about available features and how to use them, and may use the manual as a reference. While the main intention of this manual is to get you started with the application, you will probably better refer to the included (context sensitive) help system on your later daily use of the program.

The following items are covered by this manual:

 * [UserPreferences](#userpreferences): Adjust the settings to your convenience, and permit/limit other users permissions to your movie records
 * [Backups](#backups): How to maintain backups of your records
 * [MovieRecords](#movierecords): Create, edit and delete movie records
 * [Printing](#printing): Print labels and lists
 * [Filter](#filter): Use the filter system to limit listings
 * [MovieSearch](#moviesearch): How to find records you created for your movies
 * [Lists](#lists): What lists are available for viewing/printing

### UserPreferences
The user preferences can be divided into three sections: Preferences regarding the applications configuration, permissions to your records, and your account data:

#### Configuration
In the _Edit_ menu you find an item called _Preferences_ - which is where you define your preferences regarding the applications configuration. Here you can chose your favorite localization from multiple installed languages (as long as the administrator did install any additional languages - otherwise you may ask him whether your favorite is available and that (s)he may install it), and set the default values used for newly created [MovieRecords](#movierecords). You also can define the settings for retrieving data from the IMDB sites you prefer (this feature will also be discussed in the [MovieRecords](#movierecords) section), plus some general settings like which template set to use, how many entries you want at maximum per page when displaying [Lists](#lists), and what label sheet you want to use by default when [Printing](#printing) labels for your media.

Detailed help for the settings and options available you will always find when clicking the help icon on the right hand side of the corresponding section header.

[![User Preferences](https://i.imgur.com/Fwb77VZm.png)](https://i.imgur.com/Fwb77VZ.png)
![Record Permissions](https://i.imgur.com/W4GUFXJ.png)
![Account Data](https://i.imgur.com/80Hfsjz.png)  
<sup>User preferences, Record permissions, Account data</sup>

#### Permissions on your Records
Each user has his own sets of records - of course only if (s)he created some. By default, they only belong to him, and nobody else can access them (except the admin). Selecting the entry _Permissions on your records_ from the _Edit_ menu, you can grant other users the permission to read (see) your [MovieRecords](#movierecords), update and/or delete them, and even to add to your [MovieRecords](#movierecords) (so you might get the one or other record as present). It is completely up to you whom you grant which permissions - and of course you can revoke them at any later time. Changes take effect immediately after you hit the _Update_ button.

#### Account Data
In the upper right corner of the application screen (or at the right end of the menu bar) you will find your login name. Clicking on it brings you to a screen similar to the screenshot next to this paragraph, where you can edit your account data. As a normal user, you can only change your password here. Having administrative permissions, you also can change your (and other users - but for this better see the [AdminManual](AdminManual)) login name and access permissions.


### Backups
If the administrator permitted these operations, you can maintain backups of your records - if the admin did not decide to do so, you are not in charge of. Hence it is possible that one, some, or all of the following functions are not available to you. If you want them, ask the administrator.

#### Creating backups
If the admin permitted it, you will find the backup links in _Edit › Backup_. To create backups, you may have one or two options available: Create a backup for download, or let it be stored on the server. Both may have their advantages and disadvantages: If you can download the backup, you could decide to setup your own installation of phpVideoPro and restore the backup here - but in order to restore it on the original server, you probably need to ask the administrator to do so, and provide the downloaded file. If the backup is stored on the server, it is automatically available for recovery when needed. So if you have both options available, it is your decision which one to use.

#### Restoring data
phpVideoPro gives no upload facility, and probably won't ever. So if you've got your backup file downloaded, you need to send it to the administrator and ask for a restore.

If you are so lucky that the administrator provided you with both, storing your backups on the server and restoring from them yourself, you will find the corresponding entry again in the menu _Edit › Backup_. In case you already created multiple backups, you may wonder where they have gone to. Don't worry, they are all there on the server (up to the limit the administrator configured), but your restore will always be made from the latest backup you created. If you need a previous backup to be restored, you again have to ask the administrator, who can do it.


### MovieRecords
#### Creating a new record
[![New DVD entry](https://i.imgur.com/8u7keoLm.png)](https://i.imgur.com/8u7keoL.png)  
<sup>Creating a new DVD record (click for larger image)</sup>

To add a new movie record to your database, you open the _Edit_ menu and select the submenu _New_. Here you find an entry for all media types configured with the application, and chose the correct one - e.g. _DVD_ if the movie was recorded to/bought on DVD. The application checks for the highest media number in the database, and then presents you with a dialog to either accept the next media number available or specify a different one. The media number consists of two parts: What is presented here is the number of the medium, e.g DVD number 299. Movies on this medium will be numbered from 1 up, so the first one would be _DVD 299-01_, the second _DVD 299-02_ and so on. So for the second mo
vie on the same medium you would manually specify the number presented in the dialog.

Once the dialog is closed, a screen is loaded similar to the one in the screenshot. Here you can specify the details you wish to keep along. You can do so manually - or let _phpVideoPro_ retrieve the data from the IMDB servers:

##### Using the MDB
[![IMDB Search](https://i.imgur.com/6XByU09m.png)](https://i.imgur.com/6XByU09.png)
[![IMDB Search Results](https://i.imgur.com/OHe0tVBm.png)](https://i.imgur.com/OHe0tVB.png)
[![IMDB Search Result Details](https://i.imgur.com/i8jvQiFm.png)](https://i.imgur.com/i8jvQiF.png)  
<sup>IMDB Search, Search result and Search result details (click images for larger variants)</sup>

Clicking the _IMDB_ icon next to the title field will open the MDB search window (see screenshot), which will help you locating the required entry. If you already know the IMDBID of the movie, you can enter it in the corresponding field, hit the corresponding _Submit_ button, and directly come to the details page. But usually you don't know the IMDBID in advance, so you will enter the movie name (or a part of it) into the title field, select whether it is an episode or a movie, and hit the other _Submit_ button.

This will bring you to the search results page - which may take a couple of seconds, since the IMDB server needs to be queried in the background. In case of a direct hit, again you will directly go to the details page - but these cases are rare. On the search results page, the hits are presented best match first. You can again click the _IMDB_ icon to first visit the corresponding IMDB page for investigation. Click on the name of the movie you want to retrieve data for to get to the details page.

It will again take some seconds until all the movie details have been retrieved from the MDB site(s) you configured, and finally you are presented with all of them to select which data you wish to use (see screenshot). Depending on how you did setup your [MDB preferences](#userpreferences), some or all details are already checked for transfer to the main window. You can change the check boxes for which fields contents should be transfered, as well as edit some of the contents: Select a different movie title from the alternative titles available, select the PG valid for your country, change the runtime, rating and categories, select other staff members than preselected, and edit the movie description. When you are done, click on the button labeled _Transfer data to edit screen_, and the selected data will be transfered and, optionally, the MDB search window will close automatically.

##### Media Data
Now you only have to fill the missing data - again, some preselections are already done based on your preferences (audio format, etc.), and the aquiration date is preset by the current date. Change the values as required, and finally hit the _Create_ button. Once the form is submitted, you can e.g. change the technical data (media type and the like) by clicking on the corresponding fields, or hit the _Edit_ button for other details. Clicking the movie title or the names of staff members will bring you to the corresponding IMDB page.

##### Comments and formatting
While all fields only except normal text (and no formatting), some formatting can be used in the comments field. Having retrieved (and added) an image from the IMDB site, you already see an example of how images can be included. There are more "macros" available e.g. for embedding URL links, selected HTML tags are also permitted. For details, simply use the integrated help system by either clicking the help icon in the title bar, or opening the help menu and select from there.

Starting with v0.9.4, the comments field includes a WYSIWYG editor to help you with the most common formattings. You can manually switch between this editor and the plain text area using the radio buttons next to it, while the initial state can be defined in your [preferences](userpreferences).

#### Edit/Delete/Move records
![Moving records](https://i.imgur.com/c8fBB3V.png)

Deleting a movie record is obviously done by clicking the _Delete_ button. You will be asked to approve this, though. You also can edit the details again by clicking on the _Edit_ button. And you can even move a record - e.g. when you copied the movie from a VHS tape to DVD, or bought the DVD and threw away the old tape. To do so, simply click on the media number, and you are presented with a form for this task. The first drop-down shows you the highest media numbers recorded so far for each media type, so you can check which would be the next. You probably don't want to change the original number, since this identifies the record to copy/move. Specify the new media type and number, and then click the _Copy_ or _Change_ buttons depending on the intended action.
