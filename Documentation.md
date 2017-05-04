# Netfillet

Netfillet is a relational database system to support the operations of an on-line movie rental system, along the lines of netflix.com. Netfillet uses HTML for the user interface, for the database server, and Java, Javascript, and JDBC for connectivity between the user interface and database server.

# Basic idea
The basic idea behind Netfillet on-line movie rental system is that it will allow customers to use the web to browse/search the contents of your database (at least that part you want the customer to see) and to rent movies over the web. In this regard, it is a lot like the on-line movie rental web sites Netflix and Amazon Video.

# Features
* User-friendly UI
* Easy managment

# Built With
* MySQL, Java, Javascript, JDBC - back-end
* JSP, JSTL - front-end

# E-R Diagram
![](https://github.com/datali/Netfillet/blob/master/e-r.png)

# Rationale for E-R Model

Rental information is primarily specified using three entity sets: Account, Movie, and Order. Entities of these types are linked through the relationship set MovieQ, which represents the queue of movies the account owner is interested in renting, and the relationship set Rental, which represents the actual renting of movies. Note that due to the single-role key constraint and participation constraint that the Order entity set imposes on the Rental relationship set, there is a one-to-one correspondence between Order entities and Rental relationships. A customer’s rental history is not represented explicitly in this model. Rather, it is encapsulated in the Order entity set: a return date of null indicates that the movie in question has not yet been returned. Note that a customer can open multiple accounts, each of which can be of a different type (limited, unlimited, etc.).



# Relational Model

CREATE TABLE Person 
( SSN INTEGER, LastName CHAR(20) NOT NULL, 
FirstName CHAR(20) NOT NULL, 
Address CHAR(20), 
ZipCode INTEGER, 
Telephone INTEGER, 
PRIMARY KEY (SSN), 
FOREIGN KEY (ZipCode) REFERENCES Location (ZipCode) 
ON DELETE NO ACTION 
ON UPDATE CASCADE ) 

CREATE TABLE Location ( 
ZipCode INTEGER, City CHAR(20) NOT NULL, 
State CHAR(20) NOT NULL, 
PRIMARY KEY (ZipCode) ) 

CREATE TABLE Employee ( 
ID EmpId, SSN INTEGER, 
StartDate DATE, 
HourlyRate INTEGER, 
Varchar(10) POSITION;
PRIMARY KEY (ID), 
FOREIGN KEY (SSN) REFERENCES Person (SSN)) 
ON DELETE NO ACTION 
ON UPDATE CASCADE )

CREATE TABLE Account ( 
Id INTEGER, 
DateOpened DATE, 
Type AccountType, 
Customer CustomerId, 
PRIMARY KEY (Id), 
FOREIGN KEY (Customer) REFERENCES Customer (Id)
ON DELETE NO ACTION 
ON UPDATE CASCADE ) 

CREATE TABLE Customer (
Id CustomerId, 
Email CHAR(32),
Rating INTEGER, 
CreditCardNumber INTEGER, 
PRIMARY KEY (Id), 
FOREIGN KEY (Id) REFERENCES Person (SSN) 
ON DELETE NO ACTION 
ON UPDATE CASCADE ) 


CREATE TABLE Order ( 
Id INTEGER, 
DateTime DATETIME,
ReturnDate DATE, 
PRIMARY KEY (Id) )

CREATE TABLE Movie ( 
Id INTEGER, 
Name CHAR(20) NOT NULL, 
Type CHAR(20) NOT NULL, 
Rating INTEGER, 
DistrFee CURRENCY, 
NumCopies INTEGER, 
PRIMARY KEY (Id) ) 

CREATE TABLE Actor ( 
Id INTEGER, Name CHAR(20) NOT NULL, 
Age INTEGER NOT NULL, 
M/F CHAR(1) NOT NULL, 
Rating INTEGER, 
PRIMARY KEY (Id) ) 


CREATE DOMAIN AccountType CHAR(20) 
CHECK ( VALUE IN (‘Limited’, ‘Unlimited-1’, ‘Unlimited-2’, ‘Unlimited-3’) ) 


CREATE DOMAIN EmpId INTEGER 
CHECK (EmpId > 0 AND EmpId < 1000000000) 


CREATE DOMAIN CustomerId 
INTEGER CHECK (CustomerId > 0 AND CustomerId < 1000000000)


CREATE TABLE Rental ( 
AccountId INTEGER, 
CustRepId EmpId, 
OrderId INTEGER, 
MovieId CHAR(20), 
PRIMARY KEY (AccountId, CustRepId, OrderId, MovieId), 
FOREIGN KEY (AccountId) REFERENCES Account (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE, 
FOREIGN KEY (CustRepId) REFERENCES Employee (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE, 
FOREIGN KEY (OrderId) REFERENCES Order (Id)
 ON DELETE NO ACTION 
ON UPDATE CASCADE 
FOREIGN KEY (MovieId) REFERENCES Movie (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE )

CREATE TABLE MovieQ ( 
AccountId INTEGER, 
MovieId CHAR(20), 
PRIMARY KEY (AccountId, MovieId), 
FOREIGN KEY (AccountId) REFERENCES Account (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE, 
FOREIGN KEY (MovieId) REFERENCES Movie (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE ) 



CREATE TABLE AppearedIn (
ActorId INTEGER, 
MovieId CHAR(20), 
PRIMARY KEY (ActorId, MovieId), 
FOREIGN KEY (ActorId) REFERENCES Actor (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE, 
FOREIGN KEY (MovieId) REFERENCES Movie (Id) 
ON DELETE NO ACTION 
ON UPDATE CASCADE )









# Manager-Level Transactions
* Add, Edit and Delete movies
* Add, Edit and Delete information for an employee
* Obtain a sales report (i.e. the overall income from all active subscriptions) for a particular month
* Produce a comprehensive listing of all movies
* Produce a list of movie rentals by movie name, movie type or customer name
* Determine which customer representative oversaw the most transactions (rentals)
* Produce a list of most active customers
* Produce a list of most actively rented movies

# Customer-Representative-Level Transactions
* Record an order
* Add, Edit and Delete information for a customer
* Produce customer mailing lists
* Produce a list of movie suggestions for a given customer (using the recommender system which uses information about the customer's past orders and that of nearest neighbors)

# Customer-Level Transactions
* A customer's currently held movies
* A customer's queue of movies it would like to see
* A customer's account settings
* A history of all current and past orders a customer has placed
* Movies available of a particular type
* Movies available with a particular keyword or set of keywords in the movie name
* Movies available starring a particular actor or group of actors
* Best-Seller list of movies
* Personalized movie suggestion list

# Author
* Ali Hamdany ali.hamnady@stonybrook.edu
* Gauarv Randhawa gauravdeep.randhawa@stonybrook.edu
* Yan Li yan.l.li@stonybrook.edu

# Support
If you are having issues, please let us know. We have a mailing list located at: account@gmail.com

# License
© 2017 Netfillet
Licensed under the Apache License, Version 2.0 (the “License”); you may not use this file except in compliance with the License. You may obtain a copy of the License at
http://www.apache.org/licenses/LICENSE-2.0

