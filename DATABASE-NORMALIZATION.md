Organizing a database into tables and column is know as database normalization. 
A table should be about a specific topic.
By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications.

There are three main reasons to normalize a database. 
1 minimize duplicate data  
2 minimize or avoid data modification issues
3 simplify queries

Data Duplication and Modification Anomalies: 
1 It increases storage and decreases performance
2 It becomes more difficult to maintain data changes

Update Anomalies (having the same information in different rows)
1 causes more updates to be needed
2 If we don’t update all rows, then inconsistencies appear.

Deletion Anomaly
Deletion of a row can cause removal of more than one set of facts

Search and Sort Issues
Covering too many topics in a table causes sort and search issues

There are three common forms of database normalization: 1st, 2nd, and 3rd normal form.

First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.

Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.

Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key





