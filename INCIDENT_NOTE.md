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
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
