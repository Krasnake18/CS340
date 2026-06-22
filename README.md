About the Project/Project Title
For this project I created a Python CRUD module for use of the Austin Animal Center (AAC) database to determine the best animals to be used for animal rescues.  The database uses MongoDB.  This allows users to interact with the database by having the ability to create and read records through the Python code.  This was designed as part of the CS340 course and helped to demonstrate how applications can connect with MongoDB databases to perform necessary functions.
This was designed to create a reusable and portable solution to be able to interact with databases that can be integrated into a dashboard application.  The main goal of the app is to simplify the communication between the database and the user interface all while remaining organized with readable code.

Motivation
The motivation behind the project was to help get experience working with both databases and with backend development using Python and MongoDB.  Create, Read, Update, and Delete functions are necessary aspects of many software applications by allowing users to store, retrieve, update, and delete data efficiently.
The project also allowed me to gain experience in configuring databases authentication, collection management in MongoDB, and the use of external Python libraries in order to connect applications to a database.  By learning these aspects, it helps to prepare for real-world software developmental environments in which applications tend to rely heavily on databases.  

Getting Started
The MongoDB database that was used for this assignment is named aac, after Austin Animal Center, the collection that was used is named animals.  Data was imported from the aac_shelter_outcomes.csv file by means of the mongoimport command.  

I created a database user account with authentication credentials to promote database security.  The account for this project was – Username: aacuser  - Password: Password123

Authentication was configured within MongoDB in order for the Python application to securely connect to the database prior to performing any CRUD operations.  

Creating the CRUD module involved using Python and the PyMongo library.  The initial step we have done by making a connection to MongoDB by means of a MongoClient class.  After the connection was made, we created the create, read, update, and delete methods and added them to the module.
In the create method this allows us to insert new animal records into the database collection.  In the read methods, this allows us to search records and display them based on the user requested information by way of queries.  In update method, this allows us to make updates to the animal records in the database.  In the delete method, this allows us to delete items that are within the database.

A challenge that I encountered in the development stage was how to correctly format the MongoDB connection string and authentication information.  I faced an additional issue with learning how to structure the queries using dictionaries in Python.  I was able to address these issues and resolve them by reviewing the PyMongo documentation and by testing the queries incrementally.   

Installation

Python was used because of its versatility in backend development, data processing, and database applications.  It also integrates into MongoDB well through its external libraries

MongoDB was used since it is a NoSQL database that is able to store data while using a flexible document structure.  These aspects make it a great resource for handling large datasets that are ever changing.  

PyMongo Library was used in order for the Python application to communicate with the MongoDB databases.  This makes it simpler for database operations to occur like inserting and retrieving records.

MongoDB Compass was used to inspect the database visually and to make sure records were imported correctly and were working.  This was used to make sure that the database was connected to properly and the imported data behaved as expected.

Jupyter Notebook was also used to test the Python code and to display the query results in a organized manner.  To install PyMongo, use the following command: pip install pymongo

Usage
Code Example

from pymongo import MongoClient 
from bson.objectid import ObjectId 

class AnimalShelter(object): 
    """ CRUD operations for Animal collection in MongoDB """ 
    def __init__(self, username, password):

        # Connection Variables
        USER = 'aacuser'
        PASS = 'Password123'
        HOST = 'localhost'
        PORT = 27017
        DB = 'aac'
        COL = 'animals'

    # Initialize Connection
        self.client = MongoClient(
    'mongodb://%s:%s@%s:%d?authSource=admin'
    % (USER, PASS, HOST, PORT)
)


        self.database = self.client['%s' % (DB)]
        self.collection = self.database['%s' % (COL)]

     

    # Create a method to return the next available record number for use in the create method
    def getNextRecordNumber(self):

        record = self.database.animals.count_documents({})

        return record + 1            
    # Complete this create method to implement the C in CRUD.
    def create(self, data):

        if data is not None:

            self.database.animals.insert_one(data)
            return True

        else:
            raise Exception("Nothing to save, because data parameter is empty")
    
    # Create method to implement the R in CRUD.
    def read(self, query):

        if query is not None:

            data = self.database.animals.find(query)
            return list(data)

        else:
            return []
        
    # Update
    def update(self, query, new_values):
        """Update matching documents. Return number modified."""

        try:
            result = self.database.animals.update_many(
                query,
                {"$set": new_values}
            )

            return result.modified_count

        except Exception as e:
            print(f"Update error: {e}")
            return 0


    # Delete
    def delete(self, query):
        """Delete matching documents. Return number deleted."""

        try:
            result = self.database.animals.delete_many(query)

            return result.deleted_count

        except Exception as e:
            print(f"Delete error: {e}")
            return 0Tests

The CRUD Python module was tested in Jupyter Notebook to make sure that the create and read functions worked as expected. An instance of the AnimalShelter class was made by using the MongoDB username and password. Then, a test animal record was created with the animal_id value of TEST1.

The create function was tested by inserting the test record into the animal’s collection. The function returned True, which made sure that the record was successfully added to the MongoDB database.

The read function was tested by performing a search for the record using animal_id: TEST1. It returned the matching animal record, including the animal_id, animal_type, breed, color, and name fields successfully. This was able to confirm that this could successfully get records from the database.

The update function was tested by making changes to the test record by using the animal_id value of TEST1.  This resulted in a successful change of the animal name field to “Updated Test Dog” and returned the number of modified documents.  This demonstrated that records within the database could be updated successfully.

The delete function was tested by removing the test record by using animal_id value of TEST1.  The function then returned the number of deleted documents showing that the record was successfully removed from the database.  A final read was used and returned an empty list, which showed the record no longer in the collection.

Screenshots
 

Roadmap/Features (Optional)
Improvements could be made by adding
•	Increase query filters for more advanced searches
•	Making the CRUD module available in a dashboard app
•	Adding a logging function to track activity
•	Add additional cases for testing
These would be useful in making the module more user friendly.
Contact
Ken Rasnake
