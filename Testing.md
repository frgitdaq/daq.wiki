The Travis testing process can be simulated on a local PC by following these steps:
* Setup DAQ using `sudo bin/setup_daq`
* Delete the local and inst folders
* Modify `bin/test_daq` by inserting `DAQ_TEST=aux` at the top of the file (where aux is the type of test to be carried out)