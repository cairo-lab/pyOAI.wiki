The original OAI data comes in two formats: CSV, and SAS.

# CSV
CVS is handy because it is simple but isn't a real standard. There isn't a formal set of rules that cover how to handle quotes and commas in strings, etc. Further, as a text-based format, it is inefficient and inaccurate when storing floating point values. Subtle errors can creep in when using CSV. It is best used when sharing simplistic data publicly that is unlikely to suffer from these issues. The OAI data isn't simple.

# SAS
SAS is expensive and has its own eco-system. A key feature of SAS is that it allows for multiple kinds of missing value markers. This is handy as it allows for detailed notes on different reasons data is missing. You may want to exclude some types of missing values but include others. Since many don't have SAS, and SAS isn't handy for ML, we need to convert these to something Python can use. Since the conversion isn't uniform across all files, the conversion was done once, and all files were converted to Pandas data frames and saved as [Parquet](https://parquet.apache.org/docs/). 

For the occasional data not well suited to be a dataframe, [MsgPack](https://msgpack.org/) is also used.

Why Parquet and MsgPack? [See here](https://github.com/cairo-lab/pyOAI/wiki/Format-Justification).