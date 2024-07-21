# What were you thinking?
This just outlines, in some sort of logical way (to me at least) some of the decisions I've made in building this, so you can see 'the why'. The best thing about this, it is just an example, if you don't like it, or doesn't fit your use case, change it.


**Q: Why use a yaml file to drive the config? You used JSON to start with and when you use safe_load, it loads it into python in a JSON like object?**

A: That's right, I changed to yaml, as it is not about the process reading it, but more of the human creating it. It is a bit more readable than JSON, and yaml supports multiline a lot better, which will be more important in the later stages.

**Q: Why use a metadata file?**

A: It's a nice quick data source. You can if you want use a database or table in the SQL endpoint. I have used a similar process that used an Azure SQL DB to store the data, but it was a development pain, as it had a table for the data sources, and a table for the columns and tables for every part of the process. When you wanted to update it, you had to add values to stored procedures, which then populated the table. It was a bit pants. This way you can quickly write the file, and deploy it to the meta data folder and run your process.

**Q: Why a create table option in the data lake, why not just 'save as table' when writing the dataset?**

A: There is an option just to create the structure and not load the data, which is great as you can see and reference the tables in the SQL Endpoint. Merge also expects the table to be there when loading data. Also I'm old school, I like the object to be there before doing stuff.

**Q: What's with the string to bool function?**

A: I got tired of issues with users generating the config file with True and 'True' in them. I do have plans for a config file builder, that should remove that issue at some point. Better safe than badly typed.
 