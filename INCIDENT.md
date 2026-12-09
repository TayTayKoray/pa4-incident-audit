## Fault 1: linkwatch parse_line assertion error
Symptom: parseline causing device to be up instead of device name during pytest 
{'device': 'up'} != {'device': 'sw-core-01'}
Cause: typo and overlooked when repetative increment, assertion error as code was expecting a 
device name that matched instead of up which caused the error
Fix: changed the 2 to a 1 in parseline and tested again in linkwatch.py
Prevent: run pytest to ensure all code is functional

## Fault 2: linkwatch read_log string to float error
Symptom: parseline trying to convert a string to float causing state error when running pytest
Cause: skips empty lines but not lines starting with # causing a read when it wasnt required
Fix: add a line that ignores # 
Prevent: run tests after code and ensure edge cases and how input is recieved

## Fault 3: docker file wrong port number
Symptom: 8080 was used in the expose instead of 8814 when reading over the dockerfile
Cause: could have been a default config similar the ports used in labs 
Fix: changes 8080 to 8814 to match the proper port in dockerfile
Prevent: read over configs or use a global variable for the port that is always 8814 

## Fault 4: compose.yaml ports formatting error
Symptom: when looking at the compose.yaml 65u+file the formatting for the ports was a string then list
Cause: mistakes when typing compose expects a list 
Fix: indented the port number to be a list
Prevent: look over code and ensure file is readable when called on or docker compose config

## Fault 5: workflow ci matrix python-version
Symptom: python matrix would run matrix pythong instead of python-version meaning it would have 
called something that didnt exist and will run a defautl version vs running the right version
Cause: typos or unfinished work
Fix: add -version to the end of the matrix python in workflow ci.yml
Prevent: look over code and add a info area that prints version

## Fault 6: site yml path from folder to dir
Symptom: path was set to app_folder which isnt defined in all.yml which changed to app dir to work
Cause: typos or misunderstanding of path
Fix: changes app folder to app dir in site.yml 
Prevent: ansilbe checks and runs

## Fault 7: case sensitive linkwatch 
Symptom: at the end of site.yml it was Restart Linkwatch which if its not an exact match will
cause an error
Cause: typo or capslock
Fix: changes L to l on site.yml
Prevent: test run or ansible init that checks for names and look over line by line
