#### Why we tried GridFS
We started using GridFS to store and to retrieve large files such as images and videos or audio files. Its data is stored within MongoDB collections. GridFS strores files even greater than its document size of 16mb.

GridFS divides a file into **chunks** and **files** and stores each chunk of data in a seperate document Chunks stores the binary chunks files stores the files metadata
- fs.files
- fs.chunks

The form for chunks:
```json
{
  "_id" : <ObjectId>,
  "files_id" : <ObjectId>,
  "n" : <num>,
  "data" : <binary>
}
```
The form for files:
```json
{
  "_id" : <ObjectId>,
  "length" : <num>,
  "chunkSize" : <num>,
  "uploadDate" : <timestamp>,
  "md5" : <hash>,
  "filename" : <string>,
  "contentType" : <string>,
  "aliases" : <string array>,
  "metadata" : <dataObject>,
}
```

We had images posting to the database and we were able to retrieve the data. However we were unable to convert this data back into the image for the user to view.
```go
        // Create the file in the Mongodb Gridfs instance
		my_file, err := my_db.GridFS("fs").Create(filename)
		if err != nil {
			fmt.Println(err)
		}
		// Write the file to the Mongodb Gridfs instance
		n, err := my_file.Write(data)
		if err != nil {
			fmt.Println(err)
		}
		file_id := my_file.Id().(bson.ObjectId).Hex()
		response = file_id
		// Close the file
		err = my_file.Close()
		if err != nil {
			fmt.Println(err)
		}
```