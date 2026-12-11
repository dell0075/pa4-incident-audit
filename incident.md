## Fault 1: Unsorted Down List
Symptom: AssertionError: assert ['sw-edge-07', 'sw-acc-03'] == ['sw-acc-03', 'sw-edge-07']. <br>
Cause: This happens because the records are added to the list has they go in from first come first serve id. <br>
Fix: The easiest fix is to wrap the down list of the linkwatch.py file in a sorted function before returning it to the dictionary. <br>
Prevent: Any and all time we are trying to get devices. Place them in a sorted(...). <br>

## Fault 2: Swapped Arguments 
Symptom: assert 200.0 == 50.0 and AssertionError: assert {'avg_latency...eed': 11, ...} == {'avg_latency...eed': 11, ...}. <br> 
Cause: This happens because both arguments in uptime_percent() were swapped. It calculates the record over what is up. <br>
Fix: Easy fix is to swap the arguments in uptime_percent inside linkwatch.py over where len(records) was put len(up) and vice versa. <br>
Prevent: This is a common coding error so to prevent it better getting your work double checked. <br>

## Fault 3: ARG Declared after Label
Symptom: I notice that the LABEL was above the ARG which would make it declare an empty variable. <br>
Cause: This happens because we have not first declared the variable for the LABEL, but called it first. <br>
Fix: Quick fix is to put the ARG above the LABEL inside the Dockerfile. <br>
Prevent: This can be prevented in the future by echoing the variable inside the LABEL to see if a value has been given before hand. <br>

## Fault 4: Jenkins Never returning False
Symptom: I notice that the line in stage('Test') in the Jenkinsfile there was the || true <br>
Cause: This happens because we want to always return true, but this is an error in where we will get a false positive everytime <br>
Fix: The fix for this is just to remove the "|| true" from the Jenkinsfile <br>
Prevent: This can be prevented by doing a dual test of trying to get a positive and negative response<br> 

## Fault 5: Invalid Docker Compose's Ports List
Symptom: I notice that the compose file didn't have the same format as the lecture slides to where it was missing the dash. <br>
Cause: Its seems this is caue to where we assume that ports is the same as arg where it only a value inside a variable. <br>
Fix: The fix is just to put the dash infront of the "8811:8811" inside the compose.yaml file to make in valid. <br>
Prevent: For future implementation we should keep in mind that ports and arg are not interchangeable. <br>
 
