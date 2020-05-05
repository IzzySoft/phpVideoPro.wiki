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

[<img src='images/user_config.png' width='230' alt='User Preferences'>](images/user_config.png)
[<img src='https://i.imgur.com/W4GUFXJ.png' width='230' alt='Record Permissions'>](https://i.imgur.com/W4GUFXJ.png)
[<img src='https://i.imgur.com/80Hfsjz.png' width='230' alt='Account Data'>](https://i.imgur.com/80Hfsjz.png)  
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
[<img src='https://i.imgur.com/6XByU09m.png' width='220' alt='IMDB Search'>](https://i.imgur.com/6XByU09.png)
[<img src='images/imdb_searchresults.png' width='220' alt='IMDB Search Results'>](images/imdb_searchresults.png)
[<img src='images/mdb_searchresultdetails.png' width='220' alt='IMDB Search Result Details'>](images/mdb_searchresultdetails.png)  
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


### Printing Labels and Lists
With _phpVideoPro_ you also can print labels for your media as well as lists of your movies. There are different systems available, as we will show here:

#### PSLabels
![Printing PS labels](https://i.imgur.com/q58jCFE.png)

The preferred label printing system is based on Postscript. This is not a problem on Linux systems, since the printing engine used there also uses Postscript. However, on Windows computers you need to additionally install Ghostscript to use PSLabels. Since Ghostscript is available for free, this should not be a problem either.

The dialog for printing can be called via the _Labels (PS)_ item of the _Print_ menu. First you have to select the label sheets you are using (there are label sheets available from different vendors, like Memorex or Data Becker, having different designs) and, depending on their design, you will be brought to a form with the corresponding fields (see screenshot).

Here you enter the information for which media you want to print labels. Leaving the number field empty will not print a label on the corresponding position of the sheet. Next to the media information, you have the possibility to select the label template. You have the option to show all available templates, or the templates belonging to a selected [LabelPack](./LabelPacks). Once you selected a template, a preview of the (empty) label will be displayed along, so you can see how it would look like.

#### GDLabels
Other than the PSLabels, the former variant still integrated with phpVideoPro uses PHPs GD Library to create labels. Development of this engine was already stopped some years ago, but we decided to still have this option in our application for those users who cannot use Postscript. GDLabels are still limited to VHS tapes, since nobody ever provided any labels for other media. You can reach this label system via the _Labels_ item of the _Print_ menu.

#### Lists
Printing lists uses neither of the two printing engines mentioned above - but rather generates the lists and leaves the printing to another application of your choice. Though it is listed in the _Print_ menu (as item _Lists_), it is not printing them.

Lists can be generated in three different formats: Plain ASCII, HTML and CSV. The latter can be imported to e.g. Excel, OpenOffice Calc or StarCalc and formatted there, as it simply delivers the sorted data as the first option (ASCII) does. The HTML format has its optical enhancements here, and can as well be imported to e.g. StarWriter or Word for (optional formatting enhancements and) printing. Of course you could also print directly from your browser - but this is not that convenient for lists with many pages.

So what lists you can generate? First there are the media lists either sorted by media numbers, alphabetically by movie names, or grouped by categories. Moreover you can print lists of your staff members (either actors, directors or composers) sorted alphabetically, having the associated movies named along.


### Filter
[<img src='images/filter_movies.png' width='350' alt='Filtering movies'>](images/filter_movies.png)

Using filter is an easy way to limit [lists](#lists) to only display content of interest. Given relatively global criteria (in opposition to relatively precise criteria using the [MovieSearch](#moviesearch)), you can use it to e.g. suppress things you don't want to have in the lists generally when browsing - e.g. "switch off" all your old VHS tapes, or only list your favorite categories by default. As with the [MovieSearch](./UserManual/MovieSearch), selecting multiple criteria will result in only those movies being shown in the list that match all of them. However, no movie record will be skipped using the forward/backward buttons in the detail view.

There are two corresponding entries in the _Filter_ menu: _Unset Filter_ will reset the filter before showing the form, while _Set Filter_ will leave the currently set filter untouched so you can modify them.


### MovieSearch
So your friends are there, and you want to watch a movie. You are known to have a good selection of titles at home, and a well equipped home theater - that's why everybody is here. But which movie you want to watch? Finding the right one is easy with _phpVideoPro!_

[<img src='images/movie_search.png' width='350' alt='Search for a movie in your database'>](images/movie_search.png)  
<sup>Search for a movie in your database</sup>

Just click on the search icon in the title bar (or select _MovieSearch_ from the _Edit_ menu) will open the search page - and you have plenty of options. If you already know what movie you want to watch, but don't remember on what medium it is - simply enter the name in the title field. Or you don't know yet - but you know the genre, say you want to watch an action movie: Check the categories you want to list movies for. Or enter your favorite actor or director in the staff field (and select whether you are looking for an actor, director or what). You even can give a range of ratings, or limit the search to a specified media type and/or language. Specifying multiple items will combine them and search for movies matching all the criteria specified.

As a result, you are presented with a [list](#lists) of movies to select from. Check out where the corresponding media is, lean back, and enjoy the evening!


### Lists
[![Browse lists](https://i.imgur.com/siIh95Mm.png)](https://i.imgur.com/siIh95M.png)

The _View_ menu offers different lists to let you browse your collection. You can display it by movie names (see screenshot), by actors, directors or composers. All these lists have at least three things in common: They let you directly jump to movie details by clicking the movies media number, you can go to the first, last, previous and next pages using the arrows at the top and bottom of the list, and they respect the [filter](#filter) you defined. How many entries you will find per page is defined in your [preferences](#userpreferences). Next to the more specific [MovieSearch](#moviesearch), this is a convenient way to browse your ever growing collection.
