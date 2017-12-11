**download Community server**
https://www.mongodb.com/download-center#community


**Starting the db server:**
from bin folder of the installed location through command prompt (ex: C:\Program Files\MongoDB\Server\3.4\bin)
mongod --dbpath <db files directory> (ex: C:\Users\OPSKY\Documents\Project\Data\Mongo)


**Starting the db client/shell:**
from bin folder of the installed location through command prompt (ex: C:\Program Files\MongoDB\Server\3.4\bin)
mongo

**Commands:**
use test
db.user.find();
db.user.find({'userName':'yuvarajm'}).limit(5);