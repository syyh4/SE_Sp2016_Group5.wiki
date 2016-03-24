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
The Company table includes the user's ID (uid), the location's ID (lid), and the name (name). The user's ID is the primary key and the user's ID and the location's ID are both foreign keys. 

### (6) Person Location
The Person Location table includes the location ID (lid), the person's ID (pid), the from date (from_date), the to date (to_date), and the current residence (curr_res). The three primary keys are the location ID, person's ID, and the from date. The lid and pid are the foreign keys. 

### (7) Company Employees
The Company Employees table includes the employee's ID (eid), the company ID (cid), the start date (start_date), and the end date (end_date). The eid and cid are the primary keys and also the foreign keys.
