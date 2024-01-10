# Pseudobulk Queries
If you want to treat your single-cell data as a pseudobulk, you can use the queries for [bulk data](https://github.com/christine-liu/isoSeQL/wiki/Tutorial-using-example-data). 

# Single-cell Queries
Currently only a handful of queries have been generalized into functions, but I will plan on adding more!

### Which isoforms are present in each cell type in my samples?
```
python /path/to/isoSeQL/isoSeQL_SCquery.py --db /path/to/output/SCdatabase.db --exp /path/to/output/expList --outPrefix /path/to/output/SCdatabase
```
will generate two files:
- /path/to/output/SCdatabase_sc_commonJxn_allinfo_celltype_countMat.txt
- /path/to/output/SCdatabase_sc_commonJxn_allinfo_cellCount.txt