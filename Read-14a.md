# Database Normalization
Database normalization is a to organize a database into the format of tables and columns.
Each table should only be about a specific topic. It is more efficient to have tables serving a single purpose to avoid duplicated data. Tables can be connected together when needed to serve a bigger purpose.


**The 3 reasons to normalize a database:**
* To minimize duplicate data
* To easily modify the data inside the database
* Queries made to database can be simple

When there is duplicate data, it increases the database storage and decreases the performance. It will also have issues when searching or sorting your data. If you have duplicate data, do you query the first, the second, or the third one?

**The 3 modification anomalies can occur if the database is not normalized:**
* Insert Anomaly: you can only insert a new item into the database when you have all the information for each column. 
* Update Anomaly: it makes maintaining the data more difficult since there are more updates need to be made in the database for any duplicate data otherwise the data is inconsistent.
* Delete Anomaly: if only some of the data inside the database is no longer needed, by deleting the whole row you miss other data in the row that is still in use.
	
**There are 3 common forms of database normalization: 1st, 2nd, and 3rd normal form.**

They are also called 1NF, 2NF, and 3NF. The forms are progressive starting at 1NF. Each form has rules and also needs to adhere to the rules in previous level of form.