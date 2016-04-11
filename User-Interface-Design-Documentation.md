The User Interface for LinkedIn is simple and clean. The web application will be created using Twitter Bootstrap. The Bootstrap framework is the latest innovation to hit the design and development arena, making the creation of websites and apps easier, faster and better in general. Bootstrap is like a candy store for developers full of a multitude of tools. We will also be using various design elements from the official LinkedIn.

You can easily create an account with a username, password, password confirmation, and email. You can also login from the home screen as well. You can also register from the login page. Once logged in, you can view your profile page which includes an "About Me" section, contact information, and skills. You also have a "My Feed" section in which you can see what your connections/friends are doing on LinkedIn in real time. LinkedIn is a very great way to search for other companies or people using the search option. You can filter results. A company can also have a profile page that can include it's location, current employees, and available positions. 

##  Screens
### [Connected Pages Screen](https://github.com/syyh4/SE_Sp2016_Group5/blob/master/Sprint%201/User%20Interface/ConnectedPages.png)
* Below is an image of all the current pages for sprint 2. The image shows which pages are connected. Details of how each one is connected to the other is specifically described in that pages section of this document.

[Company Profile Page](https://github.com/syyh4/SE_Sp2016_Group5/blob/master/Sprint%201/User%20Interface/CompanyProfile.png)
* The company profile page displays information about a company. This includes the company’s name, location, and description. Also on the page is a list of current employees and their positions. Available positions in the company are also displayed on the page. Clicking on an employee will direct you to that employee’s user page.
* UI Design of page:  the company page  displays the relevant information about the company at the top. The company’s name and location are displayed larger and to the right of an image of the company. The description of the company is displayed below the aforementioned company picture, company name, and company location. Below and to the left is a list of the current employees. The employees are listed with their name, location, and position one on top of the other. To the right of the current employees list is a list of available positions in the company.  These positions include a job title, a location, a description, and an estimated salary. This list is displayed similarly to the current employees list with available positions one on top of the other.

Function calls on this page: 
* fetch_company_info( companyId )
* fetch_current_employees ( companyId )
* fetch_open_positions( companyId )
* fetch_position _salary_info( position )

[Index Page](https://github.com/syyh4/SE_Sp2016_Group5/blob/master/Sprint%201/User%20Interface/Index.png)
* The register page allows users to become registered members to the site. By providing a username, an email and entering in the same password twice all the necessary details to create an account have been entered. Then with a click on create an account all the entered data is checked to see if it is valid. If it is then an account has been created and if not then an error message will appear on the page. 
* UI Design of page: The register page has four text fields for the username, email, password, password re-enter. The page has a button to create an account. The page has a link to direct users to the login page. After creating an account users are directed to the activity feed. All of the necessary features of the page are located conveniently in the center of the page. A description of the site is underneath all of the necessary features.

Function calls on this page: 
* register_user_with_information( username, password, email, name, location, skills, preferences) 
* verify _info( username, password, email, name, location, skills, preferences)
* redirect_to_home()
* check_if_logged_in()

[Login Page](https://github.com/syyh4/SE_Sp2016_Group5/blob/master/Sprint%201/User%20Interface/Login.png)
* The login page allows registered users to log into the site by entering in their username with their password and clicking on the login button. If the login was successful then the user will be redirected to their activity feed. If the login attempt was unsuccessful an error message will appear on the page. Additionally on the login page there is a register button that when pressed will redirect to a page where one can become a registered user.
* UI Design of page: The login page has two text fields for the username and password. The page has two buttons to login and register. All of the necessary features of the page are located conveniently in the center of the page.

Function calls on this page: 
* authenticate_user ( username, password)
* redirect_to_home()
* check_if_logged_in()

[Search Page](https://github.com/syyh4/SE_Sp2016_Group5/blob/master/Sprint%201/User%20Interface/Search.png)
* The search page allows users to search for other accounts on the site. By entering in a search query and clicking search the user is provided with a list of relevant results. Clicking on a user or company in the results will direct you to that user’s or company's page.
* UI Design of page: The search page has one text field for entering the search query and one button to execute the search. The number of results obtained from a search is displayed directly under the search field. There is a link under the search button that allows users to filter results. The results of the search are displayed underneath the search field and button located at top of the page.

Function call on this page: 
* search ( term, [filters])

