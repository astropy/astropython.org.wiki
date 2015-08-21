_Estimated Time : ~15 minutes_  

_Console Time Required : 300-500 seconds_

Important Note : The settings folder is not hosted in this repo , you may personally get the settings info by contacting the developers


This document is a 1-stop complete deployment guide for deploying the AstroPython code to the PythonAnywhere Server. Django experience is not necessary for deploying the project


***Step 1 :***  Login/Register at http://pythonanywhere.com

The PythonAnywhere web interface contains a dashboard which in turn provides a series of tabs allowing you to manage your application. The tabs include:

a consoles tab, allowing you to create and interact with Python and Bash console instances;
a files tab, which allows you to upload to and organise files within your disk quota;
a web tab, allowing you to configure settings for your hosted web application;
a schedule tab, allowing you to setup tasks to be executed at particular times; and
a databases tab, which allows you to configure a MySQL instance for your applications should you require it.


***Step 2:*** First, open a Bash console from the PythonAnywhere Consoles tab by clicking the Bash link. When the terminal is ready for you to interact, enter the following commands

``$ source virtualenvwrapper.sh``  
``$ mkvirtualenv astropython``  
This process should take a short while to create, after which you will be presented with a slightly different prompt.  
``(astropython)16:38 ~``  

Note :If you are returning to our console after some time, and loose this prompt, you can then launch into a pre-existing virtual environment with the workon command. To load up the astropython environment, enter:  

``16:48 ~ $ workon astropython``  
Your prompt should then change to indicate you are working within a virtual environment  

``(astropython) 16:49 ~ $`` 



***Step 3:*** Cloning the Github repo into our server

`` git clone https://github.com/astropy/astropython.org.git``  

or 

``git clone https://<YOUR_GITHUB_USERNAME>:<YOUR_GITHUB_PASSWORD>@github.com/astropy/astropython.org.git``  








***Step 4 :***  Install the prerequisites

The prerequisites are present in the requirements.txt file inside the repo , which should now be accessible in the “Files” tab on the dashboard. Inside the files tab,the folder “astropython” contains the cloned repo.

``(astropython) 16:55 ~ $ cd astropython  
(astropython) 16:55 ~/astropython $ pip install -r requirements.txt``  

This installs all the libraries that are required for the environment to work properly.






Step 5 :  Setting up the Database

Before setting up the Database , we need to initialize our MySQL Database from the “Databases” Tab on the Dashboard. 
Create a new database by typing in the desired database name in the “Create a database” section (and pressing “Create” button). Then under the section “Your databases” there should be a database connection called  
 
`` <your_PA_username> $ <the_given _database name>  ``  

Next we should create a password for our Database , by using the “MySQL password” section at the end of the page
Lastly , note the Username for the DB access present in the “Connecting” section near the top of the page (just above Your Databases).

Then head over to the files section , enter astropython ---->astropython-----> astropython directory,i.e.

`` / > home > your_username > astropython > astropython >  astropython ``  

Edit the settings.py file that should be present there. Replace the dictionary called DATABASES (near line 80) with
  
    DATABASES = {  
     'default': {  
        'ENGINE': 'django.db.backends.mysql',  
        'NAME': ' <your_PA_username> $ <the_given _database name>',  
        'USER': '<username in green above > ',
        'PASSWORD': '<your_MySQL_password>',
        'HOST': 'mysql.server',
     }
    }

Press Save and return to the console. Note that the virtual environment is still activated. 
For setting up the database and populating it with our initial data we will use the manage.py present in the astropython/astropython folder 


    (astropython) 16:55 ~/astropython $ cd astropython
    (astropython) 16:55 ~/astropython/astropython $ python manage.py makemigrations
    (astropython) 16:55 ~/astropython/astropython $ python manage.py migrate  
    (astropython) 16:55 ~/astropython/astropython $ python populate.py

* Note : MySQL errors may come in after using “migrate” command, retry another time , if errors occur



Step 6 :Configuring the server and deploying static files (Final step)

On the console, type 
 
    (astropython) 16:55 ~/astropython/astropython $ python manage.py collectstatic

A yes/no prompt should appear . Answer ‘yes’
Our work on the console is over !

Head over to the “Web” Tab from the dashboard. Click on “Add a new web app” present on the left hand side. A pop-up should open. 
---->Click “Next”
---->Select  “Manual configuration (including virtualenvs)” from “Select a Python Framework” .

Note : Do NOT select “Django” in “Select a Python Framework”

---->Select  Python 2.7 next
------>Click “Next” again, till the popup disappears

Now in the “Code Section” , find the WSGI Configuration file .


Click on it and it opens a file with a lot of prewritten content. Remove everything and copy and paste the following code, filling in <contents> wherever pointed  :-

    activate_this = '/home//.virtualenvs/astropython/bin/activate_this.py'``
    execfile(activate_this, dict(__file__=activate_this))
    import os
    import sys
    path = '/home/<your_PA_username>/astropython/astropython/'
    if path not in sys.path:
     sys.path.append(path)
    
    # IMPORTANTLY GO TO THE PROJECT DIR
    os.chdir(path)

    # TELL DJANGO WHERE YOUR SETTINGS MODULE IS LOCATED
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'astropython.settings')
   
    # IMPORT THE DJANGO SETUP - NEW TO 1.7
    import django
    django.setup()
     
    # IMPORT THE DJANGO WSGI HANDLER TO TAKE CARE OF REQUESTS
     import django.core.handlers.wsgi
     application = django.core.handlers.wsgi.WSGIHandler()``

Now Save the File and Head back to the “Web Tab” for the final step !
Toward the bottom of the page , there would be a “Static Files” section . Fill it up as shown :-

Static files:
Files that aren't dynamically generated by your web app, like CSS files and JavaScript, can be served much faster straight off the disk if you specify them here. You need to Reload your web app to activate any changes to your static files.
URL Directory are  

/static/

/static/admin/

 
/static/  

The corresponding URLs are 

/home/your_username/astropython/static/static_files 

/home/your_username/.virtualenvs/astropython/lib/python2.7/site-packages/grappelli/static 

/home/your_username/astropython/static/static_root 



After this , Click on the green button to reload your website and everything should be up and running!
Remember , to approve the posts in the Admin Panel (/admin) (in the moderated objects section) , so that they appear on the  application. 

Also , add in your Email Password and Username in the appropriate settings file to allow email to work


THE END


Important Notes

The initial admin username and password are “admin” and “admin” respectively.
Automatic Git Pulls are not setup for now. More about them later !
However git pulls can be done manually as “git pull” from our Bash console , as we would do in our local workstation.Console is just a linux instance and can run all the git commands and functionalities

Reference : 
http://www.tangowithdjango.com/book17/chapters/deploy.html
https://blog.pythonanywhere.com/87/