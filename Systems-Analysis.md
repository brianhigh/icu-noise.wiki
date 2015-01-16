## Steps

1. [Scope definition](http://en.wikipedia.org/wiki/Scope_%28project_management%29): Establish system boundaries
2. [Problem analysis](http://en.wikipedia.org/wiki/Problem_statement): Identify symptoms and causes
3. [Requirements analysis](http://en.wikipedia.org/wiki/Requirements_analysis): Determine goals
4. [Logical design](http://en.wikipedia.org/wiki/Systems_design#Logical_design): Model relationships
5. [Decision analysis](http://en.wikipedia.org/wiki/Decision_analysis): Evaluate alternatives

## Scope definition

Combine data files and do some statistics on them. produce some tables and plots for a paper.

### Establish system boundaries

Data plus analysis tools and outputs.

## Problem analysis

Raw data needs processing. Concerns about which is the best tools.

### Identify symptoms and causes

Data are in separate files. Columns do not include dosimeter number. Dosimeter numbers are matched to room numbers in a separate file. Concern about date and time in a single column. File format is in XLS.

## Requirements analysis

Due date: Analysis done by end of March 2015.
Plot: Scatter plot
Curve fit?

### Determine goals

See above. Also interested in learning R.

## Logical design

Analysis. Read in data, group by time period, calculate averages, convert back into log-10 before plotting.

### Model relationships

Raw data files plus lookup table room number assignments for dosimeters. 1:1 relationship between dosimeter and room per day. Others?

## Decision analysis



### Evaluate alternatives

