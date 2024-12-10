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

## Convenience Maps/Dictionaries
* visit_prefixes: a list of P02, P02, etc. names
* visit_prefixes_year: drops the pre-screening and half year visits
* visit_cats_year: map categorical numbers to text descriptions (e.g., 1: 12-month)
* visit_prefix_to_month: e.g., 'V02':'18'
* visit_prefix_to_year: e.g., 'V02': 1.5
* visit_cat_to_prefix: e.g.,  '3: 24-month': 'V03'
* visit_cat_to_year: e.g., '2: 18-month' : 1.5


##  General Utilities
        
* rename_index_values(df, dct, level=0):
  * Given a target index level and a dictionary of what values you wish to map to new values, apply to the supplied dataframe
* flip_dict(dic):
  * Handy for flipping some convenience maps (above)
* value_counts(ser, hidena=False):
  * Fixes the annoyances of the default Pandas value_counts() method
* value_counts_list(ser):
  * This is handy when you are calling value_counts on a series of columns and want the results to print horizontally and be in the same order


## OAI Specific 

* get_ids(df, variable_name, match_value):
  * Given a dataframe, column/variable name and a desired value, return the set of all patient IDs that match the desired value
* get_visits(df, col):
  * Return a list of visits where data was collected for the given column name
* get_side_name(side):
  * Pull the side name (left vs right) out of the categorical label
  * Several categoricals state what side a measurement came from in the form '1: Right'
  * This returns 'Right' in the former case
* sets_into_dataframe(row_set_dict):
  * Take a dictionary of items, where each item has a list of which columns are true for each item, and turn it into a dataframe
* split_data(data_list, splits_dict, include_all=True):
  * Allows the data to be split into an arbitrary number of sets
  * By default, the emitted dictionary of datasets includes 'all' which is the original data list 
* get_column_missing_values(col):
  * Return a list of all values that start with a SAS '.' or are an NA in a given column
* get_all_missing_values(df):
  * Return a list of all values that start with a '.' or are an NA across a dataframe
* get_dataframe_value_counts(df, cols):
  * Return dataframe of the value counts for each column
  * To avoid the visual clutter of NaNs, display the results with: display(HTML(missing_vals_df.fillna('-').to_html()))
* show_missing_val_cnts(df, cols=None):
  * Return a dataframe of the value counts for only missing variables and NAs for each column
  * To avoid the visual clutter of NaNs, display the results with: display(HTML(missing_vals_df.fillna('-').to_html()))
* drop_rows_with_missing_data(df):
  * Return a dataframe where no rows have missing data

## Visualization

* render_dataframe(df, filename, font_size=8):
  * Dump the dataframe rendering to something beyond the notebook.
  *  If filename is 'wiki' then it just dumps mediawiki code to the page to cut and past into the wiki.
  *  Otherwise the target is determined by the filename extension.  e.g. .png or .docx
* dataframe_to_image(df, filename):
  * Other image file types are supported but may require more code
  * See https://github.com/dexplo/dataframe_image     
* dataframe_to_word(data, filename, decimal_places = 3, font='Arial', font_size = 8):
  * Write a pandas dataframe into a MS Word docx file as a table, complete with Jupyter styling   
* print_md_table(tables):
  * Given one or more dataframes, print the wiki markdown for each table

## Storage
* write_parquet(data, filename, compression=None, convert_idx_names=True, auto_convert_cat_cols=True, forced_conversions=None, verbose=True, test=False):
  * Save Pandas as Parquet.
  * Parquet is designed to be long-term storage. That said, any storage format will have some compatibility issue. For parquet, they are listed here: https://pandas.pydata.org/docs/dev/user_guide/io.html#io-parquet
  * This method warns about these issues and converts types avoid information loss by default.
  * By using pyarrow as the intermediate engine, you get greater compatibility than from fastparquet.
    * forced_conversions: should be a dict of {col_name: 'type', ...} for dataframes or string 'type' for series        
* read_parquet(filename, compress_cols=True, threshold=0.10):
  * Read parquet file and unless specified, optimize the Parquet doesn't do categorical columns out of anything but strings,
* write_msgpack(data, filename):
  * Write data to msgpack file, includes monkeypatch for numpy
* read_msgpack(filename):
  * Read msgpack, include monkey patch for numpy