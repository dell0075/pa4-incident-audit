## Fault 1: Unsorted Down List
Symptom: AssertionError: assert ['sw-edge-07', 'sw-acc-03'] == ['sw-acc-03', 'sw-edge-07']. <br>
Cause: This happens because the records are added to the list has they go in from first come first serve id. <br>
Fix: The easiest fix is to wrap the down list of the linkwatch.py file in a sorted function before returning it to the dictionary. <br>
Prevent: Any and all time we are trying to get devices. Place them in a sorted(...). <br>

## Fault 2: Swapped Arguments 
Symptom: assert 200.0 == 50.0 and AssertionError: assert {'avg_latency...eed': 11, ...} == {'avg_latency...eed': 11, ...}. <br> 
Cause: This happens because both arguments in uptime_percent() were swapped. It calculates the record over what is up. <br>
Fix: Easy fix is to swap the argument over where len(records) was put len(up) and vice versa. <br>
Prevent: This is a common coding error so to prevent it better getting your work double checked. <br>

## Fault 3: ARG Declared after Label
Symptom: I notice that the LABEL was above the ARG which would make it declare an empty variable. <br>
Cause: This happens because we have not first declared the variable for the LABEL, but called it first. <br>
Fix: Quick fix is to put the ARG above the LABEL. <br>
Prevent: This can be prevented in the future by echoing the variable inside the LABEL to see if a value has been given before hand. 
