== comma-test-run by example ==

=== Basic usage ===

 mkdir success
 echo "hello=\"world\"" > success/input
 echo "hello=\"world\"" > success/expected
 echo "cat" > success/test
 chmod +x success/test

 comma-test-run

 mkdir failure
 echo "hello=\"world\"" > failure/input
 echo "hello=\"moon\"" > failure/expected
 echo "cat" > failure/test
 chmod +x failure/test

 comma-test-run

=== Specifying custom resource limits ===

 echo "#!/bin/bash" > test
 echo "sleep 5" >> test
 chmod u+x test

 echo "resources/robots/queen_bee = 1" > custom.limits
 echo "resources/robots/working_bee = 100" >> custom.limits

 mkdir test.0
 echo "resources/robots/queen_bee = 1" > test.0/config
 echo "resources/robots/working_bee = 10" >> test.0/config
 touch test.0/input

 for num in $( seq 5 ); do
   mkdir test.$num
   echo "resources/robots/working_bee = 10" >> test.$num/config
   touch test.$num/input
 done

 time comma-test-run --max-parallel=6 --max-resources=custom.limits --debug

Run the command above a few times. Note:
* there is only one queen bee; test.0 runs serially, everyone else waits.
* the total run time is either just above 10s (if test.0 happened to run first or last) or just above 15s (if some tests from 1 to 5 run before test.0, then test.0, then the remainder of non-zero tests)
* test.0 and all tests running after it display the "waiting for resources" message (turned on by the '--debug') unless test.0 runs first and therefore, does not wait.

Now, run
 time comma-test-run --max-parallel=6 --debug

I.e., same "tests" and same input files but no custom limits given on the command line. Note:
* ''all tests'' run ''serially''