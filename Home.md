# pyOAI
pyOAI has three facets

* Parsing scripts
* Data exploration scripts
* Library of convenience functions

# Library Setup

Obviously, you can modify the code to whatever setup you prefer, but it can be helpful to know what setup the original author used (and sometimes why).

* Download: `General Information.zip` and `OAICompleteData_SAS.zip`
* Unzip `General Information.zip` in the `data/pdfs/` directory
* Unzip `OAICompleteData_SAS.zip` in `data/structured_data`
* Move all PDF files from `data/structured_data` to `data/pdfs/Data Descriptions/`

If you decide to store your data elsewhere (esp. images), consider creating a softlink from the given directory to the actual location. This may be faster than searching for where to modify the scripts.

**Note:** Notebooks were written presuming they will be run from the notebook directory. All paths are relative from that directory.

## Where to start
While the SAS parsing is reasonably quick, it is still faster and more space efficient to convert the data into
Pandas dataframes and save them in a more Python friendly format. Only a few notebooks must be run before others,
and they are noted below (as well as in the notebooks themselves). 

## Concat data and convert to dataframes

Breaking out the data into some 145 data files is a bit cluttered. `Convert SAS to Dataframes.ipynb` is a
stab at concatenation and dataframe creation. This is a work in progress. As the details of different datasets
is explored and more logical dataframe schemas become evident from actual usage, customizations will be added.

# Parsing

OAI comes in [two file formats](https://github.com/cairo-lab/pyOAI/wiki/OAI-Input-formats). This work imports from the SAS files and saves them as Parquet (and MsgPack). See [here for why](https://github.com/cairo-lab/pyOAI/wiki/Format-Justification).

Yes, you can use your preferred library and ingest the SAS of CSV files, but there are a lot of things that can be done to clean things up and make the data more friendly and lightweight. You are going to be loading the data files repeatedly day after day. Convert to more efficient data types from the beginning.

# Exploring

## Survey the data
Once data files are in place, the next natural step is to sort the 9,000+ variables into bins that make sense. To some
degree the folks who publish that data already have. Unfortunately, the categorization they did was only recorded
in PDF files. Note that `Exploring Available SAS Metadata.ipynb` is merely exploring issues related to importing the
data from SAS files into Pandas.

### Parse out categories and sub-categories

`Parsing VG_Forms PDF for variable sources and categories.ipynb` parses out this data and saves it in a pandas frame
for quick consumption by other notebooks. It creates:
* `oai_vars_labels_sources.pkl` - A dataframe of all variable names and their descriptions labels as well as
  their source files.
* `oai_vars_categories_subcategories.pkl` - A dataframe of all variable names and the categories and sub-categories
  they are tagged with.

### Create summary tables

`Creating Per-Visit Tables.ipynb` uses the var categories and labels to create tables showing how many of each kind of
variable was collected during each visit. Output in wikitables for now.

#### Group variables by labels
For each test and metric gathered in the OAI research, many variables were collected.  Typically, the labels of these
variables start with the same text. `Looking at variable groups.ipynb` bin variables together by shared label 
prefixes.


# Convenience Functions






