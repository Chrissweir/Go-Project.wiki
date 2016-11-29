##### MongoDB User Guide - Set up
Download and install mongo depending on you operating system from the [Mongo Website](https://www.mongodb.com/download-center?jmp=nav#community) and follow the installation processes. When MongoDB is downloaded and installed locate the mogoDB folder. It's usually in **C:\Program Files\MongoDB** and go into the **Server** folder then click **3.2** folder then into the **Bin** folder 
>C:\Program Files\MongoDB\Server\3.2\bin 
>

**Note:** Path of bin may change if mongo updates in the future
In the bin folder there will be a bunch of mongo executables. **MongoD** located in the bin folder is the actual database which is gonna run in the background **mongo** (commandline interface) is the application where you create/insert/update/delete your database.
open up cmd prompt and navigate to the bin directory
>C:\Program Files\MongoDB\Server\3.2\bin

**dir** to verify all the contents

If its your first time setting up MongoDB and execute **mongod** you will  find that it will tell you that you need a data directory. So, now we need a data directory
execute:
>mkdir \data\db
>

Now run **mongod** and it will show the port 27017 and run **mongo** on another cmd prompt and it'll show the connection.

##### Creating a shortcut for Mongo
Instead of locating the bin folder to execute the mongo executables everytime you can create a shortcut.
navigate back to 
>C:\Program Files\MongoDB\Server\3.2\bin


right click any file and click properties copy the location:
>C:\Program Files\MongoDB\Server\3.2\bin

so you tell the computer everytime you type mongod look to this location
that way you dont have to type it out everythime in the cmd line

- go to Control **Panel\System and Security\System**
- go to **advanced system settings**
- go to **environmental variables**
- create new variable called **PATH**

Now paste in for variable value **C:\Program Files\MongoDB\Server\3.2\bin**
now you can type mongod and it now starts up without having to navigate to the location every time. Open up another cmd line and type mongo and now ready to type commands.

![](https://cloud.githubusercontent.com/assets/10612598/20725912/5e470320-b66b-11e6-9c1d-f313f23a7f46.PNG)

![](https://cloud.githubusercontent.com/assets/10612598/20725917/62a1789c-b66b-11e6-93e5-eaba006585d6.PNG)

This is an example of the connection to mongo