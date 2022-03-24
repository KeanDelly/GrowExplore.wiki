Welcome to the Campus Builder wiki!

Technical Documentation for Sprint 2
* 1. Overview	1
* 2. Login Application	2
* 2.1.2 User Registration	3
* 2.3 GameKeeper Registration	4
* 2.4 Password reset functionality	5
* 3 ‘gardenGame’ App Functionality	6
* 3.1 GPS Functionality using HTML Geolocation API	6
* 3.2 User Login Feature and Related functionality	8
* 3.2.1 Database	8
* 3.2.2 Check-in functionality	8
* 3.2.3 Streaks display on profile page	8
* 3.2.4 Building of the day rewards on profile page	8
* 4 ​Deployment on Google Cloud’s App Engine	10
* 4.1 Setup and Preparation of Environment	10
* 4.1.1 Environment Setup	10
* 4.1.2 Environment Preparation	11
* 4.2 Adjustments to Program	11
* 4.2.1 Additional Files	12
* 4.2.2 Changes to Main Settings file	12
* 4.3 Upload and Deployment	14
* 4.3.1 Running Locally	14
* 4.3.2 Deployment	14
* 5 Theme specification	16
* 5.1 Main Theme:	16
* 5.2 Colour Scheme:	16
* 5.3 Design process	17
* 6 Testing Strategy	18
* 6.1 Overview	18
* 6.2 URL Testing	18
* 6.4 Further Testing	19
* 7 Portability Considerations	20
* 8 Credits - Who has participated in what.	21

1. Overview
The Campus Builder concept has been produced using the python programming language, more specifically it is based around the Django framework for Python. This framework is based around simplifying the process of developing a web based application, due to this the file structure of the project is heavily dictated by the layout required by django, as such, it has quite formal layout for file, folder and function names. 
As Django is a framework for simplifying the development of web-based applications, there is also a need to have an understanding of web-based languages, primarily HTML, CSS and JavaScript.    
Our Django implementation consists of two main applications;’gardenGame’ and ‘Login’. The ‘gardenGame’ application contains the game-based functionality of the project, this includes geolocation functions, user profiles, building streaks and building of the day. Whereas the ‘Login’ application handles the landing page for the project, alongside login, registration and password reset functionalities. In general a django ‘view’ uses some form of HTML file to use as a template, all of these HTML templates are stored in the ‘templates’ folder in the root directory of the project. The corresponding elements of these HTML Templates, being CSS, Javascript and images, are all stored in the ‘static’ folder also found in the root directory. 
Each of the applications also have additional elements to them, these can be Models, forms, urls, apps and tests. The URL elements, defined in urls.py, define the urls that each view has been assigned. The forms.py element allows for the definition of forms, these are essentially structures that allow us to interact with the database using models defined by models.py element. These models are used to define the tables contained in the database by using them to automatically generate SQL statements to change,update and create new tables. 
	Django also provides tools to assist in the testing of the project. Per application, tests are stored in a ‘tests’ folder and generally are collected into one of three files: test_forms.py, test_URLS.py, test_views.py which test an application's forms, url constructs and views respectively.













2. Login Application 
In order to provide game functionality to the user, it is required for users to have an ‘account’. This allows for the core game functionality to be tracked on an individual basis, this includes the building streaks and building of the day rewards. For a User to have an account, we must provide them a method to register to the system, and a method to login to the system.

2.1 User Login
Chronologically the user will see the login page first. As seen below, this page consists of a form containing fields to allow input of the user’s username and password, alongside options to the registration page, or request a password reset.

The form is actionable by the Django view using the request-render framework. When login is clicked, the html form it consists of makes a post request to the Django server, this is then caught by the login view where it is processed. When caught, a variable ‘form’ is declared and then initialised as an ‘AuthenticationForm’ object containing the forms data, the Django ‘AuthenticationForm’ object being used to streamline the development process. We then check whether our initialised AuthenticationForm contains all valid data and then attempt to authenticate our user. If authentication is successful, a request is made to login the user using the information they provided, if successful the user is redirected to the main page where he can access the game functionality. If validation of form, or authentication of user fail, the user is redirected to the ‘LoginError’ page in which it is explained that information provided was invalid and that the user should try again.
 


2.1.2 User Registration
If a user does not have a login, they will navigate to this registration page from the Login one. Similarly to the login page, it consists of a form containing fields requiring a username, email, password and password confirmation, alongside an option to return to the login page and staff verification(see below section explaining verification functionality).

The Registration form also uses Django’s Request-render framework, alongside the ‘NewUserForm’ built-in Django object. When the html form makes a POST request containing the required data, it is caught by the view. We then initialise a ‘NewUserForm’ object and refer to it by initialising a variable called ‘form’. As with Login Form, we begin by checking if the ‘form’ is valid, if validation is successful we then process whether the user has requested to be a GameKeeper(This is explained in depth in 2.6.3). Following this, as with login, we make an authentication request to the server which can then be used to automatically log the user into the app.

2.3 GameKeeper Registration
Game Keepers are an integral part to the successful deployment and maintenance of the application to ensure a complete user experience. They are responsible for actions such as setting the building of the day, including the reward gained by visiting the specified location on the correct day. In a smaller capacity they are also the people who would help to encourage visits to locations where university events are being hosted. To help reduce the workload of admins, as well as create a streamlined process, it was decided that a secure way to register the game makers should be created that does not require the involvement of application administrators.
To successfully implement this feature of gamemaster registration, a method was needed to first determine whether the user wanted to register as a Game Keepers, and second a method was needed to determine whether that user had been authenticated to be a Game Keeper. Both methods would be encapsulated into a single additional field in the registration form.

This field, as seen above, determines whether the user wishes to attempt to register as a game master, by checking whether or not the field is empty, and checks authentication of a user who does want to be a game Keeper. This is done based on the values of the field. If the field is left empty, a user is registered as normal without checks regarding becoming a gamekeeper. If the field contains some form of string of characters, that string is compared to the verification string, if they are identical then the user is successfully authenticated to be a gamekeeper and their account is created as such, otherwise the user will be returned to the ‘loginError’ page, explaining that their registration has failed. 

2.4 Password reset functionality
If the user forgets his or her password for the application, there is functionality to reset their password through the Django built in ‘auth’ app which has inbuilt functionality to reset a users password. The following authentication views provided by django were used along:

accounts/password_reset/ [name='password_reset']
accounts/password_reset/done/ [name='password_reset_done']
accounts/reset/<uidb64>/<token>/ [name='password_reset_confirm']
accounts/reset/done/ [name='password_reset_complete']

Through a button on the login page asking if the user forgot their password, the user is taken to the ‘password_reset’ page where they are asked for their email to send a password recovery link to. Django’s Messaging framework was used to process and send the email using STMP.

The app verifies that the email entered by the user is registered to a user in the application, then will send an automatic email (format has been specified) to them from a specified email address with a link containing the path 'reset/<uidb64>/<token>/’. The token and uidb64 are encoded to identify the user that wishes to change their password. This link will take the user to a page wherein they can change their password. Once a valid password is entered, the app confirms to the user that their password is changed and they are taken back to the login page to access the app with the changed credentials.


3 ‘gardenGame’ App Functionality
3.1 GPS Functionality using HTML Geolocation API  
In the Campus Builder game, players are required to travel around campus in order to progress and upgrade buildings. The app must therefore be able to locate the player. This can be done using the HTML Geolocation API. 
 
The player will manually ping the app in order to discover the player location. Manual pings have been chosen in order to avoid any possible ToC or privacy violations. When a set of coordinates have been received by the program, the program will first check if the player is within Streatham Campus.
 


Figure 1. Streatham Campus
Corners match the coordinates bellow
 
Four coordinates have been taken to cover the four corners of Streatham Campus.
Coordinates of Streatham Campus
50.731926, -3.538104  (Bottom left, entrance on Prince of Wales Road)
50.740142, -3.538104 (Top left)
50.731926, -3.524936 (Bottom right)
50.740142, -3.524936 (Top right)
 
However only two sets of coordinates on opposing corners are needed to cover the full map of Streatham Campus. 

50.740142, -3.538104 (Top left)
50.731926, -3.524936 (Bottom Right)

If the player’s current location is within the longitude and latitude ranges above (ie. in between longitudes 50.740142 and 50.731926, etc), the program is able to verify that the player is within campus and enable gameplay. If not, the program will inform the player that they are outside of the university.
 
Building locations
There are multiple buildings that the player can interact with in Campus Builder. The Campus Builder game must be able to determine which building or a particular area the player is in, so that the game can prompt the appropriate virtual building. A possible implementation is to split the campus map into a grid, where each quadrant of the grid has buildings assigned to it. The Campus builder game would then be able to determine which quadrant the player is in and display the virtual buildings assigned to the quadrant.
 
The buildings can be assigned to a quadrant by taking their relative position from the top left corner of the map. This can be calculated using the following formula:
 
abs(CurrentCoordinate - TopLeftCoordinates)/ abs(TopLeftCoordinates - BottomRightCoordinates)
 
This will give a value of (x, y) where (0 ≤ x ≤ 1,  0 ≤ y ≤ 1). From this a particular location can be plotted on the map. See the graph below.
Figure 2. Assigning a building to map


 
Examples of buildings and coordinates included in Campus Builder:
 
Amory Building: 50.736622, -3.531585
The Forum: 50.734996, -3.534190

3.2 User Login Feature and Related functionality
This feature of the gardenGame app composes the main gamified component of our project. Therefore is both the games largest, and most complex component. To allow a greater insight and understanding of how it functions, it cannot simply be explained as one singular component, instead it has been broken down into the following four subsections.
 
3.2.1 Database
The sqlite3 database, found in the main folder for our project, contains a table named Login.User. This is an extension of the django.contrib.auth.models that comes as standard with Django. The database is extended to include the streak and last login date for each of the buildings, and are as such the corresponding fields. Along with these additions it also adds in a string for the user rewards that will be a series of png file names. These attributes allow us to keep track of the logins of each user and allow the gamekeeper to set tasks for the users to complete.

3.2.2 Check-in functionality
When you check-in on the home page along with activating the geo location, the program will also start the checks for streaks. It goes through and retrieves the building name from the URL. It retrieves the username from the page and then gets the instance in the database using that username. It then performs a series of if statements to determine which building should be incremented. If there is a building to be incremented, the database will be updated with the incremented streak. In the event that the building to be incremented is that days building of the day, the reward will be given to the user and again stored as part of a string (separated by *) in the database. All these changes are then committed to the database.

3.2.3 Streaks display on profile page
When the profile page is loaded, the database is checked for the users current streak totals, it will then pick the best 9 of these to be displayed in the users profile page. These will be in the form of a plant pot with the building name and users streak on the outside of the pot and then with a plant in the pot to signify that the pot has grown.

3.2.4 Building of the day rewards on profile page
This will also happen when the profile page is loaded, the program will retrieve from the database the users UserReward attribute, which is stored in the database as a string with *’s in between reward titles. These are then split using the *’s and we take the first 6 and pass them to the HTML to then display them in the shed on the users profile page.

3.3 Building of the Day functionality
The building of the day is a feature of the game wherein every day a building is set as a building of the day, with a reason to give players an incentive to visit. Visiting the building on a set day will give the user a unique reward to display on their profile page. 

Once the user logs in, the app checks whether the user has the credentials of an admin user, if so an extra tab will appear on the header titled ‘BOTD’ since admins are the only type of user that can add a ‘building of the day’

The ‘BOTD’ page will have a form which allows the admin to specify  
The building
The date
The reason why the building was chosen for that day
The reward the user will receive for visiting 
 
This form is connected to a database model in Django which will automatically store the data entered in the form into a database that can be viewed in the Django administration page.

The form will restrict the a submission of a ‘building of the day’ if there already is a ‘building of the day’ set for said day

On the players homepage, there will be a textbox displaying the information about the building of the day to notify the user.


















4 ​Deployment on Google Cloud’s App Engine  
We decided to deploy our application using Google Cloud (GC), specifically using the Google App Engine(GAE) due to its ease of deployment, wide variety of tools, and its excellent security features that help keep user data secure. Specifically, we have utilised the tools of the Cloud SQL Database, Cloud Secret Manager and Cloud Build API. The combination of these tools provide a secure place to store user data, a secure way of accessing said data and a method for quick deployment respectively. 

4.1 Setup and Preparation of Environment
Before being able to deploy our Application, we must first set up our environment. This step is key in differentiating between simply uploading a program to a unique form of cloud storage, and uploading a working application accessible by users.  The following step-by-step explains the actions taken whilst creating the app environment.

4.1.1 Environment Setup
1. 	Create and select a GC project in the dashboard, ensuring billing is enabled for said project (Dashboard – Home – Google Cloud Platform)
2. 	Required API’s should be enabled to allow for key features, these being;
a. 	Cloud SQL Admin API – Allows use of the Cloud SQL Databases to store data on deployed applications.
b. 	Secret Manager – Allows the use of a secret manager to keep environment information secure.
c.  	Cloud Build API – Allows for automatic installation of requirements alongside creating the build for the currently deployed application version.
3. 	Initialise the app to use GAE using the ‘gcloud app create’ command in a Command-Line Interface(CLI). (This will require that the GC CLI has been installed and initialised - https://cloud.google.com/sdk/docs/install ).
4. 	Download the Cloud SQL Proxy, this allows us to connect and communicate with our Cloud SQL instance that will contain our database(https://cloud.google.com/sql/docs/postgres/sql-proxy ).
5. 	We must also require the credentials to use the API through our proxy server, using the command ‘gcloud auth application-default login’.





4.1.2 Environment Preparation
1. 	We start by Setting up a Cloud SQL instance to hold our Database
a. 	Create the SQL Instance using the PostgreSQL database type, ensuring to note the Instance ID and user password used to create the instance (https://console.cloud.google.com/sql/instances?_ga=2.11191668.1321798163.1647515477-1735677926.1644593889 ).
b. 	Within our created instance we must then create a Database, again ensuring to note the Database Name.
c.  	We need to add a user account to our Database so the program can access it. When creating the user, note down the username and password used.
2. 	Now we need to set up the values to be held in the secret manager.
a. 	In our local directory containing the Django project, echo the following three commands, replacing the coloured text with their actual corresponding values:
(NOTE: This can only be done on Mac or Linux as Pipes work differently on windows and therefore the last echo command will not succeed without adjustment)
i.DATABASE_URL=postgres://DATABASE_USERNAME:DATABASE_PASSWORD@//cloudsql/PROJECT_ID:REGION:INSTANCE_NAME/DATABASE_NAME > .env	
ii. GS_BUCKET_NAME=PROJECT_ID_PROJECT_ID.appspot.com >> .env
iii. SECRET_KEY=$(cat /dev/urandom | LC_ALL=C tr -dc '[:alpha:]'| fold -w 50 | head -n1) >> .env
b. 	We create a secret in the secret manager, calling it ‘django_settings’ and using the contents of our .env file as the secret value. (Once done delete the locally held .env file to avoid file conflicts)
c.  	Configure access to the secret by adding a permissions in the permissions tab of django_settings called secret, we add a new member ‘PROJECT_ID@appspot.gserviceaccount.com’ with the role of Secret Manager Secret Accessor.

4.2 Adjustments to Program
Before we can continue and upload the program, we must first adjust our Django project to be able to run on the app engine. This involves adjusting certain settings to utilise the values held in the secret manager, use the SQL Database over the local, and introduce necessary files.





4.2.1 Additional Files
If not already included, we will begin by adding the additional files that are required for the GAE to successfully deploy a full version. The following demonstrate the minimum contents of those files, additions can be made upon these, but nothing should be taken away
1. 	Requirements.txt

2. 	Requirements-test.txt

3. 	Main.py

4. 	App.yaml


4.2.2 Changes to Main Settings file
The project's main settings file (PROJECT_NAME.settings) is where the greatest changes occur.
1. 	Imports for django-environ and google cloud libraries need to be added.

2. 	The env variable needs to be defined, this acts as a path to being able to access the values held in.

3. 	Since we are now going to be using the GAE env file held in secret manager, we must add if, elif, else statements to ensure that the file is found before an attempt to access it is made.


	
4. Both the SECRET_KEY and DEBUG static variables need to be redefined to use the values found in the GAE secret manager env file.

5. 	Following this, we must define the GAE as an allowed host, so that Django’s in-built Cross-Site Forgery protection can be most effective at protecting user data.

6. 	Finally, we must change our Database configuration to use the SQL Cloud Instance database, the connection details for which are stored in the Secret manager env file.


4.3 Upload and Deployment
Once we have introduced our required files, and adjusted the program's settings to utilise the GAE features, we can now go through the steps to deploy our application. To do this we must first run the app locally, whilst using the Google SQL Proxy to set up our database as well as users, then deploy the app onto the GAE.

4.3.1 Running Locally
1. 	In a terminal window, start the Cloud Sql proxy, using the following command
‘./cloud_sql_proxy -instances=”PROJECT_ID:REGION:INSTANCE_NAME"=tcp:5432’
2. 	In a new/different terminal window, after navigating to our project base directory we must set the project id locally, and also set an environment variable to indicate use of the Cloud SQL proxy;
‘export GOOGLE_CLOUD_PROJECT=PROJECT_ID‘
’ export USE_CLOUD_SQL_AUTH_PROXY=true’
3. 	We then Run Django Migrations to set up models and assets
python manage.py makemigrations
python manage.py makemigrations APP_NAME (repeat for each project app)
python manage.py migrate
python manage.py collectstatic
4. 	If not already done while using the proxy, we then want to create a database superuser with the command;
‘python manage.py createsuperuser’
5. 	Finally test the app locally to ensure smooth running and successful creation of superuser.

4.3.2 Deployment
1. 	In the terminal, in the Django project main directory, we run the command;
‘gcloud app deploy’
2. 	When prompted, confirm the project settings by inputting ‘yes’
3. 	You should then be able to follow the link to the deployed project and use the application.
Common Errors and Fixes:
1. 	If aspects are not working as expected, or major errors are displayed, we can follow the error log by using the following command in the terminal:
‘gcloud app logs tail’
2. 	ERROR: APP_NAME has multiple filesystem locations
a. 	Navigate to the Apps apps.py file in the Django project.
b. 	Add ‘path = /srv/APP_NAME/’ as a part of the Config function.
3. 	ERROR: No Module MODULE_NAME
a. 	Navigate to requirements.txt in the main
b. 	Add ‘MODULE_NAME == REQUIRED_MOUDLE_VERSION_NUMBER’







































5 Theme specification
5.1 Main Theme:  
Garden theme, including a green colour scheme, bespoke drawn buttons, and plants. 
Accent colours include blue, yellow, burgundy, and orange. 
 
 
5.2 Colour Scheme: 
Background colour: Light green #d0fef2 
Navigation bar: Dark green #73a47c 
Navigation bar hover colour: Darkest green #367441 
Text colour: Dim Grey #696969 
Map Border colour: #a76258 
Map colours:  
Buildings: dark green #367441 
Roads and tarmac: mid green #73a47c 
Footpaths: light green #a2ddad 
Water: light blue #6cbcc0 
Backgrounds: light green #d0fef2 
Grid lines: light blue #a5e1d0 
Boarder: dark brown #a76258 
Plants: 
Pot: light brown #edb066 
Pot accent: orange #f5926e 
Soil: light brown #b48c73 
Soil accent : dark brown #b4805f 
Red plant : light red #e75950 
Red plant accent: dark red #c32e55 
Green plant: light green #9fe791 
Green plant accent: green #81e199 
Login button: 
Wood: light brown #af7949 
Wood accent: dark brown #6d451b 
Text: white  
Check In button: 
Box: light brown #d3967b 
Box accent: dark brown #a76258 
Plant colours: shades of green and a light orange (final hex code) 
#68e4aa 
#a1f798 
#98d390 
#a0e792 
#a1f798 
#acbc8a 
#85a48c 
#f0d794 
 
Login Page:  
Form box: Pastel orange: #fef2d0 
Text box: Lighter orange #fff7e0 
 
 
5.3 Design process 
All drawings made on procreate (digital drawing app) without infringement of copyrighted materials. This means it is easy to change colours of different layers to fit client or developers needs.  
 
Fonts and text:  
 
Main font for paragraph text: Courier New  
Logo font: Springtime Romance with modifications on procreate found at- 
https://www.fontspace.com/springtime-romance-font-f64432 
























6 Testing Strategy
6.1 Overview
For a lot of the Django based design we have included formal unit tests. These are split into 2 categories : URLs, Templates. For all of our formal testing you can run the tests by:
 
Having the server up and running.
 
python manage.py runserver
 
Or on Mac
 
python3 manage.py runserver
 
This will display this message on the terminal:
 
Performing system checks...
 
System check identified no issues (0 silenced).
March 03, 2022 - 09:36:27
Django version 4.0.1, using settings 'worldBuilder.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
 
Copy and paste http://127.0.0.1:8000/ to a web browser of your choice to view the website.
 
From there in a new terminal you can run the tests.
 
python manage.py test
 
Or on Mac
 
python3 manage.py test
 
On top of our formal test we have been doing informal testing as we have been creating our game.

6.2 URL Testing
For URL testing we have set up test_URLS.py in each tests folder. When these tests run they will check that the URL given has been found on the website, subsequently throwing back a 200 message. 404 if it hasn’t. The tests simply check if the returned message is 200. These are set up for all of our URL pathways that we currently have.
6.3 Template Testing
These run similarly to the URL testing in that we have a call to the server on the state of the current page. From here we can check which template has been used. Comparing this to the template that should have been used we can get the assertion for the test.
 
6.4 Further Testing
To test our app further we have been using the game as much as possible. 

We have tested the forms and models for some of our pages that use them.

Through the combination of tests we have found and fixed many bugs/inconsistencies within the HTML and other parts of our project.
 
We had some scaling issues when we first created some of our templates. We identified this when we were playing around with our game and these have now all been fixed so the entities on the page will scale according to the size of the browser window. 
 
We have also identified that when you first load the map page there is a small delay before you can start using the map, we have identified that this is because the static content is still loading.
 
You can see the product documentation for some screen shots of what these tests have meant for our project.


















7 Portability Considerations
While developing our project, we have ensured to make sure all aspects of our product allow it to be easily portable. As such the following details, step by step, any and all changes that would be needed to adapt the application to suit a different university campus.

If we wanted to alter the app for a different university we can change the map by creating a map of their university that has the same dimensions of the current map and replacing the current map png in static for the new map. Doing this will prevent having to move the coordinates scaling. Keeping the same name of the original png will prevent you having to edit the css.

You then need to go into the gps_locator.js file in static and change the corner coordinates to the coordinates on the map, ensuring it is to 6 decimal places.

You then can change the building names and coordinates in the config.json file and then reflect the string changes in the Login views.py simpleFunction function by changing any string building names. You then need to line up the gardenGame views.py to match the string changes in Login views.py.

If you want to add more to the app you can also do that by adding more buildings, by adding them to the config and then updating the views and models to have the streaks functionality.

You can also add more plants to your app by creating new png’s, adding them to static and then updating the gardenGame forms.py in gardenGame by adding the new png names into the REWARDS list.

















8 Credits - Who has participated in what.


> * Theme
> * Buttons, logos, the map, plants, items and colour scheme created and drawn by Ursula. Any custom art that was requested by other members was drawn and refined in procreate until everyone was happy with it.
> * Geolocation/Map
> * This side of the project is led by Jan. He has created the JavaScript files and handled all of the API work involved.
> * The graphics and design elements were all developed by Ursula. 
> * Dean has assisted with the json elements of the Map (building locations). 
> * Katie has validated it by creating template and URL tests and running the code with some geolocation based tests.
> * Login and Registration
> * The lead on this was Sam. He created the templates and database for retrieving and storing user account information. He has created a custom login view in keeping with the garden theme
> * The validation for this has been done by Katie by creating the tests for the templates and URLs and using the admin to check new users are being created.
> * Homepage 
> * The code and graphics for the homepage was created by Ursula, and she has set up the templates and URLs accordingly
> * The validation for this was done by Katie using URL and Template testing.
> * Building of the Day
> * The form and models were created by Vidip. Adjustments to the view and adding CSS was completed by Ursula to make it in keeping with the theme.
> * The validation was then completed by Ursula and Katie using form, model, UML and views testing.
> * Report a problem
> * The form and models were created by Vidip. Adjustments and edits to the CSS and html were completed by Ursula.
> * The validation was then completed by Ursula and Katie using form, model, UML and views testing.
> * Streak functionality
> * The database was led by Katie, many rounds of refinement were necessary before it functioned to the required standard.
> * Sam developed an alternative to databases in the form of txt files for each user, however it couldn't be integrated with the javascript that was already being used so it was abandoned.
> * Displaying user streaks was led by Jan, with help from Ursula, using javascript and passing user information as arguments in views the correct plants could be displayed to the user.
> * Mobile Deployment
> * Mobile deployment was completed by Dean, creating lengthy technical documentation to aid with understanding of other members.
> * Documentation
> * Each member wrote technical documentation as part of their specification to aid in testing and understanding of each other's code. This was collated, edited and refined by Katie, Dean and Ursula. In the product documentation, user narrative and other information for the client was developed by Ursula and Katie. The poster for the presentation was created by Ursula.






