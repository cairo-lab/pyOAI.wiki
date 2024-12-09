# Multi-index OAI data

Multi-index navigation of the OAI is hugely convenient. That said, for Pandas users that don't dig into advanced capabilities, it can be a PIA initially. This page walks through a few handy code snippets to make some tasks easier.

# Creation

## Add a new index
Add another level in a multi-index

> df['Firstlevel'] = 'Foo'
> df.set_index('Firstlevel', append=True, inplace=True)

## Create Multi-index From Data Structure

### Dictionary of dictionary method
Convert a dictionary of dictionaries into a multi-index data frame (convert to single depth dict with tuples for row names)

> dictionary = {'A' : {'a': [1,2,3,4,5],
>                      'b': [6,7,8,9,1]},
>
>              'B' : {'a': [2,3,4,5,6],
>                     'b': [7,8,9,1,2]}}

> reform = {(outerKey, innerKey): values for outerKey, innerDict in dictionary.items() for innerKey, values in innerDict.items()}
> pd.DataFrame(reform)

### Dictionary of data frame method
> dict_of_dfs = {}
> for idx1_name in seq1:
> 	dict_of_dfs[idx1_name] = {}
> 	for idx2_name in seq2:
> 		dict_of_dfs[idx1_name][idx2_name] = []
> 		for col_val in seq3:
> 			dict_of_dfs[idx1_name][idx2_name].append(col_val)
> 
> 	# Convert to a dict of dfs
>         dict_of_dfs[idx1_name] = pd.DataFrame(dict_of_dfs[idx1_name]).T
> # Convert to multiindex, single dataframe
> pd.concat(dict_of_dfs)