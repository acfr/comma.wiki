# general-purpose utilities
Located in the `util` sub-directory of the source tree.

## Running tests
`comma-test-run`, `comma-test-match` and peers. See the [tutorial](/acfr/comma/wiki/tutorials:-comma-test-run) and [automating test suites](shell scripts#Automating_test_suites).

## Run commands with time limit
`comma-timeout-group` is a drop-in replacement for the standard `timeout (1)` utility from `coreutils`. Similar to the predecessor, `comma-timeout-group` takes a command to run and runs it as a child process in a separate process group. If a timeout limit is reached, the child process and its group are killed. The new implementation is fully backward compatible but provides extra functionality: it can wait not only for the main child process to exit but also for all the processes in the child group. This is implemented by parsing the process tree periodically to see if `comma-timeout-group` itself is the only extant member of the group. The extra functionality is useful to safeguard potentially broken applications that do not wait for all their children internally.