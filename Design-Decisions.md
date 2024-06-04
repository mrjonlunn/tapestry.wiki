# What were you thinking?
This just outlines, in some sort of logical way (to me at least) some of the decisions I've made in building this, so you can see 'the why'. The best thing about this, it is just an example, if you don't like it, or doesn't fit your use case, change it.


Q: Why use a yml file to drive the config? You used JSON to start with and when you use safe_load, it loads it into python in a JSON like object?

A: That's right, I changed to yaml, as it is not about the process reading it, but more of the human creating it. It is a bit more readable than JSON, and yaml supports multiline a lot better, which will be more important in the later stages.

Q: Why a create table option in the data lake, why not just 'save as table' when writing the dataset?

A: There is an option just to create the structure and not load the data, which is great as you can see and reference table in the SQL Endpoint. Merge also expects the table to be there when loading data. Also I'm old school, I like the object to be there before doing stuff.

 