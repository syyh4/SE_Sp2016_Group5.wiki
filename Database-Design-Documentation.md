The Database Design for our project starts with a database named linkedin_group_5. From there, seven tables are created: (1) user, (2) user_authentication, (3) person, (4) location, (5) company, (6) person_location, and finally (7) company_employees. 

### (1) User Design
The User Design table allows each user to have a user ID (uid), a username (username), and an email (email). The User's ID is the primary key for this table.

### (2) User Authentification 
The User Authentification table includes the user's ID (uid), a password (password_hast), and a salt (salt). The User's ID serves as the primary key and foreign key for this table.

### (3) Person
The Person table includes the user's ID (uid), first name (firstname), middle name (middlename), last name (lastname), and birthday (birth_date). The User's ID serves as the primary key and the foreign key for this table.

### (4) Location
The Location table includes a location ID (lid), latitude coordinates (coord_lat), longitude coordinates (coord_long), street address (street_address), country (country), state (state), zip (zip), and city (city). The Location's ID serves as the primary key for this table.

### (5) Company
The Company

### (6) Person Location

### (7) Company Employees
