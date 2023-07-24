As in the initial design I have used a flat table only to store the scrapped data. The table has no relation tied to it.
So if high data volume becomes a concern in the future we can easily move to NoSQL from RDBMS. 
Moving to NoSQL will bring the following advantages:
* In the case of the product table, using a NoSQL database would allow us to store all of the product data in a single document. This would make it much faster to query the data, as you would not need to join the table with other tables.


If we want to use any cloud provider we can use the following services:
* Amazon DynamoDB in AWS
* Cloud Firestore or Cloud Datastore in GCP