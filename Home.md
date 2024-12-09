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

# Parsing

OAI comes in [two file formats](https://github.com/cairo-lab/pyOAI/wiki/OAI-Input-formats). This work imports from the SAS files and saves them as Parquet (and MsgPack). See [here for why](https://github.com/cairo-lab/pyOAI/wiki/Format-Justification).

Yes, you can use your preferred library and ingest the SAS of CSV files, but there are a lot of things that can be done to clean things up and make the data more friendly and lightweight. You are going to be loading the data files repeatedly day after day. Convert to more efficient data types from the beginning.

# Exploring

# Convenience Functions






