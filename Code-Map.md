The top level of the project houses 3 folders

`astropython` contains the source files of our project  
`ported_data` contains the data from the old AstroPython application  in HTML and Plain text JSON format  
`static` contains our static files (front end JavaScript,CSS , Images,etc ) .However it does not contain any HTML templates  

***
Inside our source files, we have the following scripts,

`backup.py` backs up the entire application's data in JSON format in a new folder called `backup` in the top level directory. However , as user data is associated by OAuth, they are not stored.  

`restore.py` restores the data from backup  files into our main database. They need to be moderated however to be visible.

`populate.py` sets up the initial database with all its organization structure and pages and also restores the content of ported_data to the application

`update_feeds.py` runs the feed aggregator at regular intervals

`update_tags.py` is a work in progress to add the tag cloud feature to the application

`manage.py` is our default Django Management file

The folders present are,

`main` houses the "core" of our application. Most of the "Django-backend-stuff" you would expect is here. More description about each file and sub-folder in it is given later.

`moderation` is a custom moderation application used in our website to moderate content and implement User Categories - Trusted , Banned ,etc .Any problems with moderation should be checked with the relevant files in the main app and not here.

`templates` houses all the HTML Django Templates that we use with our web application. Any changes you want to make on the HTML front end side, this is the folder to look into. (CSS changes should be under the appropriate CSS files in `static` folder in the top level.)

`colorfield`  is a custom app that adds a "color picker" as a colomn to our Database. It allows us to define a model field of type "color"


***

The main folder is our core backend , the functionality of each file within it are -

`__init__.py`  : Code visible only to Pure Bloodlines, Muggles Beware !

`admin.py` : Register your models here, so that they may appear in our admin panel.

`feeds.py` : Syndication script to generate RSS and ATOM Feeds for our website

`forms.py` : All forms used in our website are generated here . Use of Dynamic Forms to generate different forms based on a common template and the model passed.

`managers.py` : No vacancy for managers currently . Try someplace else ?  
Used to create custom model managers. Check Django Docs for more !

`models.py` : Hosts all the models for our Database. It also had code for registering the voting system and adding each instance to our search index

`moderator.py` : Registering and defining rules for moderation of model instances

`signals.py` : Signals that get triggered everytime an event is fired. Hosts code for sending mails post-moderation

`tests.py` : Test code to be hosted here , whenever we add formal testing !

`urls.py` : All the URLs that work on our site are connected here

`utilities.py` : A lot of custom methods/functions that we have used in our application. Encountered an unknown function anywhere? High chance its code maybe here !

`views.py` : All  the background computation hosted here. Everything that happens between calling a URL and generating the template happens here !

`templatetags/custom_tags.py` : A few custom-made functions that we have used in our templates , because Django does not allow computation in templates and we were too lazy to try out Jinja Engine.


***

Enough about the back-end, time for some front end goodness.  

Inside the `templates folder`,

`403.html/404.html/500.html` are the HTML Templates to display in case of server errors. These get disabled when `DEBUG=True` in the Django Settings file!

`all.html` is the template for the "Section Roll" , the page that displays all the articles of a particular type (eg. www.astropython.org/tutorials)

`base.html` is the base template inherited by all other templates. If we want all pages of our application to have a common property, this is an ideal place to put it! 

`complete.html` is the template for displaying a success message to the user, when an article is successfully posted.

`creation.html` is the common template for the article creation as well as completion of unpublished articles

`edit_modal.html` is the modal template which appears on editing an article

`feed_list.html` displays the list of feeds we are aggregating

`footer.html` is the common footer template.

`index.html` is the template for our landing page i.e. our [homepage](www.astropython.org)

`navbar.html` is the template for our common header which houses the logo and navigation menu

`search.html` is the template for displaying search results

`sidebar.html` is the template for a  common sidebar used in the Section Roll above

`single.html` is the template for displaying and editing individual articles.

`timeline.html` hosts the code for displaying the timeline- both section wise timeline and a general timeline

`try_python.html` is a small Trinket module to try out some basic Python. 

`written.html` displays all the posts written by a particular user


***
Important Note : The settings folder is not hosted in this repo , you may personally get the settings info by contacting the developers


Handy Resource :https://www.djangoproject.com/