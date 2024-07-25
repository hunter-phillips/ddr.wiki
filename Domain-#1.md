# Background
Here is where you would provide background information on your domain. This could include where it comes from, how frequently it arrives, and how far back the data goes.
- Information
- Information
- Information

You could include [links](https://github.com/hunter-phillips/ddr/blob/main/domain1/dir1/dir_doc1.pdf) to the documents that you have stored in the code repository or embed certain sections of them.

## Workflow
This section could explain how the data gets to its storage location.

# File Location
Here is where you would provide the file location for the source.

`/file/location`

Here is the generic naming structure:

`FILE_NAME_<DATE>.TXT`

# Database Location
Here is where you would provide the database location for the source.

`DATABASE.TABLENAME`

# Data Structure
This is where you would provide an overview of the file structure for the data. This includes field names, type, length, and descriptions that may be relevant.

| Field     | Type     | Length     | Description     |
| ----      | ---      | -----      | -------         |
| Field #1  | Type #1  | Length #1  | Description #1  |
| Field #2  | Type #2  | Length #2  | Description #2  | 
|   ...     |   ...    |  ...       |     ...         |
| Field _N_ | Type _N_ | Length _N_ | Description _N_ |

# Sample Code
This section can include code to read the file from its file or database location.

You could even include a [link](https://github.com/hunter-phillips/ddr/blob/main/domain1/doc3.py) to code in the repository.

## Pandas
```python
import pandas as pd

widths = [1, 2, 3, 4]
names = ['col1', 'col2', 'col3', 'col4']

df = pd.read_fwf('data.txt', widths=widths , names=names)
```

## Polars
```python
import polars as pl

df = pl.read_csv('data.csv', separator='|')
```

## R
```r
df <- read.csv('data.csv')
```
# Relation to Other Domains
Here is how this data has been used in the past and how it may be relevant for future work.