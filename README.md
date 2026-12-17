# Ska tester

Test definitions for unit and integration testing of Ska environment package.


## Test specifications

`test_spec_*` files select which tests to run, e.g. `run_testr --test-spec test_spec_fast`.
`test_spec_maude_asvt` skips the unit tests that fail while MAUDE is missing ASVT data
(requires testr with pytest node ID exclusions).
