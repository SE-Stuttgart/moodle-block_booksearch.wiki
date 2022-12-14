# $KIB^3$ Moodle Plugin: Slide Finder #


The plugin was developed to provide a search field for text search in Moodle books with image-based slides. The plugin requires that a PDF of (almost) the same name is present in the same course section. The pages of the PDF need to correspond 1-1 to the pages in the book. Names of book and PDF need to be identical, except for text specified in brackets inside their names.

The plugin searches all PDFs for the text and then displays the search results as a list of links. Clicking on a link shows the respective page with the corresponding number inside the book.


# How to use

## Prepare data for search as a teacher

In order for books and PDF files to be searchable via the slidefinder, a few requirements must be met. The PDF and the book must be in the same section and the name must not differ except for text within () or [].

![ENSection](https://user-images.githubusercontent.com/29026528/207662215-8f39e383-b249-48e0-8db4-b68e1a2d1e7c.png)

## Search data as student
### Add a block
First activate the "Edit mode", the switch is located in the course view as well as on your dashboard, top right.

![ENEditMode](https://user-images.githubusercontent.com/29026528/207662351-020e9c98-cc6a-43b7-8712-e8496d2cfff4.png)

Next, open the "block drawer" by clicking on the marked button.

![ENBlockDrawer](https://user-images.githubusercontent.com/29026528/207662421-dc3d0679-6981-4141-bcce-a67ebd4fa406.png)

In the block drawer, click on "Add a block" and select "Slide Finder".

![ENNewBlock](https://user-images.githubusercontent.com/29026528/207662488-05f776b2-2c77-44a0-910b-cfc9e71998e2.png)

You can now exit "Edit mode" again.

### Use block
To use the block, open the "block drawer" in the course view or your dashboard. In the course view you can use the search function immediately, in the dashboard you first have to select a course you want to search via a dropdown menu.

![ENBlockCourse](https://user-images.githubusercontent.com/29026528/207662552-e89cee65-6f50-4ca8-88c5-d6f3b3281fcc.png)
![ENBlockDashboardRaw](https://user-images.githubusercontent.com/29026528/207662707-b52df99d-0431-4f32-9597-e30b980e4331.png)
![ENBlockDashboardCourse](https://user-images.githubusercontent.com/29026528/207662760-f52ae9cf-f548-4fea-bd14-74cd9940fe2c.png)

Now you can get started and enter any terms in the search field. The result is displayed immediately and updates automatically. Results contain the name of the book/pdf, a link to the chapter and a small excerpt from the passage found.

![ENBlockSearch](https://user-images.githubusercontent.com/29026528/207662990-63f777e4-7e42-443e-b40e-bc4aa7519c59.png)

## Using data via web service
### Configuring the web service
To configure the web service, follow the instructions under *Site administration* > *Server* > *Web services* > *Overview*.

![ENWebService](https://user-images.githubusercontent.com/29026528/207663078-8d301564-94c7-43ba-8188-62c8f354fcd7.png)

### Using the web service
A request to the web service is made by a GET request to the following URL:

> http://<span style="color:red">YourMoodleDomain</span>/webservice/rest/server.php?wstoken=<span style="color:red">User-token</span>&wsfunction=block_slidefinder_get_searched_locations&moodlewsrestformat=json&search_string=<span style="color:red">Search</span>&course_id=<span style="color:red">Course-ID</span>&context_length=<span style="color:red">Excerpt-length</span>


- YourMoodleDomain: Domain of your Moodle installation (core URL).
- User-token: User token created by Moodle during the web service configuration (previous step).
- Search: The word/letter string/phrase to search for.
- Course-ID: ID of the course to search in.
- Excerpt-length: The number of words to return as a context snippet.

# Usage and API configuration

### Type: Block
Add a block to either your dashboard or a course.

### Course Selection
If you are on your dashboard, you will have to first select the course you want to search in (this will trigger a site reload) using a dropdown menu.

### Search
You can use the input field to search for a text snippet you want to see results for. The results will get updated automatically.

### Results
The results will be displayed in the block just below the search bar and will update automatically.
They are ordered under PDF/Book source and link to the respective book chapter.

## Web Service

To configure the web service, follow the instructions on _Site Administration > Server > Web services > Overview_ to register the web service and set the right for a specified user to use it.
This involves the following steps:
1. Enable web services
2. Enable protocols: Her, enable the REST protocol if not already enabled.
3. Create a specified user
4. Check user capability: The specified user has to have at least the __webservice/rest:use__ capability.
5. Select a service: Add the "Slide Finder" to custom services.
6. Add functions: Add the "block_slidefinder_get_searched_locations" function to the "Slide Finder" service.
7. Select a specified user: Add the web services user as an authorised user.
8. Create a token for a user: Create a token for the web services user.

Test it by sending an http GET request to
'http://[yourmoodle]/webservice/rest/server.php?wstoken=[user-token]&wsfunction=block_slidefinder_get_searched_locations&moodlewsrestformat=json&search_string=[search_string]&course_id=[course_id]&context_length=[context_length]'
where
- yourmoodle: domain of your moodle installation (as developer: probably localhost)
- user-token: token received from moodle for a user which is allowed to use the web service
- search_string: the search string which is used to search in moodle books and pdfs
- course_id: the id of the course the string is searched in
- context_length: the number of word before and after each found string



## Installing via uploaded ZIP file ##

1. Log in to your Moodle site as an admin and go to _Site administration >
   Plugins > Install plugins_.
2. Upload the ZIP file with the plugin code. You should only be prompted to add
   extra details if your plugin type is not automatically detected.
3. Check the plugin validation report and finish the installation.

## Installing manually ##

The plugin can be also installed by putting the contents of this directory to

    {your/moodle/dirroot}/blocks/slidefinder

Afterwards, log in to your Moodle site as an admin and go to _Site administration >
Notifications_ to complete the installation.

Alternatively, you can run

    $ php admin/cli/upgrade.php

to complete the installation from the command line.

## Third-party APIs ##
Slide Finder plug-in relies on [pdfparser](https://github.com/smalot/pdfparser) package to extract data from PDF files. Pdfparser is a standalone PHP package under LGPLv3 license (see above: [thirdpartylibs.xml](https://github.com/SE-Stuttgart/kib3_moodleplugin_slidefinder/blob/main/thirdpartylibs.xml) for more details).

## License ##

2022 Universtity of Stuttgart kasra.habib@iste.uni-stuttgart.de

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <https://www.gnu.org/licenses/>.