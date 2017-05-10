Download https://github.com/lipingsun1989/Django_starter_app.git unzip, and place the folder into riceshare subfolder of the project. It should be in the same directory as users & templates folder.

Steps to registering the new app in our project: 
1.
edit the 'apps.py' file and change the name from:
name = 'YOURPROJECTNAME'.django-starter-app'
to
name = 'riceshare.django-starter-app'
or to whatever your app name will be.

2.
edit the class name in 'apps.py'. Change from 'DjangoStarterAppConfig' to whatever you want to name your app.

3.
Open up 'config/settings/base.py'. You should see a variable calls 'LOCAL_APPS'. Add your newly created app here.

4.
Open up 'config/settings/urls.py'. Provide routing for your app here.

You can now visit the index page of your app, available at:

domain:8000/url

For example localhost:8000/post