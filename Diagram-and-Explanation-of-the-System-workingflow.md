In this project, we are creating an automated system for “The Paws Shop,” a pet supply store that sells a range of items for animals, including food, toys, collars and grooming supplies. The system needs to provide the Cashier and Manager user roles in order to streamline their transaction process. Each position has unique responsibilities that help the store run smoothly. 
Pet products can be viewed added, and searched by the cashier, but the managers have other rights, such as the access to make new cashier accounts. A use case diagram, class diagram and sequence diagram are among the UML diagrams we will create in order to model system and effectively depict its structure and behavior. In order to guarantee a scalable and maintainable system, these diagrams will show how various component interact and how Object-Oriented concept like inheritance and encapsulation are used.

# Use Case Diagram.


 
<br>The paws shop is a pet staff supplier shop, this supply store looking to automate transaction process. In this system has three roles.<br/> 
<br>Explain Roles and it’s working process.
First, we need to get fully understanding of characters roles and their responsibilities. Manager, cashier and Users are the meager characters in this system.</br>
<br>Each role has its own tasks and responsibilities.</br>
### Manager:
<br>•	 have access to log in to the system and create user accounts for the cashier.</br>
<br>•	Also, he can manage every supplier, like view supply detail, add new supplies, search supplies, purchase supply transactions, buy and sell, do some transaction processing with users, and supervise how transaction are working.</br>
<br>•	The special thing is he is the only one who can handle in the system creating the cashier’s new user account.</br>
### Cashier will:
<br>•	View all the details available for pet supplies, like name, price and category.</br>
<br>•	Add new pet supplies to the system store.</br>
<br>•	Search for supplies based on category, searching for pet toys and grooming products.</br>
<br>•	Also, check the transaction process and check the OTP transaction process.</br>
<br>•	A Cashier can’t create new cashier accounts because their role is restricted.</br>
<br>When a user registers and login or tries to perform an action, the system will check their role. For instance, if a user tries to create a new cashier account, the system will first verify that the user’s role is manager. If the role is cashier or outsider, they won’t be allowed to perform the action. 
Before drawing the class diagram, we need to identify correctly the entities and attributes, so, first designing the er diagram is helpful for getting a full understanding of what the system boundaries are and what kind of relationship those.</br>

## ER Diagram
 
<br>Identify the relationship between entities.</br>
<br>•	So here manager can handle many transaction processers, so cardinality is one to many relationships (1:m).</br>
<br>•	Also, manager-managed cashiers and pet supply relationship: here we can see a ternary relationship (a ternary relationship means an association among three entities). So, here manager manages many cashiers, as an example: - manager is the only one who can create user accounts for cashiers and also manager many pet supplies. So, here cardinality was 1:m to 1.m.</br>
<br>•	Cashier has relationship with supplier, many cashiers work at the paws shop, and also many supplies deal with the paws shop. So here many cashiers deal with many suppliers and many supplies deal with many cashiers. So cardinality is many to many (m: n).</br>
<br>•	Manage can handle or supervise many transactions. So, here, cardinality is one to many (1:m).</br>
<br>•	Cashier and transaction relation: one cashier can handle many transactions. (1:m).</br>
<br>•	one time. So, cardinality is one to one (1:1).</br>
<br>•	Also, one cashier can view many categories too.</br>
<br>So, studying the ER diagram, we can identify this kind of relationship that can be had between these parties.</br>


## Class diagram.
<br>Studying the ER diagram, we can get a clear understanding of roles, and we need to get a clear understanding of how the user case diagram is architected. In that case, I use the class diagram to explain how system components build and work.</br>
 
## Explanation of how this system works.

###  User Registration:
<br>In this system, managers can register themselves in the system via the User Registered entity.</br>
<br>If an outside person like a user can visit and buy some items going through the system, that person needs to provide personal information like their full name, email, username, and set a user account password confirmation, and a phone number must be provided.</br>

### Login Process:

<br>Once you register, users can log in to the system through the login entity when they need to provide their correct username and password.
Access to the system is granted when the login system validates the credentials.</br>

### Registration of cashier:

<br>Registrant, the cashier in this system can only be allowed by the manager. A cashier didn’t allow to create a user account as a cashier and use cashier functionality. Then the manager creates an account for the cashier, so the cashier needs to provide details such as a full name, username, password, and other contact details, including the official bank account number, for the updating of salary, and money is credited to the account.</br>

### Dashboard.

<br>After logging in, the user is likely redirected to the dashboard, where they can access different functionalities.</br>
<br>•	Supplier details: here cashiers and managers allow to view supplier information and transactions.</br>
<br>•	Supplier manage: Functions like manage suppliers, such as adding or viewing suppliers.</br>
<br>•	View store: Cashier and manager can view store details.</br>
<br>•	Categories: access the different product-like categories that are available in the system.</br>
<br>•	Add items for store: Cashiers allows to add new items into the system.</br>

### Supply details.

<br>The supplier’s complete name, email address, password, and contact number are all managed by the supply details component.</br>
<br>Managing the inventory and making sure that suppliers can be reached and kept up to date depend on these facts.
Supply management.
Managers often see suppliers, search for suppliers, add new suppliers, and keep track of supplier management. This is essential for maintaining supply chain continuity and inventory control.</br>
### Product categories.

<br>Toys, food, grooming supplies, leashes, cages, collars, and other product categories are listed in the Pet Store Categories entity.
These categories make it easier for customers to browse through inventory because they are connected to the things that the store sells.</br>

### View store: 
<br>
all users allow to visit store, users can only allow buy and doing transaction here.</br>


### Categories: 

<br>here have users’ success different product categories available in the system.</br>

### Add items for store:
<br>
Cashiers allows to add new products and item for sale in the store.
</br>

# Sequence diagram.
  
<br>System Workflow Synopsis:</br>
<br>•	Cashiers, and supervisors are among the users who register and log in to the system.</br>
<br>•	Cashiers and managers have the ability to examine and control pet supplies, add new items to the store, and view supplier information.</br>
<br>•	The ability to manage suppliers, including adding new suppliers, viewing supplier purchases, and modifying supplier data, is solely available to managers.</br>
<br>•	Consumers can peruse product categories and pay online or with cash on delivery while making purchases.</br>
<br>•	After the purchase process, OTP verification is used to protect transactions by making sure the customer provides a code to confirm the transaction.</br>
<br>This technology streamlines processes at The Paws Shop by ensuring seamless collaboration between consumers, cashiers, supervisors, and suppliers.</br>
