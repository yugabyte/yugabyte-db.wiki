<a href="http://www.sportsdb.org/sd">SportsDB</a> is a sample dataset compiled from multiple sources, encompassing a variety of sports including football, baseball, ice hockey and more. It also cross-references many different types of content media. It is capable of supporting queries for the most intense of sports data applications, yet is simple enough for use by those with minimal database experience. The database itself is comprised of over 100 tables and just as many sequences, unique constraints, foreign keys and indexes. The dataset also includes almost 80k rows of data. It has been ported to MySQL, SQL Server and PostgreSQL. You can check out a detailed ER diagram <a href="http://www.sportsdb.org/modules/sd/assets/downloads/sportsdb-27.jpg">here.</a>

<img class="size-full wp-image-1161 aligncenter" src="https://blog.yugabyte.com/wp-content/uploads/2019/07/sportsdb-distrbutedsql-postgresql-01.png" alt="" width="452" height="739" />

In this post we are going to walk you through how to download and install the PostgreSQL compatible version of SportsDB onto the YugaByte DB distributed SQL database with a replication factor of 3.

<h2 style="text-align: left;">Download and Install YugaByte DB</h2>
The latest instructions on how to get up and running are on our Quickstart page here:

https://docs.yugabyte.com/latest/quick-start/

<strong>Note:</strong> Due to the hardware limitations of my laptop and size of the scripts, I temporarily bumped up the available memory accessible to YugaByte by adding the above <code>tserver_flags</code> argument. Depending on your setup, you might need to bump it up as well if you see errors like the one below while executing the database scripts. For example:

<code>Service unavailable (yb/tserver/tablet_service.cc:239): Soft memory limit exceeded (at 96.13% of capacity)]</code>

If you see the above error, try:

<code>$ ./bin/yb-ctl --rf 3 create --tserver_flags "memory_limit_hard_bytes=6442450944”</code>

<h2 style="text-align: left;">Download and Install the SportsDB Database</h2>
<h3>Download the SportsDB Scripts</h3>
You can download the SportsDB database that is compatible with YugaByte DB from our GitHub repo. The five files you’ll need are:

<ul>
 	<li><em>sportsdb_tables.sql</em> which creates tables and sequences</li>
 	<li><em>sportsdb_insterts.sql</em> which loads the sample data into the sportsdb database</li>
 	<li><em>sportsdb_constraints.sql</em> which creates unique constraints</li>
 	<li><em>sportsdb_fks.sql</em> which creates foreign key constraints</li>
 	<li><em>sportsdb_indexes.sql</em> which creates indexes</li>
</ul>
We’ve purposely broken up what would otherwise be a very large script. By breaking it up into building blocks, it’ll be easier to see what YugaByteDB is doing and spot any problems (if you encounter them) a lot easier.
<h3>Create the SportsDB Database</h3>
<code>CREATE DATABASE sportsdb;</code>


Let’s confirm we have the sportsdb database by listing out the databases on our cluster.

<code>postgres=# \l</code>

<img class="size-full wp-image-1158 aligncenter" src="https://blog.yugabyte.com/wp-content/uploads/2019/07/sportsdb-distrbutedsql-postgresql-04.png" alt="" width="974" height="283" />

Switch to the <em>sportsdb</em> database.

<code>postgres=# \c sportsdb
You are now connected to database "sportsdb" as user "postgres".
sportsdb=#</code>
<h3>Build the SportsDB Tables and Sequences</h3>
<code>sportsdb=# \i /Users/yugabyte/sportsdb_tables.sql</code>

We can verify that all 203 tables and sequences have been created by executing:

<code>sportsdb=# \d</code>
<h3><img class="size-full wp-image-1157 aligncenter" src="https://blog.yugabyte.com/wp-content/uploads/2019/07/sportsdb-distrbutedsql-postgresql-05.png" alt="" width="974" height="195" /></h3>
<h3>Load Sample Data into SportsDB</h3>
Next, let’s load our database with sample data, ~80k rows.

<code>sportsdb=# \i /Users/yugabyte/sportsdb_inserts.sql</code>

Let’s do a simple SELECT to pull data from the <em>basketball_defensive_stats</em> table to verify we now have some data to play with.

<code>sportsdb=# SELECT * FROM basketball_defensive_stats WHERE steals_total = '5';</code>
<h3><img class="alignnone size-full wp-image-1156" src="https://blog.yugabyte.com/wp-content/uploads/2019/07/sportsdb-distrbutedsql-postgresql-06.png" alt="" width="974" height="193" /></h3>
<h3>Create Unique Constraints and Foreign Keys</h3>
Next, let’s create our unique constraints and foreign keys by executing:

<code>sportsdb=# \i /Users/yugabyte/sportsdb_constraints.sql</code>

and

<code>sportsdb=# \i /Users/yugabyte/sportsdb_fks.sql</code>
<h3>Create Indexes</h3>
Finally, let’s create our indexes by executing:

<code>sportsdb=# \i /Users/yugabyte/sportsdb_indexes.sql</code>

<strong>Note:</strong> If you have worked with the SportDB sample database in the past, you know that the index creation section specifies the use of a BTREE index. YugaByte DB makes use of LSM trees, so we’ve modified the script as such. You can read more about LSM vs BTREE in our post, <a href="https://blog.yugabyte.com/a-busy-developers-guide-to-database-storage-engines-the-basics/">“A Busy Developer’s Guide to Database Storage Engines  -  The Basics.”</a> Even if we had not specified LSM, you would have seen an informational message that advised you that YugaByte DB had made the switch behind the scenes.
<h2 style="text-align: left;">Explore SportsDB</h2>
That’s it! You are ready to start exploring SportsDB running on YugaByte DB using your favorite PostgreSQL admin or development tool. You can learn more about the SportsDB project, libraries, samples, web services and more by visiting the project page <a href="http://www.sportsdb.org/sd">here.</a>
