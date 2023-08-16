## Broad Rundown of Logical Flow
* Pre-Import Preparations
    * Upload datasets using Python's Pandas library
    * Make any modifications to the dataset that would be inefficient to execute in MySQL
        * Unify the playerID values across the tables via the merge function in Pandas
    * Write the updated dataset back to .csv format
* Import Method
    * Reconfigure database import and security settings by creating and/or modifying the my.cnf file. 
    * Create the desired database schema 
        * Series of `CREATE TABLE` SQL commands -- code is provided in [create-baseball-schema.sql](https://github.com/kevincow/COSC61-Final-Project/blob/main/create-baseball-schema.sql)
    * Create tables to capture the data that will be imported from the dataset and use the `LOAD DATA LOCAL INFILE` command to load in the data into these tables
* Post-Import Modifications
    * Clean the tables generated from importing the datasets
        * Change string date values into DATETIME format
        * Change all instances of -1 into 0 (explained below)
        * Update missing or incorrect values to NULL 
        * Fix discrepancies across keys in different datasets 
             * Use outer joins to help detect discrepancies
             * Use the error log to also help detect discrepancies after failed insert attempts when there is some key violations
    * Insert the data from the cleaned datasets into our tables of our schema
        * INSERT statement with subqueries on the cleaned dataset tables
    * Drop the tables that were created by importing the .csv files

## Pre-Import Preparations
There is not much pre-import preparations that are necessary, as the data in its original state can almost be imported immediately into MySQL and any data cleaning can be done using SQL. However, tasks can often be done much more efficiently when delegated to Python's pandas library. In particular, reconciling the different playerIDs across the different .csv files required the help of Pandas. 

Since one of the datasets features numerous playerIDs (each used in different datasets) for a single observation, we can try using this "master" dataset in order modify the playerIDs in other datasets such that all of the datasets use the same playerID when referring to the same thing. This required JOINing data from different tables, but due to the large size of the tables, this caused MySQL to server-time out when performing the operation. Therefore, instead, I wrote a very quick [python script](https://github.com/kevincow/COSC61-Final-Project/blob/main/csv_clean.ipynb) using Jupyter Notebook that unified playerID values across multiple datasets, which essentially performs a JOIN operation on the different datasets. Once completed, we do not require further help of Pandas, and we are ready to import. 

## Import Method

The importation SQL script can be found [here](https://github.com/kevincow/COSC61-Final-Project/blob/main/data-importation.sql). The first 1550 lines of the script is focused solely on importing and cleaning the data from the .csv files such that there will be no issues when filling up the desired tables. The remaining lines of code is dedicated to filling up the tables in our database schema. By first extensively cleaning the data imported from .csv files, we can simplify the process of inserting data into the empty tables of the database schema. Each table can be filled up with the correct data with essentially just one `INSERT` statement with a subquery. 

The specifics of the data cleaning can be found in the form of comments throughout the importation SQL script. 

### Reconfiguring Importation & Database Security Settings
Although I initially wanted to use Table Data Importation Wizard, I realized that there was far too much data for the Importation Wizard to process in a timely manner. Therefore, I decided to use the `LOAD DATA LOCAL INFILE` command in order to load the data from my .csv files into MySQL relations. Before I could successfully import data into MySQL workbench, I had to modify MySQL's security settings.

This can be accomplished in the following manner on the command-line:
1. ```cd /etc/```
2. ```touch my.cnf```
3. ```vim my.cnf```
4. In the document, write:
```
[mysqld]
local-infile=1
secure_file_priv=""
```
5. Reboot the connection to MySQL. 

### MySQL importation
Now that the security settings have been modified to allow for the `LOAD DATA LOCAL INFILE` command, we can use it to load each .csv file that I needed to construct my database. It was a quick two-step process to load in the data:

1. Create the table that the .csv file will be loaded into using a `CREATE TABLE` statement.
2. Using the `LOAD DATA LOCAL INFILE` command, like so:
```
LOAD DATA LOCAL INFILE 'Path/To/File'
INTO TABLE name_of_table_that_was_just_created
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n'
IGNORE 1 ROWS; 
```

Note that sometimes I had to create a "buffer" column as the first column of the new table, which was particularly needed for data files that were cleaned and modified before importation. This "buffer" column will end up taking the auto-indexed values, and it can be dropped as soon as all the data is loaded in. 

### Post-Import Modifications
There were quite a few modifications that needed to be made to the tables after importing the data, which is reasonable given that very little cleaning was done before importation. All of the changes done to the tables generated by each .csv file is documented in comments in my data-importation.sql file, but in general, here are the types of changes that I had to make and how I approached them:

* Update dates to the proper DATETIME formats - Many of the dates in the .csv files were in INT format, so I used a simple `STR_TO_DATE` command in order to get the data to the desired DATETIME format.
* Update null or "-1" values - Some of the values which are NULL or -1 would make just as much sense to be represented with "0" (NULL and -1 represented metrics when they didn't exist -- e.g. the number of intentional walks a batter receives before the intentional walks were a thing -- which logically means that 0 of that metric or stat must have been accrued). This was a relatively easy fix which involves an `UPDATE SET` command.
* Key discrepancies
    * As aforementioned in the first section, I was able to JOIN multiple tables and copy over one of the tables' keys so that all tables used the same keys. 
    * This would fix most key discrepancies, but there were a few that still remained. This issue became apparent when I tried to INSERT ID values into a table that used the ID value as a FOREIGN KEY. In addition, also note that the .csv files were not SQL tables with a primary key; there were often instances where the same ID could be mapped to two different values due to typos or other reasons. This is when removing discrepancies can become tedious. I used OUTER JOINs and other queries in order to find keys (or their attached attributes) which failed to match, and I had to manually update certain attributes via SET commands so that there would no longer be any issues (see around Line 800 of the data-importation.sql script for a clear example). 

Once these changes were made, all of the data should be cleaned. Up to this point, I had kept the data imported from each .csv file in their own separate tables. Now, we can incorporate all of this data into the tables that I actually wanted for my database schema. This can be done in a simple manner using INSERT statements and subqueries of the data produced by the imported .csv files. Once all of the desired tables are populated, we can drop those tables that are produced by the imported .csv files. 