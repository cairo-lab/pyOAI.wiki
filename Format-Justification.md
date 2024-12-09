# Why convert?

Reading in efficient and native formats is faster. A lot faster. Some of the OAI data is large and actually takes a noticeable amount of time to parse. Reading in the native SAS files every time then also begs that you convert the datatypes of different columns. On what planet do you want to store binary columns as the actual words 'True' and 'False' instead of a single bit of memory? That's a 40x savings. As someone who has spent years optimizing large scale machine-learning calculations, the in-memory format matters a lot.

The original files suffered 3 issues:

* Separate files per visit
* Inefficient data storage
* Missing value formats that don't work with Pandas

The first two make reading in files slow, and consume excess memory once loaded. The conversion process addressed all three issues.

The original files broke the data into separate files for each visit (most of the time). This is silly as you typically want to work across visits and would need to load several files. The conversion puts all visits into a single file. This has the added bonus of simplifying variable names. Instead of 'V00KOOSQOL', 'V01KOOSQOL', 'V03KOOSQOL', etc., all KOOS QOL scores can be found under 'KOOSQOL'.

The original files have a lot of variables that use just a few categories. Using the Pandas categorical type, large amounts of memory and disk can be saved. Similarly, by reducing columns with small numeric ranges into more efficient storage types (e.g., UInt8) further space can be saved.

Our destination format is a Pandas dataframe. Pandas doesn't have a file format. So after importing, we need a file format to store our converted SAS data.  

# Why not pickle?

Pickle isn't a stable binary format. You want to be able to import and convert the OAI files once and use them months later as you start a new project with potentially a new Python environment. Our lab started with pickle files, and the second we wanted to share data with a new student, we ended up with compatibility issues. And it isn't Pickle's fault (it warns about this). Pickle is storing objects. So you can use the same version of Python, but if you have small changes in the Pandas version, the ingestion can still fail. Or maybe the Pandas version is the same, but it was letting you store some objects in the dataframe and that library version changed. Using Pickle is too brittle specifically because it wasn't meant for this.   

# Why not CSV?

CVS is handy because it is simple but isn't a real standard. There isn't a formal set of rules that cover how to handle quotes and commas in strings, etc. Further, as a text-based format, it is inefficient and inaccurate when storing floating point values. Subtle errors can creep in when using CSV (I've had to write parallel CSV parsers). It is best used when sharing simplistic data publicly that is unlikely to suffer from these issues. The OAI data isn't simple.

# Why Parquet?
Parquet was designed to be a stable, compressible, binary format. That means that the data can be stored efficiently (for faster ingestion) and take up less storage space. Encoding and compression techniques specific to the type of data in each column can be used. Having written in memory storage for columnar data, you want this.

## Issues
Now, this isn't perfect. Parquet isn't how Pandas stores data. So you are converting from Parquet to Pandas and back. That means that not everything you could put in Pandas can be stored in Parquet. Pandas can store a column of Python objects. But why are you storing objects? The original data doesn't store objects.

Parquet is a columnar format. That works for the SAS-based data. But later in the scripts, you will see MsgPack files. This is for non-columnar lists of data objects and dictionaries/maps.

## Missing values

SAS is has the convenience of being able to storing many different kinds of missing value markers. This is nice in data science. The reason a value is missing can matter for your eventual math. Pandas (our destination format) doesn't allow user-defined missing value markers. For many columns in OAI this doesn't matter. There is only on missing value type. But for those that do have multiple types, we shouldn't throw out information just because it isn't native. At the same time, we shouldn't kneecap Pandas by making a column of objects just to capture a few notes on missing data. Instead columnar data that actually has a variety of missing values, saves a separate file of efficiently stored missing values, while the non-missing data is in a file with NA for all missing values. No data loss, but no sacrifice for those who weren't planning on discriminating between types of missing data.

   


  
