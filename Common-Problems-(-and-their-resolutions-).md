1. **I always land on a 404/403/500 Error Page.**  
This can happen in 3 cases ,  
First , if the URL you are searching for does not exist or the resource at that URL is waiting for moderation.  
Secondly, if some back-end error has occured. To view the error , go to `settings.py` file of the Django Project and turn `DEBUG=False` and view the error