# Splitting a record

Some records contain the data of two mice (Port A and Port B of Intan).
This can be divided in two data file with:

**SplitRecordFile.m**

_SplitRecordFile('amplifier.dat', 64, 'MouseA', [0:31], 'MouseB', [32:63])_

It will create the following files: 

* amplifier_MouseA.dat
* amplifier_MouseB.dat
* amplifier_original.dat