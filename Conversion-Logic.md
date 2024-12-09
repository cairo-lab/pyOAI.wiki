The conversion process is an attempt to not only import into Pandas but also improve working with the data.

The original files suffered 3 issues:

* Separate files per visit
* Inefficient data storage
* Missing value formats that don't work with Pandas

The first two make reading in files slow, and consume excess memory once loaded. The conversion process addressed all three issues.

The original files broke the data into separate files for each visit (most of the time). This is silly as you typically want to work across visits and would need to load several files. The conversion puts all visits into a single file. This has the added bonus of simplifying variable names. Instead of 'V00KOOSQOL', 'V01KOOSQOL', 'V03KOOSQOL', etc., all KOOS QOL scores can be found under 'KOOSQOL'.

The original files have a lot of variables that use just a few categories. Using the Pandas categorical type, large amounts of memory and disk can be saved. Similarly, by reducing columns with small numeric ranges into more efficient storage types (e.g., UInt8) further space can be saved.

The SAS missing value system is clever but not natively supported by Pandas. See the repo for specifics. In many cases, missing values were stored in a separate file. This preserves them if needed but avoids adding bloat to the Pandas data files for values that won't be used in most cases.

## Multi-indices
Concatenating all visit files into one file simplifies naming but with a new cost. Many files use Panda's multi-index capability. The index is not just the patient ID but also the visit and possibly the side (for bilateral measures). This means the code gets a little funkier at times. Looking at lots of Pandas example code shows that there isn't as much use of multi-indices, so code may need to be tweaked when used from external examples. Ultimately, simplifying variable naming is absolutely worth it. We don't have to litter the code with weird functions to add and remove the visit prefix from names everywhere. To help, here are commonly used tricks when working with multi-indices:

Most files either contain two or three levels:

* ID, Visit
* ID, Visit, Side

**Side** indicates which knee the measures are for. **ID** is either the patient ID or the image ID.

## Why
Why not leave Visit and Side as columns? Because it means that the data frames will not have unique indices. That is, there will be several rows with the same patient ID. This can cause unexpected behavior for certain tasks in Pandas. The most obvious is when you join two data frames and you didn't realize one didn't have unique indices. This is most certainly a path to publishing incorrect results. Non-unique indices aren't a crime, but you better know when you have them so you can double-check your work.

How would you know if the indices are unique?

> df.index.is_unique

## Getting rid of indices
This makes the **SIDE** index values into a column:

> df.reset_index('SIDE')

This drops the **SIDE** index values:

> df.reset_index('SIDE', drop=True)

# Drop rows by index value

Say you want to drop all data from the 'P01' and 'P02' visits.

> df.drop(index=[‘P01’, ‘P02’], level=‘Visit’)

## Find all values used in an index

This gives all the visit dates recorded in the current data frame:

> df.index.get_level_values('Visits').unique()

Change the level to **ID**, and you get a list of all the patient IDs. The length of that list is a quick way to find how many unique patients there are.

## Tips and Tricks
[This is a page](https://github.com/cairo-lab/pyOAI/wiki/Multi-index) full of how to do common tasks with multi-index dataframes.


