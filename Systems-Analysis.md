## Steps

1. [Scope definition](http://en.wikipedia.org/wiki/Scope_%28project_management%29): Establish system boundaries
2. [Problem analysis](http://en.wikipedia.org/wiki/Problem_statement): Identify symptoms and causes
3. [Requirements analysis](http://en.wikipedia.org/wiki/Requirements_analysis): Determine goals
4. [Logical design](http://en.wikipedia.org/wiki/Systems_design#Logical_design): Model relationships
5. [Decision analysis](http://en.wikipedia.org/wiki/Decision_analysis): Evaluate alternatives

## Scope definition

Combine data files and do some statistics on them. Produce some tables and plots for a research paper.

### Establish system boundaries

Data plus analysis tools and outputs. One data analyst.

## Problem analysis

Raw data needs processing. Concerns about which are the best tools.

### Identify symptoms and causes

Data are in separate files. Columns do not include dosimeter number. Dosimeter numbers are matched to room numbers in a separate file. Concern about date and time in a single column. File format is in XLS. Another table is small and contains data about the day's dosimeter assignments (one dosimeter per room) and a few attributes of the patient occupying the room (one patient per room).

## Requirements analysis

- Due date: Analysis done by end of March 2015.
- Plot: Scatter plot. Curve fit?

### Determine goals

See above. Also interested in learning R.

## Logical design

Data analysis of two more tables of data, one large, one small. The large table contains dosimeter readings and will need to be compiled from smaller files containing in a folder structure. Files are named like: (dosimeter-number)-(date).XLS. A file per dosimeter is in each folder. There is a folder per day. 

Need to parse filename and use dosimeter number as a new column, with the same dosimeter number repeated for all rows from that day and dosimeter. Then combine dosimeter/day files into a single dosimeter file. The smaller file needs to be rearranged, or [tidied](http://blog.rstudio.org/2014/07/22/introducing-tidyr/) to allow for grouping of values for plotting purposes. 

Read in these dB data, group by time period (4 per day), calculate averages (converting from log then back to log after mean taken), plot scatter plots.
