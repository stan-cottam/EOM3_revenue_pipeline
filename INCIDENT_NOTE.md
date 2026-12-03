# Incident note: store revenue pipeline

**Stanley Cottam**
**Date: 2026-DEC-03**

## Summary

In two or three sentences: what was wrong with the report, and what state is it in now?

## Faults found

Copy the block below once for every fault you fixed.



### Fault 0

- **Symptom:** what someone saw, and which message it explains.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 1

- **Symptom:** Every value in the dashboard was doubled. Message = Operations, 07:45.
- **Root cause:** in the load_table function of the load.py file, the 'if_exists' parameter of the .to_sql method is set ="append". This means that when the pipeline is ran, duplicate data is added to the end of the database. This doubled the figures displayed as two copies of the data are being summed/counted
- **Fix:** changed the if_exists paramter to replace. 
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 2

- **Symptom:** missing revenue targets. Message = Finance, 08:20.
- **Root cause:** in the clean targets function, in the transform file; the regex to find the store name from the csv was not able to match the varying format of the store_targets.csv. The to_datetime method also did not pass a format making the conversion ambiguous.
- **Fix:** changed the regex string to be case insensitive, to not care what is between 'store' and the digits (a dash, a space, or nothing) and to be able to read single or multiple digits.    Also gave the to_datetime method a format to match the dates.
- **Prevention:** A try/except block, that prints an error if the regex conversion does not find a value.

### Fault 3

- **Symptom:** Updated revenue targets appearing in their own row with duplicate id and month. Message = Finance, 08:25
- **Root cause:** new logic for updating targets within month has not been implemented in the clean_targets function of the transform.py script
- **Fix:** added a submitted date column to the dataframe - sort by these submitted dates. wherever multiple rows have duplicated store ids and month starts, drop the duplicates, keeping the last one. keeping the last ensures that the target with the most recent submitted date will be used due to the sort performed before. Now drop the submitted date column as no longer needed
- **Prevention:** check that the number of rows before and after this transformation matches.


### Fault 4

- **Symptom:** The reported total revenue for april is less that expected. Message = Store 1 manager, 08:40
- **Root cause:** The sql block in extract.py gives the end date as the 30th of april inclusively. This means that any payments made on that day are exluded from the data.
- **Fix:** replace this conditional with an exclusive operator on the next day, done by casting the end string back to a date and adding 1 to it. This can be seen in checks.py.
- **Prevention:** Always check edge conditions when creating logic using bounds.

### Fault 5

- **Symptom:** Payment missing for unreturned rental in March. Message = Customer services, 09:05
- **Root cause:** The clean_payments function in the transform.py script contains the line `payments = payments.dropna()` This drops any rows where any value is null, however this included a null return date which just means the product has not yet been returned and is not a data error.
- **Fix:** pass a subset of a list of column names into the dropna method. this means that only rows where the null is in one of these columns will be dropped.
- **Prevention:** never dropna without being sure that nulls are not being used as flags or similar.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
#--run_pipeline output------------------------------------------------------
Extracted 14414 payments and 7 target rows
 store_id      month  revenue  payments  unreturned  target_gbp  pct_of_target
        1 2007-02-01  4136.19       981           0        4000          103.4
        2 2007-02-01  4215.65      1035           0        4100          102.8
        1 2007-03-01 11826.23      2777           0       12000           98.6
        2 2007-03-01 12060.33      2867           1       11800          102.2
        1 2007-04-01 14423.39      3361           0       14000          103.0
        2 2007-04-01 14136.07      3393           0       14500           97.5
Loaded 6 rows into sc_store_monthly_revenue
Loaded: £60,797.86 from 14,414 payments
Source: £60,797.86 from 14,414 payments
Totals match the source: True

#--pytest output------------------------------------------------------
tests/test_transform.py::test_clean_payments_adds_the_month PASSED       [ 16%]
tests/test_transform.py::test_summarise_counts_payments_per_store_and_month PASSED [ 33%]
tests/test_transform.py::test_clean_targets_reads_the_store_number PASSED [ 50%]
tests/test_transform.py::test_add_targets_works_out_the_percentage PASSED [ 66%]
tests/test_transform.py::test_clean_targets_reads_dates_day_first PASSED [ 83%]
tests/test_transform.py::test_clean_targets_reads_every_store_format PASSED [100%]

============================== 6 passed in 0.84s ==============================
```

## Anything still open

Ran out of time for fault 6, and last 2 pytests. 