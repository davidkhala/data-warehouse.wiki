Data skew means the data is not distributed evenly across the distributions
- some distributions finish their portion of a parallel query before others. Since the query can't complete until all distributions have finished processing, each query is only as fast as the slowest distribution.

To avoid, the distribution columns should
- Has many unique values
  - Does not have NULLs, or has only a few NULLs.
- be not a date column
  - If several users are all filtering on today's date, then only single distribution does all the processing work.
- be used in `JOIN`, `GROUP BY`, `DISTINCT`, `OVER`, and `HAVING` clauses. 
- be not used in `WHERE` clause