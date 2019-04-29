# Splitting a record

Some records contain the data of two mice (Port A and Port B of Intan).
This can be divided in two data file with:

SplitRecordFile.m

ex:

SplitRecordFile('amplifier.dat', 64, 'MouseA', [0:31], 'MouseB', [32:63])

It will create the followinf files: 

amplifier_MouseA.dat

amplifier_MouseB.dat

amplifier_original.dat