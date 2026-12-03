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
- **Root cause:** in the load.py file, the 'if_exists' parameter of the .to_sql method is set ="append". This means that when the pipeline is ran, duplicate data is added to the end of the database. This doubled the figures displayed as two copies of the data are being summed/counted
- **Fix:** changed the if_exists paramter to replace. 
- **Prevention:** a test, a check or a habit that would catch this next time.

### Fault 2

- **Symptom:** missing revenue targets. Message = Finance, 08:20.
- **Root cause:** the file and function, and why the code gave the wrong result.
- **Fix:** what you changed.
- **Prevention:** a test, a check or a habit that would catch this next time.

## Checks after the fixes

Paste the last lines that `python run_pipeline.py` prints on its second run, and the summary line
from `pytest`.

```
(paste here)
```

## Anything still open

Faults you suspect but didn't fix, or questions you would ask the business.
