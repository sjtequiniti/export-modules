Export Modules
===============

This workspace converts APL+Win functions and arrays saved in a SF component file into UTF-8 encoded text files named according to the Dyalog convention: APLF and APLA respectively for functions and arrays.


Usage
-----

	targetPath EXPORT sourcePath

For each SF module file in `sourcePath` creates an eponymous child directory in `targetPath`, with a README.txt containing the description from the file index.

For each module in the SF, creates an eponymous child directory, with a README.txt containing the description from the file index.

For each object in the module, creates a corresponding APLF or APLA file.

Note that modules are namespaces: names are uniquely defined only within a module.


File structure
--------------

The components of an SF module file are:

	[1]  file index
	[2+] modules


File index
----------

The index of a module file is a nested matrix, an index to the file's components, with columns

    [1]  Component number (int)
    [2]  Module name (str)
    [3]  Description (str)
    [4]  Code [?] (int)
    [5]  User who created (str)
    [6]  When created (ts)
    [7]  User who modified
    [8]  When modified (ts)	
    [9]  Time modified (secs)
    [10] Version modified (str)
    [11] Deleted (str)


Module structure
----------------

A module is a nested list with items as follows:

    [1]  'PACKAGE' (str)
    [2]  5 2 1 0 0 (ints)
    [3]  Object names (char matrix)
    [4]  Object types: (2) array (3) function
    [5]  Item numbers
    [6+] Objects: functions are represented as strings

