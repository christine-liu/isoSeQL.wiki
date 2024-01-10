# Pseudobulk Queries
If you want to treat your single-cell data as a pseudobulk, you can use the queries for [bulk data](https://github.com/christine-liu/isoSeQL/wiki/Tutorial-using-example-data). 

# Single-cell Queries
Currently only a handful of queries have been generalized into functions, but I will plan on adding more!

### Which isoforms are present in each cell type in my samples?
```
python /path/to/isoSeQL/isoSeQL_SCquery.py SCsummary --db /path/to/output/SCdatabase.db --exp /path/to/output/expList --outPrefix /path/to/output/SCdatabase
```
will generate two files:
- /path/to/output/SCdatabase_sc_commonJxn_allinfo_celltype_countMat.txt
- /path/to/output/SCdatabase_sc_commonJxn_allinfo_cellCount.txt
that keep track of isoform information (gene, category, subcategory, etc) and corresponding counts. *countMat.txt has corresponding read counts (based on unique UMI count) and *cellCount.txt reports the number of cells that the isoform was detected in by cell type/experiment.

### What proportion of isoforms/reads belong to various structural categories per cell type?
```
python /path/to/isoSeQL/isoSeQL_SCquery.py SCisoProp --db /path/to/output/SCdatabase.db --exp /path/to/output/expList --outPrefix /path/to/output/SCdatabase
```
will generate four files:
- /path/to/output/SCdatabase_isoCelltypePropPlot.pdf, a stacked bar chart showing the proportion of **_isoforms_** that belong to each structural category by cell type and experiment
- /path/to/output/SCdatabase_isoCelltypeNormPropPlot.pdf, the same plot as above but each bar is normalized to the number of isoforms per cell type instead of the overall number of isoforms in the experiment
- /path/to/output/SCdatabase_isoCelltypeReadPropPlot.pdf, a stacked bar chart showing the proportion **_reads_** that belong to each structural category by cell type and experiment
- /path/to/output/SCdatabase_isoCelltypeNormReadPropPlot.pdf, the same plot as above but each bar is normalized to the number of reads per cell type instead of the overall read count of the experiment

### What does the relative expression of different known isoforms for a particular gene look like?
First make a list of genes that you are interested in, each on their own line.
```
python /path/to/isoSeQL/isoSeQL_SCquery.py SCFSM --db /path/to/output/SCdatabase.db --exp /path/to/output/expList --outPrefix /path/to/output/SCdatabase --genes geneList
```
For each gene in the geneList, a stacked bar plot indicating the proportion of reads from each known isoform for each cell type in each exp will be generated.

### How do I output a isoform counts matrix?
This matrix could be used for differential expression analysis by cell type per experiment

``` 
python /path/to/isoSeQL/isoSeQL_SCquery.py SCcountMatrix --db /path/to/output/SCdatabase.db --exp /path/to/output/explist --outPrefix /path/to/output/SCdatabase [--gene] [--variable]
```
Rows are isoforms, columns are cell types per experiment labeled as "celltype_exp#"

there are 3 different file options depending on which flags are used:
- no optional flags, /path/to/output/SCdatabase_commonJxn_SCcounts_matrix.txt, count matrix using common junction isoforms
- --gene, /path/to/output/SCdatabase_gene_SCcounts_matrix.txt, count matrix using **_genes_** (counts summed over all isoforms of each gene)
- --variable, /path/to/output/SCdatabase_variableEnds_SCcounts_matrix.txt, count matrix using isoforms with variable ends

### Which isoforms contain intra-exonic junctions (IEJs) and what cell types are they expressed in?
IEJs can only be identified using [my altered version of SQANTI3](https://github.com/christine-liu/SQANTI3/tree/SQANTICL). This version of SQANTI3 provides additional annotations for NNC isoforms, identifying the different features that make them novel. IEJs were identified/defined in [this paper](https;//www.nature.com/articles/s41586-018-0718-6) as junctions made up of a novel donor and novel acceptor that both occur within known annotated exons. These splice sites can both be within the same exon, in adjacent exons, or in non-adjacent, distal exons.
```
python /path/to/isoSeQL/isoSeQL_SCquery.py SCIEJ --db /path/to/output/SCdatabase.db --exp /path/to/output/explist --outPrefix /path/to/output/SCdatabase [--variable]
```
will generate /path/to/output/SCdatabase_commonJxns_scIEJs.txt with no optional flags, and /path/to/output/SCdatabase_variableEnds_scIEJs.txt with --variable. These tables contain isoforms with IEJs and corresponding read counts per cell type per exp. The difference between these files is whether or not common junction isoforms or variable end isoforms are examined.

### What if none of these queries address what I'm looking for?
The database can be loaded into python and you can write your own custom queries! In python..
```
import sqlite3
import pandas as pd

conn=sqlite3.connect("/path/to/output/SCdatabase.db")
c=conn.cursor()

df = pd.read_sql("INSERT QUERY HERE")
```
