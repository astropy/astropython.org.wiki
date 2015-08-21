**The top level of the project houses 3 folders**  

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

The folders present are 



 

***

For any problems , StackExchange and Django-Docs are your best friends

Ref :https://www.djangoproject.com/