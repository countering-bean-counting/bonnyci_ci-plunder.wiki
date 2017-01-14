## Sampling Plan

Initial Dataset: All Github repositories with public events from June 2016 through December 2016.

1. Divide the events dataset into strata
 1. Current proposals are to divide the events data as follows: org/non-org, events to actor percentage
  1. TODO: evaluate if org/non-org is a valid way to divide - see issue #
1. Use the Random sample method outlined below to pull a large sample from that set
 1. Further divide the sample into groups TBD
  1. Language
  1. Age
  1. uses CI/doesn't use CI
   1. How easy is this to determine? otherwise, uses TravisCI/doesn't use TravisCI

## Random Sample based on events from Github Archive

1) Get a list of repositories and assign them a number:
SELECT *, ROW_NUMBER() OVER() as number
FROM (
SELECT repo.name, org.login
FROM project:dataset.table
GROUP BY repo.name, org.login
)

2) Save to a table

3) Generate a random number/s between 1 and # rows in the table (https://www.random.org/integers if max is under 10^6)

4) Get your sample: select * from your_set.your_table where number in (x,y,z)