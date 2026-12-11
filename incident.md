## Fault 1: Unsorted Down List
### Symptom: 
AssertionError: assert ['sw-edge-07', 'sw-acc-03'] == ['sw-acc-03', 'sw-edge-07'].
### Cause: 
This happen because the records are added to the list has they go in from first come first serve id.
### Fix: 
The easiest fix is to wrap the down list of the linkwatch.py file in a sorted function before returning it to the dictionary.
### Prevent: 
Any and all time we are trying to get devices. Place them in a sorted(...) 
