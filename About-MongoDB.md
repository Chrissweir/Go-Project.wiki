### Database MongoDB - Backend
This Project inherits the use of MongoDB as a backend for storing and retrieving images through the use of GridFS. GridFS is to store and to retrieve large files such as images and videos or audio files Its data is stored within MongoDB collections. GridFS stores files even greater than its document size of 16mb. 

#### Why we used MongoDB
MongoDB stores data in collections which is more beneficial for this project as a relationship database would be inefficient in populating information MongoDB has a built in easy solution for for sharing/partitioning your database rather than MySQL table performance will degrade when crossing the 5-10GB per table.